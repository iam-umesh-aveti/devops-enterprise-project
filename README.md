# Enterprise DevOps Platform

Production-grade CI/CD and GitOps platform using Jenkins, Kubernetes, Helm, Kaniko, AWS EKS, and ArgoCD.

## Architecture

GitHub → Jenkins → Kaniko → Amazon ECR → Helm → AWS EKS → ArgoCD

## Tech Stack

- Jenkins
- Kubernetes
- AWS EKS
- Docker
- Kaniko
- Helm
- ArgoCD
- Amazon ECR
- IAM & RBAC

## Features

- Dynamic Jenkins Kubernetes Agents
- Frontend & Backend Deployments
- Docker Image Build & Push
- GitOps Deployment using ArgoCD
- Helm-based Kubernetes Deployment
- EKS Cluster Integration
- Kubernetes RBAC

## Project Structure

```bash
enterprise-devops-platform/
│
├── frontend/
├── backend/
├── enterprise-app/
├── k8s/rbac/
└── Jenkinsfile
```

## Jenkins Pipeline Stages

1. Checkout Code
2. Build Frontend Image
3. Build Backend Image
4. Push Images to ECR
5. Deploy to EKS using Helm

## Future Enhancements

- SonarQube Integration
- Trivy Security Scanning
- Prometheus & Grafana Monitoring
- Terraform Infrastructure Automation
--------------------------------------------------
--------------------------------------------------
--------------------------------------------------
**
Complete Project Flow Explanation**

# Enterprise DevOps CI/CD & GitOps Project

## 1. **Created EC2 Server and Installed Jenkins**

We launched an **EC2 instance** and installed **Jenkins** to use it as the CI/CD server.

### Why we used it
Jenkins automates:
- Code build
- Docker image creation
- Deployment to Kubernetes
- Complete CI/CD workflow

### If not used
Everything becomes manual:
- Manual Docker build
- Manual deployment
- No automation
- No pipeline visibility

---

# 2. **Installed Kubernetes and Kubernetes CLI Plugins in Jenkins**

Installed:
- **Kubernetes Plugin**
- **Kubernetes CLI Plugin**

### Why we used them

## Kubernetes Plugin
Used for:
- Creating dynamic Jenkins agents inside Kubernetes
- Pod template creation
- Running build containers dynamically

## Kubernetes CLI Plugin
Used for:
- Executing kubectl commands inside Jenkins pipeline

### If not used
Jenkins cannot:
- Connect to EKS
- Create build pods
- Execute Kubernetes operations

---

# 3.** Added IAM Role with ECR and EKS Access**

Attached IAM role to EC2 instance.

Permissions:
- `AmazonEC2ContainerRegistryFullAccess`
- `AmazonEKSClusterPolicy`

### Why we used it
Allows Jenkins server to:
- Authenticate with AWS
- Push Docker images to ECR
- Connect to EKS cluster

### If not used
Errors:
- `AccessDeniedException`
- Cannot push image to ECR
- kubectl authentication failure

---

# 4.** Installed kubectl and AWS CLI**

Installed:
- **kubectl**
- **AWS CLI**

### Why we used it

## kubectl
Used to:
- Communicate with Kubernetes cluster

## AWS CLI
Used to:
- Authenticate with AWS
- Connect EC2 to EKS

### If not used
Commands like below will fail:

```bash
kubectl get pods

aws eks update-kubeconfig \
--region us-east-1 \
--name enterprise-eks-cluster
```

---

# 5. **Verified IAM Role Access**

Command used:

```bash
aws sts get-caller-identity
```

### Why we used it
To verify EC2 instance IAM role is working properly.

### If not used
We may continue setup without proper AWS authentication and later face permission failures.

---

# 6. **Connected kubectl to EKS Cluster**

Command used:

```bash
aws eks update-kubeconfig \
--region us-east-1 \
--name enterprise-eks-cluster
```

Verification:

```bash
kubectl get nodes
```

### Why we used it
This connects **kubectl** to EKS cluster.

After this:
- kubectl commands work
- Jenkins can deploy to EKS

### If not used
kubectl cannot communicate with EKS.

Errors:

```bash
The connection to the server localhost:8080 was refused
```

---

# Jenkins Kubernetes Cloud Setup

# 7. **Added Kubernetes Cloud in Jenkins**

Configured:
- Kubernetes cloud
- Pod templates
- Containers:
  - `jnlp`
  - `kaniko`
  - `helm`

### Why we used them

## jnlp container
Used for Jenkins agent communication.

### Without this
Jenkins agent pod cannot connect back to Jenkins master.

---

## kaniko container
Used to build Docker images inside Kubernetes **without Docker daemon**.

### Why important
EKS worker nodes generally should not expose Docker socket for security reasons.

### If not used
Docker image build inside Kubernetes becomes difficult or insecure.

---

## helm container
Used for:
- Kubernetes package deployment
- `helm upgrade/install` commands

### If not used
Helm deployments fail.

---

# 8. **Added Kubernetes Certificate Key**

Command used:

```bash
kubectl config view --raw -o jsonpath='{.clusters[0].cluster.certificate-authority-data}'
```

### Why we used it
Jenkins Kubernetes cloud requires cluster certificate authentication.

### If not added
Jenkins cannot securely connect to EKS.

Errors:

```bash
PKIX path building failed
certificate verify failed
```

---

# 9. **Added RBAC Permissions**

Created RBAC YAML:
- ServiceAccount
- ClusterRole
- ClusterRoleBinding

Permissions:
- pods
- nodes
- namespaces

### Why we used it
Jenkins Kubernetes plugin requires permissions to:
- Create pods
- Delete pods
- Monitor pods
- Access namespaces

### If not used
Errors:

```bash
Forbidden
User cannot create pods
User cannot list namespaces
```

Jenkins dynamic agents will fail.

---

# 10. **Created AWS Credentials for Kaniko**

Added:
- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`

inside Jenkins credentials.

### Why we used it
Kaniko container requires AWS authentication to push images into ECR.

### If not used
Errors:

```bash
DENIED: requested access to the resource is denied
no basic auth credentials
```

Image push fails.

---

# 11. **Added Additional ServiceAccount Access for Helm**

Created:

```bash
jenkins-rbac.yaml
```

Added:

```yaml
serviceAccountName: jenkins
```

inside pod template.

### Why we used it
Helm deployment container needs Kubernetes permissions.

### If not used
Helm commands fail:

```bash
forbidden
cannot create deployments
cannot create services
```

---

# Important Kubernetes Plugin Concept

## Jenkins Kubernetes Plugin does NOT create infrastructure automatically

It only creates:
- Temporary Jenkins build pods

ONLY IF:
- EKS cluster already exists
- Namespace exists
- RBAC exists
- Service accounts exist

### Important Note
Many beginners misunderstand this point.

---

# 12. **Jenkins Build Success**

Pipeline stages executed:
- Checkout code
- Build frontend image
- Build backend image
- Push images to ECR
- Deploy using Helm

### Output visible in Jenkins UI

This confirms:
- CI/CD working successfully
- ECR integration working
- EKS deployment working

---

# 13. **Installed ArgoCD and Verified Through UI**

Installed ArgoCD in EKS cluster.

### Why we used it
ArgoCD provides:
- GitOps deployment
- Automatic sync
- Kubernetes deployment monitoring
- Rollback capability

### Real Production Usage
Developer pushes code → Git updated → ArgoCD syncs automatically → EKS updated.

### If not used
Deployment management becomes manual and difficult at scale.

---

# Final Architecture Flow

```text
Developer
   ↓
GitHub
   ↓
Jenkins Pipeline
   ↓
Dynamic Kubernetes Agent Pod
   ↓
Kaniko Build
   ↓
Amazon ECR
   ↓
Helm Deployment
   ↓
AWS EKS Cluster
   ↓
ArgoCD GitOps Monitoring
```
