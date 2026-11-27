# Interview guide - ShopFront on EKS

## 1. The 2-minute pitch (memorise)
> "I built a three-tier e-commerce style app - nginx frontend, Node.js API, PostgreSQL - and ran it on Kubernetes,
> first locally on kind with three simulated AZs, then defined the AWS side in Terraform: VPC across 3 AZs, a private-node
> EKS cluster, S3 with KMS, ECR, Secrets Manager. Pods get AWS access through **IRSA** - the cluster's **OIDC** provider is
> registered in IAM, so the backend's ServiceAccount assumes a least-privilege role with short-lived credentials; no access keys anywhere.
> Reliability comes from probes, rolling updates with zero unavailable pods, PodDisruptionBudgets, topology spread, an **HPA** for
> pods and **Cluster Autoscaler** for nodes. Security is layered: restricted Pod Security, non-root read-only containers, default-deny
> NetworkPolicies, namespaced RBAC, secrets from Secrets Manager via External Secrets, immutable ECR tags and Trivy scans in a Jenkins pipeline
> that auto-rolls-back on failure. I rehearsed failure modes - pod kill, DB outage, bad release, node drain - and wrote alerts based on SLOs."

## 2. Request flow & architecture
1. Browser -> **Ingress** (ingress-nginx locally / **ALB** on AWS, `target-type: ip` so the ALB hits pod IPs directly).
2. `frontend` (nginx-unprivileged, port 8080) serves static files and proxies `/api/*` to Service `backend`.
3. `backend` queries `postgres` (StatefulSet, PVC) and writes a receipt JSON to **S3** (`PutObject`, SSE-KMS).
4. Credentials for S3: **IRSA** on AWS; dummy keys + s3mock locally (same code path, `S3_ENDPOINT` switches it).

Why Kustomize overlays? One `base`, two environments differing only in: image refs, secrets source, S3 endpoint / IRSA annotation, ingress class. DRY, no templating language, native to `kubectl`.

## 3. Walk-through by topic (what to say + where to point)

### 3.1 Probes - [20-backend.yaml](../k8s/base/20-backend.yaml)
| Probe | Endpoint | Meaning | Failure action |
|---|---|---|---|
| startup | `/startupz` | DB migration done (up to 2 min) | holds off liveness/readiness; kills if never starts |
| readiness | `/readyz` (checks DB) | can serve traffic | **removed from Service endpoints**, not restarted |
| liveness | `/healthz` (no DB) | process not wedged | container restart |

Key point: **liveness must not depend on the DB** - otherwise a DB blip restarts every pod and amplifies the outage.
Also: readiness flips to 503 on SIGTERM + `preStop sleep 5` + `terminationGracePeriodSeconds: 30` = graceful drain, no dropped requests.

### 3.2 Autoscaling (three layers)
- **HPA** (autoscaling/v2): CPU 60 % + memory 80 % of *requests*, min 2 / max 8, fast scale-up (100 %/30 s), slow scale-down (300 s window, 1 pod/min) to avoid flapping. Needs **metrics-server** and **resource requests**. `replicas` is omitted from the Deployment so `kubectl apply` doesn't fight the HPA.
- **Cluster Autoscaler** ([addons.tf](../terraform/addons.tf)): pods go *Pending* when nodes are full -> CA adds EC2 nodes in the ASG (discovered by tags) -> removes under-used nodes (respecting PDBs). IRSA role limited to ASG actions.
- **Alternatives to mention**: Karpenter (faster, right-sized nodes, spot), **VPA** (right-size requests; don't combine with HPA on same metric), **KEDA** (scale on queue depth/RPS/cron).
- Guard rails: `ResourceQuota` + ASG `max_size` cap cost; HpaMaxedOut alert.

### 3.3 Reliability on node failures / upgrades
`topologySpreadConstraints` (hostname + zone), `PodDisruptionBudget`, `maxUnavailable: 0` rolling update, 3 AZs with one NAT per AZ, EBS volumes pinned per AZ with `WaitForFirstConsumer`, `revisionHistoryLimit` + `rollout undo`.

### 3.4 RBAC - [03-rbac.yaml](../k8s/base/03-rbac.yaml)
- Authentication != authorisation. On EKS, IAM authenticates (access entries map IAM role -> K8s **group**), RBAC authorises.
- `jenkins-deployer` Role: only workload kinds, **only in this namespace**, no Secrets, no RBAC objects.
- `app-viewer` for developers: read pods/logs/events, **no secrets, no exec**.
- Backend SA: empty Role; AWS rights come from IRSA, not RBAC. `automountServiceAccountToken: false` where the pod never calls the API.
- Verify: `kubectl auth can-i --list --as=system:serviceaccount:shopfront:jenkins-deployer -n shopfront`.

### 3.5 OIDC + IRSA - [irsa.tf](../terraform/irsa.tf)  (most asked!)
1. EKS exposes an **OIDC issuer URL**; `enable_irsa = true` creates an **IAM OIDC identity provider** for it.
2. ServiceAccount annotated `eks.amazonaws.com/role-arn: <role>`.
3. The EKS **pod identity webhook** mutates pods: injects `AWS_ROLE_ARN`, `AWS_WEB_IDENTITY_TOKEN_FILE`, and mounts a **projected service-account token** (JWT, audience `sts.amazonaws.com`, ~1 h, auto-rotated).
4. The AWS SDK calls `sts:AssumeRoleWithWebIdentity` with that JWT. STS verifies the signature via the OIDC provider and checks the role's **trust policy**:
   `sub == system:serviceaccount:shopfront:backend-sa` and `aud == sts.amazonaws.com`.
5. STS returns temporary credentials -> S3 call. CloudTrail shows the role session named after the pod's SA.

Why better than node instance role? Per-pod least privilege (node role is shared by every pod), no keys to leak/rotate, auditable. Pair it with **IMDSv2 hop-limit 1** (set in [eks.tf](../terraform/eks.tf)) so pods can't reach the node role anyway.
Newer alternative: **EKS Pod Identity** (no OIDC provider per cluster, simpler cross-account) - know the difference.
Prove it works: `GET /api/whoami` returns `irsa: true`; `kubectl exec ... env | grep AWS_`.

### 3.6 S3 + KMS security - [s3-ecr-secrets.tf](../terraform/s3-ecr-secrets.tf)
Block Public Access (all 4), ownership `BucketOwnerEnforced` (no ACLs), versioning, SSE-KMS with CMK + bucket key, TLS-only bucket policy, lifecycle (IA after 30 d, noncurrent expiry), **S3 gateway VPC endpoint** (private path, no NAT cost). IAM policy for the app: only `PutObject/GetObject` on `receipts/*` and `kms:GenerateDataKey/Decrypt` on that one key.

### 3.7 Secrets
Local: generated dev secret. AWS: password lives in **Secrets Manager** (random, from Terraform) -> **External Secrets Operator** (IRSA, read-only to that one secret ARN) -> K8s Secret. EKS **envelope encryption** of etcd Secrets with KMS. Never in Git / Jenkins vars. Caveat to state: Terraform state contains the generated password -> state bucket is encrypted, versioned, private; alternative is RDS-managed master secret.

### 3.8 Network security
VPC: private subnets for nodes, public only for ALB/NAT, flow logs. K8s: **default-deny** NetworkPolicies, then explicit `ingress -> frontend -> backend -> postgres` and `backend -> S3(443)`; DNS egress allowed. Enforced by VPC CNI network policy (enabled in `vpc-cni` add-on config). Security groups for the cluster managed by EKS; API endpoint CIDR-restricted.

### 3.9 Container & supply-chain security
Multi-stage builds, alpine, **non-root numeric UID**, `readOnlyRootFilesystem`, `drop: ALL` caps, `allowPrivilegeEscalation: false`, seccomp RuntimeDefault - enforced cluster-side by **Pod Security Admission `restricted`**. ECR: immutable tags, scan on push, lifecycle policy. Jenkins: Trivy gate (fail on HIGH/CRITICAL fixable), image tagged with git SHA (never `latest`). Mention next steps: cosign signing + admission policy (Kyverno), SBOM.

### 3.10 CI/CD - [Jenkinsfile](../jenkins/Jenkinsfile)
Checkout -> unit tests (in container) -> render + kubeconform manifests -> build -> Trivy -> push to ECR (or `kind load`) -> `kustomize edit set image` -> `kubectl apply -k` -> `rollout status` -> smoke test -> **post-failure `rollout undo`**.
AWS auth for Jenkins = IRSA role (ECR push + `eks:DescribeCluster`), mapped by an **EKS access entry** to group `shopfront-ci`, which RBAC limits to one namespace. Talk about GitOps (Argo CD) as the evolution: Jenkins builds, Git is the deploy source of truth.

### 3.11 Terraform practices - [terraform/](../terraform)
Remote state in S3 with native locking + versioning (bootstrap stack), pinned provider/module versions, `default_tags`, community modules for VPC/EKS/IRSA, outputs feed the K8s overlay, `terraform plan` reviewed in PR, `fmt/validate` in CI, separate state per environment. Blast radius: split network / cluster / apps stacks in a bigger org.

### 3.12 Observability & SLOs - [alerts.yaml](../monitoring/alerts.yaml)
App exposes Prometheus `/metrics` (RED: rate, errors, duration + default Node metrics) and JSON logs on stdout (Fluent Bit -> CloudWatch). SLO example: 99.5 % success, p95 < 500 ms. Alert on **symptoms** (error rate, latency) with `for:`; ticket on **capacity causes** (HPA maxed, Pending pods, PVC 85 % full). Control-plane logs enabled to CloudWatch.

## 4. What I would improve for real production (say this - it shows maturity)
RDS/Aurora Multi-AZ instead of in-cluster Postgres (backups, PITR, failover); ACM + HTTPS + WAF on the ALB; Karpenter + spot; Argo CD; cosign/Kyverno; Velero or EBS snapshots; private-only API endpoint behind VPN; multi-region DR (RPO/RTO); Pod Identity; cost tags + budgets; chaos testing.

## 5. Quick Q&A
- **Pod is `CrashLoopBackOff`?** `kubectl logs --previous`, `describe pod` (events, exit code 137 = OOM -> raise memory limit), check probes/config/secret.
- **Pod `Pending`?** `describe` -> insufficient CPU/memory (CA should add node; check ASG max / quota), taints, unbound PVC (AZ mismatch), PSA rejection.
- **HPA shows `<unknown>`?** metrics-server missing/unhealthy or no CPU *requests* on the pod.
- **Request vs limit?** Request = scheduling + HPA basis; limit = hard cap (CPU throttled, memory OOM-killed). Memory request≈limit for predictability.
- **Service types?** ClusterIP / NodePort / LoadBalancer; Ingress adds L7 routing; ALB IP mode skips kube-proxy hop.
- **Rolling vs blue/green vs canary?** Rolling here; canary via Argo Rollouts/ALB weighted target groups.
- **Why StatefulSet for DB?** Stable identity + per-pod PVC; (but managed DB preferred).
- **How do you rotate secrets?** Update Secrets Manager; ESO `refreshInterval` syncs; pods pick up on restart (or use Reloader).
- **IRSA fails with `AccessDenied` / `WebIdentityErr`?** SA annotation typo, trust `sub` namespace/name mismatch, OIDC provider thumbprint/URL, `aud` wrong, pod created before annotation (restart), egress to STS blocked by NetworkPolicy.
- **Zero-downtime deploy checklist:** readiness probe, `maxUnavailable: 0`, preStop sleep, SIGTERM handling, PDB, >=2 replicas.
- **Node upgrade without downtime?** Managed node group rolling update honours PDBs; surge nodes first.
- **Cost controls?** Right-size requests (VPA recs), CA scale-down, spot for stateless, gp3, S3 lifecycle, NAT per AZ trade-off (single NAT in dev), ECR lifecycle.

## 6. Runbook: high error rate
1. `kubectl -n shopfront get pods` / `rollout history` - did a deploy just happen? -> `rollout undo`.
2. `kubectl logs -l app=backend --tail=100` - DB errors? S3 `AccessDenied`?
3. DB: `kubectl get sts postgres`, `exec postgres-0 -- pg_isready`, PVC usage.
4. Saturation: `kubectl top pods`, HPA at max? -> raise `maxReplicas`, check node capacity.
5. Dependencies: S3 / Secrets Manager status, IAM changes in CloudTrail.
6. Mitigate first (rollback / scale), root-cause after, write a blameless post-mortem.
