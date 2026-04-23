# 🚀 AWS EKS Nginx CI/CD Pipeline

This project demonstrates a full DevOps lifecycle: Building a custom Nginx image, pushing it to Docker Hub, and deploying it to an AWS EKS Cluster using GitHub Actions.

## 📂 Project Structure
- `.github/workflows/deploy.yml`: The CI/CD Automation.
- `k8s-deploy.yaml`: Combined Kubernetes Deployment and LoadBalancer Service.
- `index.html`: Custom website content.
- `Dockerfile`: Instructions for the Docker image.

## 🛠️ Setup & Deployment
1. **Infrastructure**: Provision the cluster once manually:
   ```powershell
   eksctl create cluster --name my-eks-cluster --region us-east-1 --nodes 2 --node-type t3.medium
   ```
2. **GitHub Secrets**: Add these to **Settings > Secrets and variables > Actions > Secrets** (Repository Secrets):
   - `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`
   - `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`
3. **Trigger**: Push code to the `main` branch to trigger the pipeline.

## 🛠️ Troubleshooting & Lessons Learned

### 1. "Username and password required" in Actions
- **Issue**: GitHub Action couldn't find Docker Hub credentials.
- **Fix**: Ensure secrets are added as **Repository Secrets**, not **Environment Secrets**. Environment secrets are isolated and require specific configuration in the YAML.

### 2. "Unable to connect to the server (localhost:8080)"
- **Issue**: Local `kubectl` lost connection to AWS or timed out.
- **Fix**: Re-sync your local connection using the AWS CLI:
   ```powershell
   aws eks update-kubeconfig --name my-eks-cluster --region us-east-1
   ```

### 3. "Page isn't working / No Data"
- **Issue**: The Service "Selector" did not match the Deployment "Labels."
- **Fix**: Ensured the `app: name` in the Service matches the `app: name` in the Deployment template. Use `kubectl get endpoints` to verify if they are linked.

### 4. PowerShell JSON Formatting
- **Issue**: `kubectl patch` failed due to quotes in PowerShell.
- **Fix**: Used the simpler `kubectl set selector` command or escaped quotes with backticks.

## 🧹 Cleanup
Always delete resources after practice to avoid AWS costs:
```powershell
eksctl delete cluster --name my-eks-cluster
```
