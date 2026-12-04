# Three-tier application on AWS EKS: interview guide

Source: [NoteGPT transcript PDF](./NoteGPT_Transcript_Deploying%20a%20Three-tier%20Application%20LIVE%20on%20AWS%20EKS%20as%20a%20DevOps%20Engineer.pdf).

This guide describes the application in the transcript, **not** the separate Node.js app in this repository's `k8s` folder. The transcript is automatically generated and does not include every command or the complete manifests. Where it is unclear, this guide says so rather than guessing exact values.

## 1. Architecture

```mermaid
flowchart TD
    User["User's browser"] --> DNS["DNS: application domain"]
    DNS --> ALB["AWS Application Load Balancer"]

    subgraph EKS["Amazon EKS cluster"]
        subgraph Workshop["workshop namespace"]
            Ingress["Ingress rules: / and /api"]
            FrontSvc["Frontend Service"]
            Front["React frontend Pods"]
            ApiSvc["API Service"]
            Backend["Node.js API Pods"]
            MongoSvc["MongoDB Service"]
            Mongo["MongoDB Pod"]
            Secret["Kubernetes Secret: DB credentials"]
        end
        Controller["AWS Load Balancer Controller<br/>kube-system namespace"]
    end

    ALB -->|"/"| FrontSvc --> Front
    ALB -->|"/api"| ApiSvc --> Backend
    Backend --> MongoSvc --> Mongo
    Secret -. "Credentials" .-> Mongo
    Ingress -. "Desired routing configuration" .-> Controller
    Controller -. "Creates/configures ALB and target groups" .-> ALB

    GitHub["Application source: GitHub"] --> Build["Build React and Node.js images with Docker"]
    Build --> ECR["Amazon ECR"]
    ECR -. "Images pulled by cluster" .-> Front
    ECR -. "Images pulled by cluster" .-> Backend
```

**Request flow:** Browser -> DNS -> ALB -> frontend Service -> React frontend. The browser then requests `/api` through the ALB -> API Service -> Node.js -> MongoDB Service -> MongoDB.

The browser sends API requests back through the ALB; it does not connect directly to the internal Service. The ALB is an AWS resource outside the cluster. The controller runs inside Kubernetes and reconciles Ingress configuration into AWS resources; it is not itself the load balancer.

**Image flow:** GitHub source -> Docker build -> ECR -> EKS workloads. MongoDB uses an existing image rather than an application image built in the demo.

**Three tiers:**
1. **Presentation:** React displays the application.
2. **Business logic:** Node.js API processes requests.
3. **Data:** MongoDB stores application data.

## 2. Practice sequence

1. **Read the application:** Identify frontend and backend folders, Dockerfiles, entry points, listening ports and database connection settings.
2. **Containerize:** Build each image and run it locally. Inspect `docker ps` and `docker logs`. The backend may report a database connection failure until MongoDB is available.
3. **Publish:** Create ECR repositories, authenticate Docker, tag and push the images. Update the application manifests to reference your own image URIs.
4. **Create and connect to EKS:** Provision a cluster, configure `kubectl` and check its nodes. AWS resources cost money; check current pricing and set a budget before starting.
5. **Deploy in dependency order:** Create the `workshop` namespace, MongoDB Secret, database Deployment and Service; then API Deployment and Service; then frontend Deployment and Service. Check Pods and logs after each stage.
6. **Expose the application:** Configure the controller's IAM permissions and service account, install the AWS Load Balancer Controller with Helm, then apply the Ingress. Point a DNS record at the resulting ALB hostname.
7. **Verify:** Open the frontend, create a task, inspect API logs and confirm data in MongoDB. Test what happens when a Pod is deleted.
8. **Clean up:** Remove the Ingress and wait for its ALB to be deleted before deleting the cluster. Verify cleanup of the EC2 workstation, ECR images, DNS records and any remaining AWS resources.

## 3. Commands explicitly present in the transcript

These are the intelligible command strings in the transcript, grouped by purpose. Page numbers refer to the PDF. They are **transcribed**, not necessarily complete, valid or safe to run. The transcript also describes actions performed in the AWS console and commands whose full arguments are not captured.

| Transcript command or fragment | Purpose | PDF page |
|---|---|---|
| `git clone` | Clone the source repository; URL not captured | 4 |
| `npm start` | Start the frontend | 5-6 |
| `npm install` | Install Node.js dependencies | 5-6, 10 |
| `sudo apt-get update` | Update Ubuntu package lists | 6 |
| `sudo apt-get install docker.io` | Install Docker on Ubuntu | 6 |
| `docker ps` | List running containers | 6-8, 11 |
| `echo $USER` | Print current Linux username | 6 |
| `sudo chown $USER` | Transcript fragment for changing Docker socket ownership; incomplete and not recommended | 6-7 |
| `docker build -t three tier front end .` | Transcribed image build; tag contains spaces and is not reliable as written | 7 |
| `docker logs` | Inspect container logs; container argument omitted | 11 |
| `AWS configure` | Configure AWS CLI credentials; CLI command is lowercase `aws configure` | 9 |
| `docker push` | Push an image; image URI omitted | 10 |
| `node index.js` | Run the backend entry point | 10 |
| `chmod +x` | Make a downloaded binary executable; filename omitted | 12 |
| `kubectl version` | Check kubectl version | 12 |
| `eksctl create cluster` | Create the EKS cluster; full flags not captured | 12 |
| `kubectl get nodes` | Inspect cluster nodes | 14 |
| `AWS EKS update-kubeconfig` | Configure kubectl for EKS; full flags not captured | 14 |
| `kubectl create namespace workshop` | Create the application namespace | 17 |
| `kubectl apply -f deployed` | Apply a deployment; filename is uncertain | 17 |
| `kubectl apply -f secret.yaml` | Create the Secret | 18 |
| `kubectl get pods` | List Pods; namespace described separately | 18, 21, 28 |
| `kubectl get svc` | List Services; namespace described separately | 18 |
| `kubectl apply -f service.yaml` | Apply a Service | 18 |
| `kubectl logs` | View Pod logs; name and namespace described separately | 19 |
| `kubectl apply -f frontend-deployed.yaml` | Apply frontend deployment; verify actual filename | 21 |
| `kubectl apply -f frontend-service.yaml` | Apply frontend Service | 21 |
| `kubectl create serviceaccount` | Mentioned during controller setup; complete IRSA command not captured | 23 |
| `sudo snap install helm` | Install Helm as described in the demo | 25 |
| `helm list` / `helm repo list` | List Helm releases / configured repositories | 25 |
| `kubectl apply -f full-stack-lb.yaml` | Apply the Ingress manifest | 27 |
| `show DBs` | MongoDB shell operation; correct syntax is `show dbs` | 28 |
| `use "to do"` | Transcribed database selection; database name is uncertain | 28-29 |
| `kubectl delete cluster <cluster-name>` | **Incorrect:** kubectl does not delete EKS clusters this way; see cleanup below | 29 |

Other operations are described but their full command lines are **not** supplied: SSH login and key permissions; Docker run, stop, tag and ECR login; installing AWS CLI, kubectl and eksctl; base64 encoding/decoding; creating the IAM policy and OIDC provider; creating the IAM service account; adding/updating the Helm repo and installing the chart; inspecting the controller; entering MongoDB; and querying its collection. Reconstruct them from the real project files and current AWS documentation rather than treating this transcript as a copy-and-paste script.

## 4. Practical command templates

The following are **reconstructed examples**, not verbatim transcript commands. The original source URL, manifest layout, actual image names, backend port and some installation details are missing or inconsistent in the PDF. Run the Linux commands on the Ubuntu workstation described in the video; replace placeholders and check the actual project first. The three-tier source code and manifests are not included in this repository.

### Build and inspect containers

```bash
git clone <REPOSITORY_URL>
cd <FRONTEND_DIRECTORY>
docker build -t three-tier-frontend:latest .
docker run -d --name frontend-test -p 3000:3000 three-tier-frontend:latest
docker ps
docker logs frontend-test
docker stop frontend-test

cd <BACKEND_DIRECTORY>
docker build -t three-tier-backend:latest .
docker run -d --name backend-test -p <HOST_PORT>:<CONTAINER_PORT> three-tier-backend:latest
docker logs backend-test
docker stop backend-test
```

Use the port from the backend source and its Docker configuration: the transcript contradicts itself about port 80 versus 8080. Docker socket access grants powerful host privileges; do not copy the transcript's socket-ownership shortcut as a security practice.

### Publish images

For **private ECR**, an example login, tag and push is:

```bash
aws ecr get-login-password --region <REGION> | docker login --username AWS --password-stdin <ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com
docker tag three-tier-frontend:latest <ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com/<FRONTEND_REPOSITORY>:latest
docker push <ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com/<FRONTEND_REPOSITORY>:latest
docker tag three-tier-backend:latest <ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com/<BACKEND_REPOSITORY>:latest
docker push <ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com/<BACKEND_REPOSITORY>:latest
```

Create the repositories first and ensure your EKS nodes can pull the images. The video also refers to **public ECR**, which uses different login and image URLs: use the appropriate ECR console's **View push commands** rather than mixing public and private formats. Prefer temporary credentials and least-privilege IAM over long-lived admin keys.

### Create and inspect an EKS cluster

```bash
eksctl create cluster --name three-tier-cluster --region us-west-2 --node-type t2.medium --nodes 2 --nodes-min 2 --nodes-max 2
aws eks update-kubeconfig --region us-west-2 --name three-tier-cluster
kubectl get nodes
kubectl create namespace workshop
kubectl get pods -n workshop
kubectl get svc -n workshop
```

The cluster command reconstructs the demo's stated settings, not an exact transcription. Check regional availability, quotas and cost. A node-group maximum of two does not itself configure automatic scaling.

### Deploy and troubleshoot

From the appropriate manifest directories, and after confirming the filenames and namespace:

```bash
kubectl apply -f secret.yaml
kubectl apply -f <MONGODB_DEPLOYMENT_FILE>
kubectl apply -f <MONGODB_SERVICE_FILE>
kubectl apply -f <BACKEND_DEPLOYMENT_FILE>
kubectl apply -f <BACKEND_SERVICE_FILE>
kubectl apply -f frontend-deployed.yaml
kubectl apply -f frontend-service.yaml
kubectl get pods,svc -n workshop
kubectl describe pod <POD_NAME> -n workshop
kubectl logs <POD_NAME> -n workshop
```

Use the correct `-n workshop` if the manifest does not declare the namespace. Never commit real database credentials. Base64 is **encoding, not encryption**; Kubernetes Secrets require appropriate access controls and encryption at rest.

### Ingress and database checks

Install the AWS Load Balancer Controller using the current [AWS installation guide](https://docs.aws.amazon.com/eks/latest/userguide/lbc-helm.html). It covers the IAM policy, OIDC/IRSA or another supported identity method, service account, Helm chart and required settings. Installing the controller alone does not create the application's ALB: an appropriate Ingress must be reconciled.

```bash
kubectl get deployment -n kube-system aws-load-balancer-controller
kubectl apply -f full-stack-lb.yaml
kubectl get ingress -n workshop
kubectl describe ingress <INGRESS_NAME> -n workshop
kubectl logs <BACKEND_POD_NAME> -n workshop
kubectl exec -it <MONGODB_POD_NAME> -n workshop -- sh
```

Inside the database container, use the MongoDB shell and authentication options appropriate to its installed version and configuration. The transcript describes listing databases, selecting the application database, and querying a task collection, but does not reliably capture the exact command or collection name. Do not put real passwords in shell history.

### Cleanup: destructive, run only after confirming the target

```bash
# Review the active context and resource before deleting anything.
kubectl config current-context
kubectl get ingress -n workshop

# Delete only the demo Ingress. Wait for AWS to remove its ALB.
kubectl delete -f full-stack-lb.yaml

# Confirm the cluster name and region first; this destroys the cluster.
eksctl delete cluster --name three-tier-cluster --region us-west-2
```

Check the AWS console for leftover billable resources, including load balancers, storage volumes, the workstation and ECR images. Delete only resources you own and no longer need. Persistent storage was not clearly demonstrated in the transcript; removing a database workload without a properly configured persistent volume can lose data.

## 5. Interview talking points

**60-second explanation**

> I studied a three-tier application deployment on AWS EKS. The presentation tier is React, the business tier is a Node.js API, and MongoDB is the data tier. The frontend and backend are packaged as Docker images and published to ECR. Kubernetes Deployments run the application containers, and Services provide stable internal endpoints. An Ingress defines `/` and `/api` routes, and the AWS Load Balancer Controller configures an ALB to expose those routes. The API connects to MongoDB through its internal Service, with credentials supplied by a Kubernetes Secret. I would verify Pods, logs, routing and persistence, and clean up cloud resources afterward.

Describe this as **studied** until you have actually performed the lab; replace it with your own observations once you have.

| Question | Strong short answer |
|---|---|
| Deployment vs Service? | A Deployment manages desired Pods and updates; a Service provides a stable endpoint for selected Pods. |
| Ingress vs controller vs ALB? | Ingress declares HTTP routing, the controller reconciles it, and the AWS ALB handles incoming traffic. |
| How does the API find MongoDB? | Through the MongoDB Service's cluster DNS name and port, subject to correct namespace and configuration. |
| Why ECR? | It stores and distributes container images; EKS workloads pull the selected image. |
| What happens when a Pod fails? | The workload controller attempts to restore the desired replica count. This alone does not guarantee application availability or data persistence. |
| What would you improve for production? | Persistent database storage and backups, least-privilege IAM, secret management, health probes, resource limits, TLS, monitoring and a tested recovery process. |

**Corrections worth remembering:** A Kubernetes cluster is provisioned separately from applying a Deployment. A headless Service uses `clusterIP: None`; it is not defined by the absence of an external IP. ALB operates at HTTP/HTTPS application layer; NLB primarily handles transport-layer protocols. `kube-system` is a namespace, not a master node.
