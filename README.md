# AWS EKS Nginx CI/CD Pipeline

This project automates the deployment of an Nginx web server to an AWS EKS cluster using GitHub Actions and Docker Hub.

## 🚀 Architecture
- **Infrastructure**: AWS EKS (Elastic Kubernetes Service)
- **CI/CD**: GitHub Actions
- **Registry**: Docker Hub
- **Web Server**: Nginx

## 🛠️ Prerequisites
1. **AWS CLI** configured with `AdministratorAccess`.
2. **eksctl** and **kubectl** installed on your local machine.
3. **Docker Hub** account and Personal Access Token (PAT).

## 📂 Project Structure
- `.github/workflows/deploy.yml`: CI/CD pipeline definition.
- `k8s/`: Kubernetes Deployment and Service manifests.
- `Dockerfile`: Container image configuration.
- `index.html`: Custom website content.

## ⚙️ Setup Steps

### 1. Provision Cluster
Run the following command to create the EKS cluster (takes ~15-20 mins):
```powershell
eksctl create cluster --name my-eks-cluster --region us-east-1 --nodes 2 --node-type t3.medium
```

### 2. Configure GitHub Secrets
Add the following secrets to your GitHub repository (**Settings > Secrets > Actions**):
- `DOCKERHUB_USERNAME`
- `DOCKERHUB_TOKEN`
- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`

### 3. Deploy
Push any change to the `main` branch to trigger the pipeline:
```powershell
git add .
git commit -m "Trigger deployment"
git push origin main
```

### 4. Access Application
Retrieve the LoadBalancer URL:
```powershell
kubectl get svc nginx-service
```

## 🧹 Cleanup
To avoid AWS charges, delete the cluster when finished:
```powershell
eksctl delete cluster --name my-eks-cluster
```
