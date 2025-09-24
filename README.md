# Cloud Native CI/CD Pipeline

A complete cloud-native CI/CD pipeline using Azure DevOps, ArgoCD, and AKS.

## 🚀 Features

- **Infrastructure as Code**: Terraform for Azure resources
- **CI/CD Pipeline**: Azure DevOps with self-hosted agent
- **GitOps**: ArgoCD for automated deployment
- **Container Orchestration**: AKS for Kubernetes
- **Application**: Flask web application

## 📁 Project Structure

```
├── terraform/                 # Infrastructure as Code
│   └── environments/dev/     # Development environment
├── k8s-manifests/            # Kubernetes manifests
├── argocd/                   # ArgoCD configuration
├── sample-app/               # Flask application
└── docs/                     # Documentation
```

## 🔧 Setup Instructions

1. **Configure Azure Authentication**:
   ```bash
   export ARM_CLIENT_ID="YOUR_CLIENT_ID"
   export ARM_CLIENT_SECRET="YOUR_CLIENT_SECRET"
   export ARM_SUBSCRIPTION_ID="YOUR_SUBSCRIPTION_ID"
   export ARM_TENANT_ID="YOUR_TENANT_ID"
   ```

2. **Deploy Infrastructure**:
   ```bash
   cd terraform/environments/dev
   terraform init
   terraform plan
   terraform apply
   ```

3. **Install ArgoCD**:
   ```bash
   kubectl apply -f argocd/install-argocd.sh
   ```

4. **Configure CI/CD Pipeline**:
   - Set up Azure DevOps project
   - Configure self-hosted agent
   - Upload pipeline configuration

## 📋 Prerequisites

- Azure CLI
- Terraform
- kubectl
- Docker
- Git

## 🔐 Security

All sensitive information has been replaced with placeholder values.
Update the following files with your own credentials:
- `azure-auth.sh`
- `manual-cicd.sh`
- `argocd/azure-devops-repo-secret.yaml`

## 📞 Support

For questions or issues, please refer to the documentation in the `docs/` directory.
