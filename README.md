# 🚀 Kubernetes + Playwright Automation Portfolio

> A hands-on portfolio demonstrating Kubernetes concepts through real-world Playwright test automation projects. This repository showcases the progression from Kubernetes fundamentals to production-ready CI/CD integration.

---

## 👨‍💻 About

This portfolio contains a series of Kubernetes projects built around **Playwright end-to-end test automation**. Each project introduces new Kubernetes concepts while solving practical automation challenges.

### Objectives

- Learn Kubernetes through hands-on projects
- Execute Playwright tests inside Kubernetes
- Build scalable and reliable test execution pipelines
- Persist test artifacts
- Secure workloads using Kubernetes RBAC
- Integrate Kubernetes with CI/CD pipelines

---

# 🛠️ Tech Stack

- Kubernetes
- Docker
- Playwright
- YAML
- Nginx
- GitHub Actions
- ConfigMaps
- Secrets
- RBAC
- Persistent Volumes
- Kubernetes Jobs
- Services

---

# 📚 Projects

| Project | Description | Kubernetes Concepts | Repository |
|----------|-------------|---------------------|------------|
| ✅ Basic Test Pod Deployment | Deploy Playwright tests using core Kubernetes resources | Pods, Deployments, Services, ConfigMaps | https://github.com/SangamnathIngalalli/k8s-Basic-Test-Pod-Deployment |
| ✅ Multi-Environment Test Execution | Execute Playwright tests across multiple environments | Namespaces, ConfigMaps, Environment Variables | https://github.com/SangamnathIngalalli/k8s-Multi-Environment-Test-Execution |
| ✅ Parallel Test Execution | Run Playwright tests in parallel using Kubernetes Jobs | Jobs, Parallelism, Sidecars, Resource Limits | https://github.com/SangamnathIngalalli/k8s-playwright-parallel-test-execution |
| ✅ Persistent Test Results | Persist Playwright reports, screenshots, and videos | Persistent Volumes, PVC, StorageClass | https://github.com/SangamnathIngalalli/k8s-playwright-persistent-results |
| ✅ CI/CD Integration with RBAC | Securely execute Kubernetes Jobs from GitHub Actions | RBAC, Service Accounts, Secrets, GitHub Actions | https://github.com/SangamnathIngalalli/k8s-CICD-Integration-with-RBAC |

---

# 📦 Project Details

---

## 1️⃣ Basic Test Pod Deployment

### Repository

https://github.com/SangamnathIngalalli/k8s-Basic-Test-Pod-Deployment

### Overview

Deploy Playwright tests as Kubernetes Pods using the fundamental Kubernetes resources.

### Built

- Dockerfile
- Pod
- Deployment
- ConfigMap
- ClusterIP Service

### Concepts Covered

- Docker Image Creation
- Kubernetes Pods
- Deployments
- Services
- ConfigMaps
- Pod Lifecycle
- Resource Allocation
- Why Deployments are not suitable for one-time test execution

---

## 2️⃣ Multi-Environment Test Execution

### Repository

https://github.com/SangamnathIngalalli/k8s-Multi-Environment-Test-Execution

### Overview

Execute the same Playwright test suite against multiple environments without changing the application code.

### Built

- Kubernetes Jobs
- Environment-specific ConfigMaps
- Namespace Configuration
- Environment Variables

### Concepts Covered

- Kubernetes Jobs
- ConfigMaps
- Namespaces
- Kubernetes DNS
- Service Discovery
- Environment-specific Configuration

---

## 3️⃣ Parallel Test Execution

### Repository

https://github.com/SangamnathIngalalli/k8s-playwright-parallel-test-execution

### Overview

Reduce execution time by running Playwright test shards in parallel using Kubernetes Job parallelism.

### Built

- Parallel Kubernetes Job
- Playwright Test Sharding
- Sidecar Container
- Shared Volume
- Resource Requests & Limits

### Concepts Covered

- Job Parallelism
- Job Completions
- backoffLimit
- activeDeadlineSeconds
- Resource Management
- Multi-Container Pods
- Sidecar Containers
- Shared Volumes

---

## 4️⃣ Persistent Test Results

### Repository

https://github.com/SangamnathIngalalli/k8s-playwright-persistent-results

### Overview

Store Playwright reports, screenshots, videos, and traces permanently beyond Pod termination.

### Built

- PersistentVolume
- PersistentVolumeClaim
- StorageClass
- Kubernetes Job
- Mounted Volumes

### Concepts Covered

- Persistent Volumes
- PVC
- StorageClass
- Dynamic Provisioning
- Artifact Storage
- Volume Mounting

---

## 5️⃣ CI/CD Integration with RBAC

### Repository

https://github.com/SangamnathIngalalli/k8s-CICD-Integration-with-RBAC

### Overview

Securely trigger Kubernetes Jobs from GitHub Actions using least-privilege access.

### Built

- Service Account
- Role
- RoleBinding
- Kubernetes Secrets
- Docker Registry Secret
- GitHub Actions Workflow

### Concepts Covered

- RBAC
- Service Accounts
- Kubernetes Secrets
- Image Pull Secrets
- GitHub Actions
- Secure Kubernetes Automation

---

# 🎯 Kubernetes Skills Demonstrated

- Docker Containerization
- Kubernetes Pods
- Deployments
- Jobs
- Services
- ConfigMaps
- Namespaces
- Kubernetes DNS
- Service Discovery
- Resource Requests & Limits
- Job Parallelism
- Retry Strategies
- Timeout Management
- Playwright Test Sharding
- Multi-Container Pods
- Sidecar Containers
- Shared Volumes
- Persistent Volumes
- Persistent Volume Claims
- StorageClass
- Kubernetes Secrets
- Service Accounts
- RBAC
- GitHub Actions
- CI/CD Integration
- Secure Image Pulls
- Multi-Environment Configuration
- Production-Ready Kubernetes Workloads

---

# 📈 Learning Journey

```text
Docker
   │
   ▼
Pods
   │
   ▼
Deployments
   │
   ▼
Services
   │
   ▼
ConfigMaps
   │
   ▼
Jobs
   │
   ▼
Namespaces
   │
   ▼
Multi-Environment Testing
   │
   ▼
Parallel Test Execution
   │
   ▼
Persistent Storage
   │
   ▼
RBAC & Security
   │
   ▼
GitHub Actions CI/CD
   │
   ▼
Production-Ready Kubernetes Test Automation
```

---

# 🏆 Key Achievements

- ✅ Built 5 end-to-end Kubernetes automation projects
- ✅ Implemented Kubernetes-native Playwright test execution
- ✅ Designed scalable parallel test execution workflows
- ✅ Persisted Playwright artifacts using Kubernetes storage
- ✅ Implemented secure RBAC-based CI/CD integration
- ✅ Applied Kubernetes best practices for automation workloads
- ✅ Gained practical experience with production-oriented Kubernetes concepts

---

# 📬 Contact

**GitHub:** https://github.com/SangamnathIngalalli

If you found these projects useful, feel free to ⭐ the repositories and connect with me!
