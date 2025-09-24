# Cloud Native App - Azure DevOps Project ✅ **FULLY OPERATIONAL**

A comprehensive cloud-native application deployment using Terraform, Azure DevOps, Python Flask, Azure Cloud, and GitOps with ArgoCD.

## 🎉 **DEPLOYMENT STATUS: SUCCESSFUL**

### ✅ **Current Working State:**
- **✅ Infrastructure Deployed**: AKS cluster, Container Registry, Networking
- **✅ CI/CD Pipeline**: Azure DevOps with self-hosted agent (no parallelism limits)
- **✅ GitOps Deployment**: ArgoCD automatically syncing from Azure DevOps
- **✅ Application Running**: Flask app deployed on AKS with LoadBalancer
- **✅ External Access**: Application accessible at `http://20.189.160.54`

## 🏗️ Architecture Overview

This project implements a complete DevOps pipeline with the following components:

- **Infrastructure as Code**: Terraform modules for Azure resources
- **CI/CD Pipeline**: Azure DevOps with self-hosted agent for unlimited builds
- **GitOps Deployment**: ArgoCD for automated Kubernetes deployments
- **Application**: Python Flask app with Docker containerization
- **Cloud Platform**: Microsoft Azure with Container Registry and AKS
- **Container Orchestration**: Kubernetes with LoadBalancer service

## 📁 Project Structure

```
azure-terraform-ansible-project/
├── terraform/                          # Infrastructure as Code ✅
│   ├── environments/
│   │   └── dev/                       # Development environment
│   │       ├── main.tf               # Main infrastructure configuration
│   │       ├── variables.tf          # Variable definitions
│   │       ├── terraform.tfvars      # Environment-specific values
│   │       ├── backend.tf            # State storage configuration
│   │       └── self-hosted-agent.tf  # Self-hosted agent VM
│   └── modules/                       # Reusable Terraform modules
│       └── networking/               # VNet, Subnets, NSGs
├── sample-app/                        # Flask application ✅
│   ├── app.py                       # Main application
│   ├── Dockerfile                   # Container configuration
│   └── requirements.txt              # Python dependencies
├── azure-pipelines-ci-direct.yml      # CI/CD Pipeline ✅
├── argocd/                          # GitOps Deployment ✅
│   ├── argocd-application.yaml      # Main application definition
│   ├── argocd-app-of-apps.yaml     # App of Apps pattern
│   ├── argocd-application-azure-devops.yaml # Azure DevOps integration
│   ├── azure-devops-repo-secret.yaml # Repository authentication
│   └── install-argocd.sh           # ArgoCD installation script
├── k8s-manifests/                    # Kubernetes manifests ✅
│   ├── namespace.yaml              # Namespace definition
│   ├── configmap.yaml              # Application configuration
│   ├── deployment.yaml              # Application deployment
│   ├── service.yaml                # Service definition
│   └── ingress.yaml                # Ingress configuration
├── cd-dev-manifests-simple/          # Simplified manifests for CD ✅
│   ├── namespace.yaml              # Namespace definition
│   ├── configmap.yaml              # Application configuration
│   ├── deployment.yaml              # Application deployment
│   └── service.yaml                # Service definition
├── .github/workflows/                # GitHub Actions (alternative) ✅
│   └── ci-cd.yml                   # GitHub Actions pipeline
├── azure-auth.sh                    # Azure authentication setup ✅
├── manual-cicd.sh                   # Manual CI/CD script ✅
├── setup-self-hosted-agent.sh       # Self-hosted agent setup ✅
└── README.md                        # This file
```

## 🔐 Authentication Setup

### Azure Credentials (Pre-configured)
- **Client ID**: `YOUR_CLIENT_ID`
- **Subscription ID**: `YOUR_SUBSCRIPTION_ID`
- **Resource Group**: `YOUR_RESOURCE_GROUP`
- **Tenant ID**: `YOUR_TENANT_ID`

### Authentication Methods

#### Method 1: Environment Variables (Recommended)
```bash
# Set up authentication
source azure-auth.sh

# Verify authentication
echo $ARM_CLIENT_ID
echo $ARM_SUBSCRIPTION_ID
```

#### Method 2: Azure CLI Login
```bash
# Interactive login
az login

# Service principal login
az login --service-principal \
    --username "YOUR_CLIENT_ID" \
    --password "YOUR_CLIENT_SECRET" \
    --tenant "YOUR_TENANT_ID"
```

## 🚀 **CURRENT DEPLOYMENT STATUS**

### ✅ **Successfully Deployed Components:**

1. **✅ Azure Infrastructure**
   - AKS Cluster: `cloud-native-app-dev-aks`
   - Container Registry: `cloudnativeappdevacr.azurecr.io`
   - Virtual Network with subnets and security groups

2. **✅ Self-Hosted Agent**
   - Agent Name: `ubuntu`
   - Agent Pool: `ubuntu`
   - Status: Running and connected to Azure DevOps

3. **✅ CI/CD Pipeline**
   - Azure DevOps pipeline using self-hosted agent
   - No parallelism limitations
   - Automatic Docker build and push to ACR

4. **✅ GitOps Deployment**
   - ArgoCD installed and configured
   - Connected to Azure DevOps repository
   - Automatic sync enabled

5. **✅ Application Deployment**
   - Flask application running on AKS
   - LoadBalancer service with external IP
   - 3 replicas running successfully

### 🌐 **Application Access:**
- **External URL**: `http://20.189.160.54`
- **Status**: ✅ **FULLY OPERATIONAL**

### Manual Setup

#### 1. Test Azure Connection

```bash
# Test connection with simple deployment
cd terraform-test
source ../azure-auth.sh
terraform init
terraform plan
terraform apply
```

#### 2. Deploy Infrastructure

```bash
# Navigate to Terraform directory
cd terraform/environments/dev

# Initialize Terraform
../../terraform init

# Plan deployment
../../terraform plan

# Apply infrastructure
../../terraform apply
```

#### 3. Deploy Application with Ansible

```bash
# Navigate to Ansible directory
cd ../../ansible

# Update inventory with VM IPs from Terraform output
# Edit inventory/hosts.yml with actual IP addresses

# Deploy application
ansible-playbook -i inventory/hosts.yml playbooks/deploy-app.yml

# Deploy monitoring
ansible-playbook -i inventory/hosts.yml playbooks/deploy-monitoring.yml
```

## 🚀 **CI/CD Pipeline - FULLY OPERATIONAL**

### ✅ **Current Pipeline Status:**
- **Pipeline Type**: Azure DevOps with Self-Hosted Agent
- **Agent Pool**: `ubuntu` (self-hosted)
- **Build Status**: ✅ **SUCCESSFUL**
- **Deployment Status**: ✅ **SUCCESSFUL**
- **No Parallelism Issues**: ✅ **RESOLVED**

### 🔄 **Complete CI/CD Workflow:**

1. **Code Push** → Azure DevOps Repository
2. **Pipeline Trigger** → Self-hosted agent picks up job
3. **Docker Build** → Builds image on your machine
4. **Push to ACR** → Uploads to Azure Container Registry
5. **Update Manifests** → Updates CD repository with new image tag
6. **ArgoCD Sync** → Automatically deploys to AKS
7. **Application Running** → Available at `http://20.189.160.54`

### 🎯 **GitOps with ArgoCD - OPERATIONAL**

### ✅ **ArgoCD Status:**
- **Installation**: ✅ **COMPLETE**
- **Repository Connection**: ✅ **CONNECTED** to Azure DevOps
- **Authentication**: ✅ **CONFIGURED** with Personal Access Token
- **Application Sync**: ✅ **AUTOMATIC**
- **Self-Healing**: ✅ **ENABLED**

### ArgoCD Setup

#### 1. Install ArgoCD
```bash
# Run the ArgoCD installation script
cd argocd
chmod +x install-argocd.sh
./install-argocd.sh
```

#### 2. Configure Git Repository
```bash
# Update the repository URL in argocd-application.yaml
# Replace 'https://github.com/your-org/azure-terraform-ansible-project' 
# with your actual repository URL
```

#### 3. Deploy Application
```bash
# Apply ArgoCD application
kubectl apply -f argocd/argocd-application.yaml

# Check application status
kubectl get applications -n argocd
```

#### 4. Access ArgoCD UI
```bash
# Port forward to access ArgoCD locally
kubectl port-forward svc/argocd-server -n argocd 8080:443

# Access ArgoCD at https://localhost:8080
# Username: admin
# Password: (retrieved from installation script)
```

### GitOps Workflow

#### 1. Code Changes
```bash
# Make changes to your application
git add .
git commit -m "Update application configuration"
git push origin main
```

#### 2. Automatic Deployment
- ArgoCD detects changes in Git repository
- Automatically syncs changes to Kubernetes cluster
- Monitors deployment health and status

#### 3. Monitoring
- View deployment status in ArgoCD UI
- Check application health and metrics
- Monitor Prometheus and Grafana dashboards

### Kubernetes Manifests

The `k8s-manifests/` directory contains:
- **namespace.yaml**: Application namespace
- **configmap.yaml**: Application configuration
- **deployment.yaml**: Application deployment with 3 replicas
- **service.yaml**: Service for load balancing
- **ingress.yaml**: External access configuration
- **monitoring.yaml**: Prometheus monitoring setup

### ArgoCD Application Configuration

#### Main Application (`argocd-application.yaml`)
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: cloud-native-app
  namespace: argocd
spec:
  source:
    repoURL: https://github.com/your-org/azure-terraform-ansible-project
    targetRevision: HEAD
    path: k8s-manifests
  destination:
    server: https://kubernetes.default.svc
    namespace: cloud-native-app
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

#### App of Apps Pattern (`argocd-app-of-apps.yaml`)
- Manages multiple applications
- Centralized configuration
- Environment-specific deployments

## 🌐 Infrastructure Components

### Terraform Modules

#### Networking Module
- **Virtual Network**: `10.0.0.0/16`
- **Application Subnet**: `10.0.1.0/24`
- **Monitoring Subnet**: `10.0.2.0/24`
- **Network Security Groups**: Configured for required ports

#### Compute Module
- **Application VMs**: 2x Standard_B2s instances
- **Monitoring VMs**: 1x Standard_B2s instance
- **SSH Access**: Key-based authentication
- **Docker**: Pre-installed and configured

#### Container Registry Module
- **Azure Container Registry**: Private registry
- **Admin Access**: Enabled for CI/CD
- **Image Storage**: Docker images for application

#### Monitoring Module
- **Prometheus**: Metrics collection and storage
- **Grafana**: Visualization and dashboards
- **Node Exporter**: System metrics collection

### Application Architecture

#### Python Flask App
- **Port**: 5000
- **Health Check**: `/health` endpoint
- **Metrics**: `/metrics` endpoint for Prometheus
- **Load Balancing**: Multiple VM instances

#### Docker Configuration
- **Base Image**: Python 3.11-slim
- **Dependencies**: Flask, Prometheus client
- **Environment Variables**: VM_INDEX, PORT
- **Health Checks**: Built-in health monitoring

## 📊 Monitoring & Observability

### Prometheus Metrics
- **Application Metrics**: Request count, duration, errors
- **System Metrics**: CPU, memory, disk usage
- **Custom Metrics**: Business logic metrics
- **Scrape Configuration**: Auto-discovery of targets

### Grafana Dashboards
- **System Monitoring**: CPU, memory, disk, network
- **Application Performance**: Response times, error rates
- **Infrastructure Health**: VM status, container health
- **Alerting**: Threshold-based notifications

### Access URLs
After successful deployment:
- **Application VM 1**: `http://<app-vm-1-ip>:5000`
- **Application VM 2**: `http://<app-vm-2-ip>:5000`
- **Grafana**: `http://<monitoring-vm-ip>:3000` (admin/admin123)
- **Prometheus**: `http://<monitoring-vm-ip>:9090`

## 🔧 Configuration Files

### Terraform Configuration
- **`terraform.tfvars`**: Environment-specific values
- **`backend.tf`**: State storage configuration
- **`variables.tf`**: Variable definitions
- **`main.tf`**: Main infrastructure configuration

### Ansible Configuration
- **`inventory/hosts.yml`**: Target hosts configuration
- **`playbooks/`**: Deployment playbooks
- **`roles/`**: Reusable Ansible roles

### Application Configuration
- **`app.py`**: Flask application
- **`Dockerfile`**: Container configuration
- **`requirements.txt`**: Python dependencies

## 🛠️ Development Workflow

### Local Development

```bash
# Navigate to Python app
cd python-app

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Linux/Mac
# or
venv\Scripts\activate     # Windows

# Install dependencies
pip install -r requirements.txt

# Run application
python app.py
```

### Docker Development

```bash
# Build image
docker build -t cloud-native-app .

# Run container
docker run -p 5000:5000 -e VM_INDEX=1 cloud-native-app
```

### Testing

```bash
# Test Azure connection
cd terraform-test
./test-azure-connection.sh

# Test application locally
curl http://localhost:5000/health
curl http://localhost:5000/metrics
```

## 🚨 Troubleshooting

### Common Issues

1. **Terraform Authentication**
   ```bash
   # Check authentication
   source azure-auth.sh
   az account show
   ```

2. **Resource Provider Registration**
   ```bash
   # If you get permission errors, the provider registration is disabled
   # This is normal for sandbox environments
   ```

3. **Ansible Connection Issues**
   ```bash
   # Test connectivity
   ansible all -i inventory/hosts.yml -m ping
   ```

4. **Application Health Checks**
   ```bash
   # Check application health
   curl http://<vm-ip>:5000/health
   curl http://<vm-ip>:5000/metrics
   ```

### Verification Commands

```bash
# Check Azure CLI
az --version
az account show

# Check Terraform
terraform --version
terraform validate

# Check Ansible
ansible --version
ansible-playbook --version
```

## 📚 Additional Resources

- [Terraform Azure Provider](https://registry.terraform.io/providers/hashicorp/azurerm/latest)
- [Ansible Azure Modules](https://docs.ansible.com/ansible/latest/collections/azure/azcollection/)
- [Azure DevOps Pipelines](https://docs.microsoft.com/en-us/azure/devops/pipelines/)
- [Prometheus Documentation](https://prometheus.io/docs/)
- [Grafana Documentation](https://grafana.com/docs/)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🆘 Support

For support and questions:
- Create an issue in the repository
- Check the troubleshooting section
- Review Azure and tool-specific documentation

---

**Note**: This is a development environment setup. For production deployments, ensure proper security configurations, backup strategies, and monitoring alerts are in place.

## 🎯 **DEPLOYMENT COMPLETE - ALL SYSTEMS OPERATIONAL**

### ✅ **Successfully Completed:**

1. **✅ Infrastructure Deployed**: AKS cluster, Container Registry, Networking
2. **✅ Self-Hosted Agent**: Running and connected to Azure DevOps
3. **✅ CI/CD Pipeline**: Azure DevOps with unlimited builds
4. **✅ GitOps Deployment**: ArgoCD automatically syncing
5. **✅ Application Running**: Flask app on AKS with LoadBalancer
6. **✅ External Access**: Available at `http://20.189.160.54`

### 🚀 **Ready for Production Use:**

- **Code Changes**: Push to repository → Automatic build and deployment
- **Monitoring**: ArgoCD UI for deployment status
- **Scaling**: Kubernetes handles automatic scaling
- **Updates**: Zero-downtime deployments via ArgoCD

## 🔄 Complete GitOps Workflow

### 1. Infrastructure Deployment
```bash
# Deploy Azure infrastructure
cd terraform/environments/dev
../../terraform apply
```

### 2. ArgoCD Installation
```bash
# Install ArgoCD on Kubernetes cluster
cd argocd
./install-argocd.sh
```

### 3. Application Deployment
```bash
# Deploy application via ArgoCD
kubectl apply -f argocd/argocd-application.yaml
```

### 4. Continuous Deployment
- Push changes to Git repository
- ArgoCD automatically detects changes
- Deploys updates to Kubernetes cluster
- Monitors deployment health# cloud-native-application
