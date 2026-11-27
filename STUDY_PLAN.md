# 24-Day Study Plan (1 hour per day) - ShopFront on Kubernetes / AWS EKS

**Goal:** after 24 days you can explain this project end to end, in your own words, in an interview.

## How to use this plan
Each day has the same 3 parts (about 60 minutes):

| Part | Time | What to do |
|---|---|---|
| Learn | 30 min | Read the listed file(s). Don't try to memorise YAML; understand *what problem each block solves*. |
| Try | 15 min | Run the small command or make a tiny change. |
| Explain back | 15 min | Answer the questions out loud, as if to an interviewer. Write 3-5 lines in your own notebook. |

Rules:
1. **Never skip "Explain back".** Interviews test explanation, not reading.
2. If a day takes more than an hour, stop. Continue tomorrow; nothing is lost.
3. Every 7th day is a review day. Do not learn anything new.
4. Docker/kind commands depend on your machine and network (see the note in [README.md](../README.md)). Days marked **(optional run)** can be done as reading only.
   Commands marked **[checked]** were run successfully while building this project.

**The one-sentence story you are working towards:**
> Code goes through Jenkins (test, scan, build) into an image; Kubernetes runs it as pods behind probes, a Service and an Ingress;
> pods use IAM roles through OIDC/IRSA to reach S3 without keys; autoscalers add pods and nodes under load; RBAC, NetworkPolicies and
> encryption keep it safe; Terraform builds all the AWS parts.

## Mini dictionary (come back here whenever a word is new)
| Word | Plain meaning |
|---|---|
| Container / image | An app packaged with everything it needs / the template to start one |
| Pod | The smallest unit Kubernetes runs: one or more containers together |
| Deployment | "Keep N copies of this pod running; update them gently" |
| Service | A stable name + IP in front of changing pods (internal load balancer) |
| Ingress / ALB | The front door from the internet to your Services |
| Namespace | A folder-like boundary inside the cluster (`shopfront`) |
| ConfigMap / Secret | Settings / sensitive settings given to pods |
| Probe | A health check Kubernetes runs against the app |
| HPA | Adds/removes **pods** based on load |
| Cluster Autoscaler | Adds/removes **servers (nodes)** when pods don't fit |
| RBAC | Who may do what *inside Kubernetes* |
| IAM | Who may do what *inside AWS* |
| OIDC / IRSA | The trick that lets a pod become an IAM role without passwords |
| Terraform | Code that creates AWS resources |
| Kustomize | Reuse the same YAML with small per-environment changes (local vs EKS) |

---
# WEEK 1 - Foundations: what the app is and how it is packaged

### Day 1 - The big picture (no commands)
- **Learn:** the diagram in [README.md](../README.md); PDF page 1 ([PDF](ShopFront-Architecture-and-Interview-CheatSheet.pdf)); "Stage 0" in [END_TO_END_WALKTHROUGH.md](END_TO_END_WALKTHROUGH.md).
- **Try:** draw the 3 tiers on paper from memory: Browser -> frontend -> backend -> Postgres + S3.
- **Explain back:** What does each tier do? What happens when a user clicks "Buy"?

### Day 2 - The backend code
- **Learn:** [app/backend/src/server.js](../app/backend/src/server.js). Find: the 4 health/metrics endpoints, `/api/products`, `/api/orders`, and where S3 is called.
  Ignore details of Express; just follow the flow.
- **Try:** read [api.test.js](../app/backend/test/api.test.js) and say what each test proves.
- **Explain back:** Why is there a `/healthz` and a separate `/readyz`? What happens to the order if S3 fails? (Answer is in the code comments.)

### Day 3 - Docker images
- **Learn:** [backend Dockerfile](../app/backend/Dockerfile), [frontend Dockerfile](../app/frontend/Dockerfile), [nginx.conf](../app/frontend/nginx.conf).
  Key ideas: multi-stage build (small image), non-root user, no secrets in the image.
- **Try [checked]** run the unit tests in a container, so you don't need Node installed:
  ```powershell
  docker run --rm -v "${PWD}/app/backend:/w" -w /w node:20-alpine sh -c "npm ci && npm test"
  ```
- **Explain back:** Image vs container? Why run as non-root? Why multi-stage?

### Day 4 - Run everything with docker compose **(optional run)**
- **Learn:** [docker-compose.yml](../docker-compose.yml): 4 services (postgres, s3mock, backend, frontend). Compose is "Kubernetes-lite" for one machine.
- **Try:** `docker compose up --build`, open http://localhost:8081, click Buy, then `docker compose down`.
  (If it fails because of your network, just read the file; Kubernetes days don't depend on this.)
- **Explain back:** What does `depends_on` / `healthcheck` do? How does the backend find Postgres? (service name = hostname)

### Day 5 - Kubernetes basics: Pod, Deployment, Service
- **Learn:** the top of [k8s/base/20-backend.yaml](../k8s/base/20-backend.yaml): `Service` then `Deployment`. Read only `selector`, `labels`, `image`, `ports`.
  Concept: labels connect a Service to pods.
- **Try [checked]:** see the final YAML that would be applied:
  ```powershell
  kubectl kustomize k8s/overlays/local | more
  ```
- **Explain back:** Pod vs Deployment vs Service? What happens if one pod dies?

### Day 6 - Configuration: ConfigMap, Secret, Kustomize
- **Learn:** [02-configmap.yaml](../k8s/base/02-configmap.yaml), [base/kustomization.yaml](../k8s/base/kustomization.yaml), [overlays/local/kustomization.yaml](../k8s/overlays/local/kustomization.yaml), [overlays/eks/kustomization.yaml](../k8s/overlays/eks/kustomization.yaml).
  Idea: **base = same everywhere, overlay = what differs** (S3 endpoint, secrets, IRSA annotation, ingress class).
- **Try:** compare outputs and spot the differences:
  ```powershell
  kubectl kustomize k8s/overlays/local > $env:TEMP\local.yaml
  kubectl kustomize k8s/overlays/eks   > $env:TEMP\eks.yaml
  fc $env:TEMP\local.yaml $env:TEMP\eks.yaml | more
  ```
- **Explain back:** Why Kustomize overlays instead of copy-pasting YAML? Why is a Secret generated in local but not in EKS?

### Day 7 - REVIEW week 1
Re-draw the architecture from memory. Answer aloud: *What is the project? What are the 3 tiers? How is it packaged and configured?*
Tick off the dictionary words you can explain without looking.

---
# WEEK 2 - Reliability: keeping it running

### Day 8 - Probes
- **Learn:** probes in [20-backend.yaml](../k8s/base/20-backend.yaml) (`startupProbe`, `readinessProbe`, `livenessProbe`) + matching code in `server.js` (`started`, `shuttingDown`).
- **Explain back (a top interview question):** Difference between liveness and readiness? Why must liveness **not** check the database? What does the startup probe protect?

### Day 9 - Resources: requests, limits, quotas
- **Learn:** `resources:` in the backend Deployment; [01-quota-limits.yaml](../k8s/base/01-quota-limits.yaml).
- **Try:** write down for backend: request, limit, what happens if CPU goes over the limit, what happens if memory goes over (OOMKilled, exit 137).
- **Explain back:** Request vs limit? Why does HPA need requests?

### Day 10 - HPA (autoscaling pods)
- **Learn:** the `HorizontalPodAutoscaler` at the bottom of [20-backend.yaml](../k8s/base/20-backend.yaml); "Stage 6" in the walkthrough; PDF page 3 left diagram.
- **Try (optional run):** with a running cluster: `kubectl -n shopfront get hpa -w` while running [scripts/load-test.ps1](../scripts/load-test.ps1).
- **Explain back:** What triggers scale-up? Why is scale-down slower? What is `metrics-server`? Why is `replicas` not set in the Deployment?

### Day 11 - Safe releases: rolling update, PDB, spreading
- **Learn:** `strategy`, `lifecycle.preStop`, `topologySpreadConstraints`, and the `PodDisruptionBudget` in the same file. PDF page 3 right diagram.
- **Explain back:** What does `maxUnavailable: 0` guarantee? What happens if the new version never becomes Ready? What is a PDB protecting against?

### Day 12 - The database tier
- **Learn:** [10-postgres.yaml](../k8s/base/10-postgres.yaml): StatefulSet, headless Service, `volumeClaimTemplates` (PVC).
- **Explain back:** Why StatefulSet and not Deployment? What is a PVC? Why would production use RDS instead? (backups, failover, patching)

### Day 13 - Networking: Service -> Ingress -> ALB
- **Learn:** [30-frontend.yaml](../k8s/base/30-frontend.yaml), [50-ingress.yaml](../k8s/base/50-ingress.yaml), the Ingress patch in the EKS overlay. "Stage 5" in the walkthrough (life of a request).
- **Explain back:** Trace a request from browser to Postgres, naming every hop (Ingress/ALB -> frontend Service -> nginx -> backend Service -> pod -> Postgres).

### Day 14 - REVIEW week 2 + failure drills
- Walk through the drill table in [README.md](../README.md#lab-4---failure-drills). For each, say **what you expect before you look** (run them if you have a cluster).
- Explain back: *"What keeps this app available when a pod, a node or the database misbehaves?"*

---
# WEEK 3 - Security and AWS identity (the part interviewers love)

### Day 15 - RBAC (access inside Kubernetes)
- **Learn:** [03-rbac.yaml](../k8s/base/03-rbac.yaml): ServiceAccount, Role, RoleBinding.
- **Try (optional run):** `kubectl auth can-i get secrets --as=system:serviceaccount:shopfront:jenkins-deployer -n shopfront` should say `no`.
- **Explain back:** Role vs ClusterRole? Why can the deployer not read Secrets? Why does the backend ServiceAccount have no permissions?

### Day 16 - Hardening: NetworkPolicy, Pod Security, container settings
- **Learn:** [40-networkpolicies.yaml](../k8s/base/40-networkpolicies.yaml), [00-namespace.yaml](../k8s/base/00-namespace.yaml) (PSA labels), `securityContext` blocks in the Deployments.
- **Explain back:** What is "default deny"? Which traffic is explicitly allowed? Name 4 container hardening settings and what attack each reduces.

### Day 17 - IAM, OIDC and IRSA  (spend extra time here)
- **Learn:** the comment block at the top of [terraform/irsa.tf](../terraform/irsa.tf); PDF page 2 bottom diagram.
  Learn the 6 steps in order: OIDC provider -> role trust policy -> annotated ServiceAccount -> injected token -> STS AssumeRoleWithWebIdentity -> temporary credentials.
- **Try:** find in `irsa.tf` the two `condition` lines (`sub` and `aud`) and say what each stops.
- **Explain back:** Why is IRSA better than putting an access key in a Secret? Than the node's IAM role? What breaks if the namespace in the trust policy is wrong?

### Day 18 - AWS data services: S3, KMS, Secrets Manager, ECR
- **Learn:** [terraform/s3-ecr-secrets.tf](../terraform/s3-ecr-secrets.tf) and [overlays/eks/external-secret.yaml](../k8s/overlays/eks/external-secret.yaml).
- **Explain back:** List 5 protections on the S3 bucket. Where does the DB password live, and how does it reach the pod without being in Git? Why immutable image tags in ECR?

### Day 19 - Terraform basics: VPC and EKS
- **Learn:** what Terraform is (declare -> plan -> apply -> state). Read [main.tf](../terraform/main.tf), [vpc.tf](../terraform/vpc.tf), [eks.tf](../terraform/eks.tf).
- **Try [checked]:**
  ```powershell
  cd terraform; terraform validate
  ```
  (`plan`/`apply` need an AWS account and cost money; not required to learn.)
- **Explain back:** Why private subnets for nodes? Why remote state with locking? What does `enable_irsa = true` create?

### Day 20 - Terraform add-ons and the Cluster Autoscaler
- **Learn:** [addons.tf](../terraform/addons.tf), [outputs.tf](../terraform/outputs.tf). Re-read "Stage 6" for how HPA and Cluster Autoscaler chain.
- **Explain back:** HPA vs Cluster Autoscaler vs Karpenter vs VPA vs KEDA, one sentence each.

### Day 21 - REVIEW week 3
Explain, without notes: *"How does a pod upload to S3 securely?"* and *"What are the layers of security in this project?"* (PDF page 4 top diagram).

---
# WEEK 4 - Delivery, operations and interview practice

### Day 22 - CI/CD with Jenkins
- **Learn:** [jenkins/Jenkinsfile](../jenkins/Jenkinsfile) stage by stage; PDF page 3 top diagram.
- **Explain back:** Why tag images with the git SHA, never `latest`? What does the Trivy stage do? What happens when deployment fails? How does Jenkins authenticate to AWS without stored keys?

### Day 23 - Monitoring, alerts and SLOs
- **Learn:** [monitoring/alerts.yaml](../monitoring/alerts.yaml) and the metrics code in `server.js`.
- **Explain back:** What is an SLO? Which alerts page a human, which only create a ticket, and why? Walk through the "high error rate" runbook in [INTERVIEW_GUIDE.md](INTERVIEW_GUIDE.md#6-runbook-high-error-rate).

### Day 24 - Full interview rehearsal
1. Set a timer for 5 minutes and narrate the whole project using [END_TO_END_WALKTHROUGH.md](END_TO_END_WALKTHROUGH.md) as a skeleton (stages 0 to 9).
2. Answer 10 random questions from [INTERVIEW_GUIDE.md](INTERVIEW_GUIDE.md) section 5 and PDF page 5.
3. Finish with the "what I would improve for production" list, and be upfront about what you have and haven't run (see "Validation status" in [README.md](../README.md)).

---
## After day 24
- Run the full local deployment and the failure drills yourself (the best confidence boost).
- Make one small change end to end: e.g. change the HPA target to 50 %, render with `kubectl kustomize`, explain the effect.
- Learn the next-level topics listed in "what I would improve": RDS, Argo CD (GitOps), Karpenter, EKS Pod Identity.

## Quick progress tracker
Copy into your notes and tick:
`[ ] D1 [ ] D2 [ ] D3 [ ] D4 [ ] D5 [ ] D6 [ ] D7  |  [ ] D8 [ ] D9 [ ] D10 [ ] D11 [ ] D12 [ ] D13 [ ] D14  |  [ ] D15 [ ] D16 [ ] D17 [ ] D18 [ ] D19 [ ] D20 [ ] D21  |  [ ] D22 [ ] D23 [ ] D24`
