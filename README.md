# ShopFront - 3-tier microservices on Kubernetes / AWS EKS (SRE-style hands-on project)

A small but production-shaped system. It is designed to run **on your laptop** (kind + Docker) and to deploy to
**AWS EKS** with Terraform using the same Kubernetes manifests (Kustomize overlays).

```
                        Internet
                           |
        (local) ingress-nginx  /  (AWS) ALB  <-- AWS Load Balancer Controller
                           |
              +------------+-------------+
              |   frontend (nginx, 2-6)  |   Tier 1  - HPA on CPU
              +------------+-------------+
                           | /api/*   (NetworkPolicy: frontend -> backend only)
              +------------+-------------+
              |  backend (Node/Express)  |   Tier 2  - HPA 2-8, probes, IRSA
              +------+-------------+-----+
                     |             |
          PostgreSQL |             | receipts
        StatefulSet+PVC            |  (local) s3mock  /  (AWS) S3 + KMS via IRSA
                  Tier 3
```

## Where things are

| Concern | Location |
|---|---|
| App code + Dockerfiles (multi-stage, non-root) | [app/](app) |
| Kubernetes manifests (Kustomize base + overlays) | [k8s/](k8s) |
| HPA, PDB, probes, topology spread, rolling updates | [k8s/base/20-backend.yaml](k8s/base/20-backend.yaml) |
| RBAC, ServiceAccounts | [k8s/base/03-rbac.yaml](k8s/base/03-rbac.yaml) |
| NetworkPolicies (default-deny) | [k8s/base/40-networkpolicies.yaml](k8s/base/40-networkpolicies.yaml) |
| Pod Security (restricted), quotas | [00-namespace.yaml](k8s/base/00-namespace.yaml), [01-quota-limits.yaml](k8s/base/01-quota-limits.yaml) |
| Local overlay (S3 mock, dev secret) / EKS overlay (IRSA, ALB, External Secrets) | [k8s/overlays/local](k8s/overlays/local), [k8s/overlays/eks](k8s/overlays/eks) |
| Local cluster (3 fake AZs) and scripts | [kind/kind-config.yaml](kind/kind-config.yaml), [scripts/](scripts) |
| CI/CD | [jenkins/Jenkinsfile](jenkins/Jenkinsfile) |
| AWS infra: VPC, EKS, OIDC, IRSA, S3, KMS, ECR, Secrets Manager, add-ons | [terraform/](terraform) |
| Prometheus alert rules | [monitoring/alerts.yaml](monitoring/alerts.yaml) |
| End-to-end walkthrough (interview script) | [docs/END_TO_END_WALKTHROUGH.md](docs/END_TO_END_WALKTHROUGH.md) |
| **New to DevOps? Start here: 24-day, 1 hour/day study plan** | [docs/STUDY_PLAN.md](docs/STUDY_PLAN.md) |
| Interview guide, Q&A, runbook | [docs/INTERVIEW_GUIDE.md](docs/INTERVIEW_GUIDE.md) |
| Architecture diagrams + cheat sheet (PDF) | [docs/ShopFront-Architecture-and-Interview-CheatSheet.pdf](docs/ShopFront-Architecture-and-Interview-CheatSheet.pdf) (source: [architecture.html](docs/architecture.html)) |

## Prerequisites (Windows)
Docker Desktop (running), `kubectl`, `kind` (script falls back to `%USERPROFILE%\bin\kind.exe`), `terraform`, `helm`, optional `aws` CLI.
Node is **not** needed on the host; tests run in a container.

## Lab 1 - docker compose (no Kubernetes)
```powershell
docker compose up --build
# UI http://localhost:8081   API http://localhost:3000/api/products
```

## Lab 2 - local Kubernetes (kind)
```powershell
.\scripts\local-up.ps1          # cluster + ingress + metrics-server + images + app
# open http://shop.localtest.me:8080   (localtest.me resolves to 127.0.0.1)
kubectl -n shopfront get pods,hpa,pdb,netpol
.\scripts\local-down.ps1        # destroy everything
```
Third-party images are pulled by host Docker and side-loaded into the nodes. This is needed behind corporate
TLS-inspecting proxies, where the kind nodes cannot pull images themselves.

## Lab 3 - autoscaling
```powershell
kubectl -n shopfront get hpa -w                 # terminal 1
kubectl -n shopfront get pods -w                # terminal 2
.\scripts\load-test.ps1 -Seconds 150            # terminal 3
```
The backend scales 2 -> up to 8 when CPU exceeds 60 % of the request (100m). Scale-down waits 300 s.

## Lab 4 - failure drills
| Drill | Command | Expected |
|---|---|---|
| Kill a pod | `kubectl -n shopfront delete pod -l app=backend --wait=false` | no user impact (2+ replicas, readiness) |
| DB outage | `kubectl -n shopfront scale sts/postgres --replicas=0` | backend pods NotReady, not restarted; recovers when DB returns |
| Bad release | `kubectl -n shopfront set image deploy/backend backend=shopfront-backend:does-not-exist` | rollout stalls, old pods serve; `kubectl rollout undo deploy/backend` |
| Node drain | `kubectl drain shopfront-worker --ignore-daemonsets --delete-emptydir-data` | PDB keeps >= 1 pod; pods reschedule to other "AZs" |
| Network policy | `kubectl -n shopfront run t --rm -it --image=busybox --restart=Never -- wget -qO- -T3 backend:3000/healthz` | blocked (only frontend may call backend) |
| RBAC | `kubectl auth can-i get secrets --as=system:serviceaccount:shopfront:jenkins-deployer -n shopfront` | `no` |

## Lab 5 - Jenkins (optional, local)
```powershell
docker compose -f jenkins/docker-compose.yml up -d --build   # http://localhost:9090
```
Create a Pipeline job that uses `jenkins/Jenkinsfile`, parameter `TARGET=local`.

## Lab 6 - AWS (Terraform -> EKS)
This costs real money (roughly $0.3-0.5/h). Destroy it afterwards.
```powershell
cd terraform\bootstrap; terraform init; terraform apply            # state bucket (once)
cd ..; terraform init -backend-config="bucket=<state-bucket>" -backend-config="region=ap-south-1"
terraform plan -out tf.plan; terraform apply tf.plan
aws eks update-kubeconfig --name shopfront-prod --region ap-south-1
```
Then replace the placeholder account id (`111111111111`), role ARNs and bucket name in
[k8s/overlays/eks/kustomization.yaml](k8s/overlays/eks/kustomization.yaml) with your Terraform outputs and let Jenkins
(`TARGET=eks`) deploy. To clean up, run `kubectl delete -k k8s/overlays/eks` first (removes the ALB), then `terraform destroy`.

## Validation status (be honest in interviews)
- Verified: backend unit tests pass (6/6, in a Node container); `terraform validate` passes; the local Kustomize overlay renders; a kind cluster was created.
- Not verified: the full local deploy was not completed here, so app pods never reached Ready. The EKS overlay and `docker compose` were not rendered or run. The AWS stack was never planned or applied.
- Locally, S3 is simulated with `adobe/s3mock`; on EKS it is real S3 with IRSA.
