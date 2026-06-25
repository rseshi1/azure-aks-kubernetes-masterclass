# Deployment

> _Auto-generated DeepWiki. Derived from static analysis of the repository at the referenced commit. Verify against source before relying on operational details._

**Repository:** [`rseshi1/azure-aks-kubernetes-masterclass`](https://github.com/rseshi1/azure-aks-kubernetes-masterclass)  
**Default branch:** `master`  
**Generated:** 2026-06-25 01:19 UTC

## Deployment model

Infrastructure is provisioned with **Terraform** and workloads run on **Kubernetes**. Deployment = `terraform apply` for infra, then applying Kubernetes manifests.

```mermaid
graph TD
    Dev["Developer"] --> Repo["Git repository"]
    Repo --> Img["Container image"]
    Img --> K8s["Kubernetes cluster"]
```

## Build process

- `docker build` using `19-Azure-DevOps-with-AKS/19-01-Azure-DevOps-BuildandPush-to-ACR/Git-Repository-files/Dockerfile`.
- `terraform init && terraform plan && terraform apply`.

## Deployment artifacts

| Type | Files |
| --- | --- |
| Dockerfiles | `19-Azure-DevOps-with-AKS/19-01-Azure-DevOps-BuildandPush-to-ACR/Git-Repository-files/Dockerfile`, `18-Azure-Container-Registry-ACR/18-01-ACR-attach-to-AKS/docker-manifests/Dockerfile`, `18-Azure-Container-Registry-ACR/18-02-ACR-not-attached-to-AKS-Schedule-to-NodePools/docker-manifests/Dockerfile`, `18-Azure-Container-Registry-ACR/18-03-ACR-not-attached-to-AKS-Schedule-to-VirtualNodes/docker-manifests/Dockerfile`, `azure-aks-usermgmt-webapp-demo/Dockerfile` |
| Terraform | 46 files |
| Kubernetes manifests | `17-Azure-VirtualNodes-for-AKS/17-02-Azure-VirtualNodes-MixedMode-Deployments/kube-manifests/07-UserMgmtWebApp-Service.yml`, `17-Azure-VirtualNodes-for-AKS/17-02-Azure-VirtualNodes-MixedMode-Deployments/kube-manifests/05-mysql-clusterip-service.yml`, `17-Azure-VirtualNodes-for-AKS/17-02-Azure-VirtualNodes-MixedMode-Deployments/kube-manifests/04-mysql-deployment.yml`, `17-Azure-VirtualNodes-for-AKS/17-02-Azure-VirtualNodes-MixedMode-Deployments/kube-manifests/06-UserMgmtWebApp-Deployment.yml`, `17-Azure-VirtualNodes-for-AKS/17-02-Azure-VirtualNodes-MixedMode-Deployments/kube-manifests/02-UserManagement-ConfigMap.yml`, `17-Azure-VirtualNodes-for-AKS/17-02-Azure-VirtualNodes-MixedMode-Deployments/kube-manifests/03-Kubernetes-Secrets.yml`, `17-Azure-VirtualNodes-for-AKS/17-02-Azure-VirtualNodes-MixedMode-Deployments/kube-manifests/01-persistent-volume-claim.yml`, `17-Azure-VirtualNodes-for-AKS/17-01-Azure-VirtualNodes-Basics/kube-manifests/02-NginxApp1-LoadBalancer-Service.yml` |

## Promotion / environments

Environment promotion is inferred from CI/CD configuration. Review
[`.github/workflows`](https://github.com/rseshi1/azure-aks-kubernetes-masterclass/tree/master/.github/workflows)
(none present) for the authoritative process.
