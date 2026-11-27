# End-to-end walkthrough - how ShopFront runs (say it in this order)

Use this as the script for "Walk me through your project". Each section = one stage of the lifecycle.
Links point to the real files so you can open them while explaining.

---
## Stage 0 - The application (what is being run)
- **Frontend** - nginx serving a static page ([app/frontend](../app/frontend)). Proxies `/api/*` to the backend Service.
- **Backend** - Node/Express ([server.js](../app/backend/src/server.js)): `GET /api/products`, `POST /api/orders`, health + metrics endpoints.
- **Database** - PostgreSQL, one `orders` table (created by the backend at start-up).
- **Object storage** - every order writes a receipt JSON to S3 (`receipts/<date>/order-<id>.json`).

User story: *click Buy -> order saved in Postgres -> receipt stored in S3 -> order list refreshes.*

---
## Stage 1 - Developer commits code -> CI (Jenkins) - [Jenkinsfile](../jenkins/Jenkinsfile)
```
git push -> Jenkins pipeline
  1. Test         unit tests in a throw-away node container
  2. Lint         kustomize render + kubeconform schema check
  3. Build        multi-stage Dockerfiles, non-root, tag = git SHA (never :latest)
  4. Scan         Trivy - fail on fixable HIGH/CRITICAL CVEs
  5. Publish      push to ECR (immutable tags, scan-on-push)   [local: kind load]
  6. Deploy       kustomize edit set image -> kubectl apply -k -> rollout status
  7. Smoke test   curl /api/products from inside the cluster
  post-failure:   kubectl rollout undo  (automatic rollback)
```
**AWS auth for Jenkins:** no stored keys. The Jenkins pod's ServiceAccount assumes an IAM role via **IRSA**
(ECR push + `eks:DescribeCluster` only). An **EKS access entry** maps that role to K8s group `shopfront-ci`,
and **RBAC** limits the group to deploying workloads in the `shopfront` namespace.

---
## Stage 2 - Infrastructure exists first (Terraform) - [terraform/](../terraform)
Order of creation (dependency graph):
1. **State bucket** ([bootstrap](../terraform/bootstrap/main.tf)) - S3, versioned, encrypted, native locking.
2. **VPC** - 3 AZs, public subnets (ALB, NAT), private subnets (nodes/pods), NAT per AZ, flow logs, S3 gateway endpoint.
3. **EKS** - control plane + managed node group in private subnets, KMS envelope encryption for secrets,
   audit logs, VPC CNI with NetworkPolicy, EBS CSI, **OIDC provider** (`enable_irsa = true`).
4. **S3 + KMS** receipts bucket, **ECR** repos, **Secrets Manager** DB secret.
5. **IAM roles (IRSA)** - backend (S3/KMS only), external-secrets (that one secret), cluster-autoscaler, LB controller, EBS CSI, Jenkins.
6. **Helm add-ons** - metrics-server, cluster-autoscaler, AWS Load Balancer Controller, External Secrets, gp3 StorageClass.

---
## Stage 3 - Deployment to the cluster (what `kubectl apply -k` creates)
Order matters and is encoded in the file numbering in [k8s/base](../k8s/base):

| # | Object | Why |
|---|---|---|
| 00 | Namespace + Pod Security `restricted` | rejects insecure pods at admission |
| 01 | ResourceQuota, LimitRange | caps namespace; default requests/limits |
| 02 | ConfigMap | non-secret config (DB host, bucket, region) |
| 03 | ServiceAccounts + Roles/RoleBindings | identities + least-privilege RBAC |
| (overlay) | Secret `db-credentials` | local: generated; EKS: ExternalSecret <- Secrets Manager |
| 10 | Postgres StatefulSet + headless Service + PVC | stable storage/identity |
| 20 | Backend Deployment, Service, HPA, PDB | tier 2 |
| 30 | Frontend Deployment, Service, HPA, PDB | tier 1 |
| 40 | NetworkPolicies | default-deny + explicit allow |
| 50 | Ingress | external entry (nginx locally / ALB on AWS) |

---
## Stage 4 - Pod start-up sequence (what happens in the first 60 s)
1. **Scheduler** picks nodes: needs the requested CPU/mem, spreads replicas across nodes/AZs (`topologySpreadConstraints`).
2. **Admission**: Pod Security `restricted` validates `securityContext` (non-root, no privilege escalation, drop ALL, seccomp).
3. **Postgres** starts; PVC is provisioned (EBS gp3 in the pod's AZ). Probe: `pg_isready`.
4. **Backend** container starts as UID 10001. Env comes from ConfigMap + Secret.
   - On EKS the webhook also injects `AWS_ROLE_ARN` + a projected OIDC token (IRSA).
   - App listens immediately but runs the **DB migration with retries**.
5. **startupProbe** `/startupz` -> 503 until migration finishes -> then OK. Liveness/readiness are held off meanwhile.
6. **readinessProbe** `/readyz` (does `SELECT 1`) -> OK -> pod IP is added to the Service **Endpoints**.
7. **Frontend** pods start; readiness `/healthz`; added to its Service.
8. **Ingress** controller (nginx / ALB controller) sees the Ingress + ready endpoints and routes traffic.

---
## Stage 5 - Life of one request (click "Buy")
```
Browser -> DNS -> ALB (AWS) / ingress-nginx (local)
        -> frontend pod :8080 (nginx)         [NetworkPolicy: only ingress may enter]
        -> proxy_pass http://backend:3000     [CoreDNS -> ClusterIP -> kube-proxy -> a READY backend pod]
        -> backend: validates input, INSERT INTO orders ...   [NetworkPolicy: backend -> postgres:5432]
              -> postgres-0 (StatefulSet, PVC on EBS)
        -> backend: PutObject to S3                           [NetworkPolicy: egress 443]
              SDK finds web-identity token -> STS AssumeRoleWithWebIdentity
              -> temp creds (role: backend-irsa) -> S3 (KMS-encrypted) via VPC gateway endpoint
        -> UPDATE orders SET receipt_key ; 201 JSON response
        -> frontend renders the order table
```
Failure behaviour you should mention:
- **S3 fails** -> order is still saved; receipt key stays null; error logged (graceful degradation).
- **DB down** -> `/readyz` fails -> pods leave the Service (no restarts, liveness doesn't depend on DB) -> users get errors quickly, recovery is automatic when DB returns.

---
## Stage 6 - Runtime: autoscaling & self-healing
```
Traffic rises -> backend CPU > 60% of request (100m)
  -> HPA (metrics-server every 15s) adds pods (up to +100% / 30s, max 8)
  -> if nodes are full: pods Pending -> Cluster Autoscaler adds an EC2 node (ASG max 9)
Traffic falls -> HPA waits 300s stabilization, removes 1 pod/min
  -> CA removes empty nodes (respects PDB)
Pod crashes     -> kubelet restarts container (liveness) / ReplicaSet replaces pod
Node dies       -> pods rescheduled on other nodes/AZs; PDB + spread keep >= 1 serving
```

---
## Stage 7 - Releasing a new version (zero downtime)
1. Jenkins pushes `backend:<sha>` and updates the image in the overlay.
2. Deployment does a **rolling update**: `maxSurge 1, maxUnavailable 0` - new pod must pass readiness before an old one is terminated.
3. Old pod termination: readiness -> 503, `preStop sleep 5` (LB deregisters), SIGTERM -> app drains, exits within 30 s.
4. If the new pods never become ready, the rollout stalls, old pods keep serving, pipeline fails and runs `rollout undo`.

---
## Stage 8 - Security layers (defence in depth, outside -> inside)
| Layer | Control |
|---|---|
| Edge | ALB (add ACM TLS + WAF), only 80/443 |
| Network | private subnets, SG, default-deny NetworkPolicies, S3 via VPC endpoint |
| Identity | IAM + OIDC + IRSA (per-pod roles, no keys), IMDSv2 hop-limit 1 |
| Authorisation | RBAC namespaced; developers read-only, CI limited |
| Workload | PSA restricted, non-root, read-only FS, no caps, resource limits |
| Data | KMS on S3, EBS, etcd secrets; TLS-only bucket policy; versioning |
| Secrets | Secrets Manager + External Secrets, never in Git |
| Supply chain | Trivy, ECR scan + immutable tags, pinned versions |
| Audit | EKS control-plane logs, CloudTrail (STS sessions per pod SA), VPC flow logs |

---
## Stage 9 - Observability & operations
- `/metrics` (Prometheus): request rate, errors, latency histogram, orders counter. JSON logs -> stdout -> CloudWatch.
- Alerts ([alerts.yaml](../monitoring/alerts.yaml)): page on error-rate/latency (SLO), ticket on HPA maxed / Pending pods / PVC full / crash loops.
- Debug flow: `get pods` -> `describe` (events) -> `logs --previous` -> `top` -> `get hpa` -> check recent rollout -> `rollout undo`.

---
## 30-second recap for the end of your answer
"Code -> Jenkins (test, scan, build, push by git SHA) -> Terraform-built EKS in 3 AZs -> Kustomize manifests -> pods start
behind startup/readiness probes -> ALB -> nginx -> API -> Postgres + S3 (via IRSA/OIDC, no keys) -> HPA and Cluster Autoscaler scale it ->
rolling updates with auto-rollback -> network policies, RBAC, PSA, KMS and alerts keep it safe and observable."
