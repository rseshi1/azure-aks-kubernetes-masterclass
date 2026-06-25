# Code Structure

> _Auto-generated DeepWiki. Derived from static analysis of the repository at the referenced commit. Verify against source before relying on operational details._

**Repository:** [`rseshi1/azure-aks-kubernetes-masterclass`](https://github.com/rseshi1/azure-aks-kubernetes-masterclass)  
**Default branch:** `master`  
**Generated:** 2026-06-25 01:19 UTC

## Directory layout

```text
azure-aks-kubernetes-masterclass/
  .gitignore
  00-Pre-requisites/
    README.md
  01-Create-AKS-Cluster/
    README.md
    kube-manifests/
      01-Deployment.yml
      02-LoadBalancer.yml
  02-Docker-Fundamentals/
    README.md
  03-Kubernetes-Fundamentals-with-kubectl/
    03-01-PODs-with-kubectl/
      README.md
    03-02-ReplicaSets-with-kubectl/
      README.md
      replicaset-demo.yml
    03-03-Deployments-with-kubectl/
      03-03-01-CreateDeployment-Scaling-and-Expose-as-Service/
        README.md
      03-03-02-Update-Deployment/
        README.md
      03-03-03-Rollback-Deployment/
        README.md
      03-03-04-Pause-and-Resume-Deployment/
        README.md
      README.md
    03-04-Services-with-kubectl/
      README.md
    README.md
  04-Kubernetes-Fundamentals-with-YAML/
    04-01-YAML-Basics/
      README.md
      sample-file.yml
    04-02-PODs-with-YAML/
      README.md
      kube-manifests/
        01-kube-base-definition.yml
        02-pod-definition.yml
        03-pod-LoadBalancer-service.yml
    04-03-ReplicaSets-with-YAML/
      README.md
      kube-manifests/
        01-kube-base-definition.yml
        02-replicaset-definition.yml
        03-replicaset-LoadBalancer-servie.yml
    04-04-Deployments-with-YAML/
      README.md
      kube-manifests/
        01-kube-base-definition.yml
        02-deployment-definition.yml
        03-deployment-LoadBalancer-servie.yml
    04-05-Services-with-YAML/
      README.md
      kube-manifests/
        00-kube-base-definition.yml
        01-backend-deployment.yml
        02-backend-clusterip-service.yml
        03-frontend-deployment.yml
        04-frontend-LoadBalancer-service.yml
  05-Azure-Disks-for-AKS-Storage/
    05-01-SC-PVC-ConfigMap-MySQL/
      README.md
      kube-manifests/
        01-storage-class.yml
        02-persistent-volume-claim.yml
        03-UserManagement-ConfigMap.yml
        04-mysql-deployment.yml
        05-mysql-clusterip-service.yml
    05-02-PVC-ConfigMap-MySQL/
      README.md
      kube-manifests/
        01-persistent-volume-claim.yml
        02-UserManagement-ConfigMap.yml
        03-mysql-deployment.yml
        04-mysql-clusterip-service.yml
    05-03-UserMgmt-WebApp-with-MySQLDB/
      README.md
      kube-manifests/
        01-storage-class.yml
        02-persistent-volume-claim.yml
        03-UserManagement-ConfigMap.yml
        04-mysql-deployment.yml
        05-mysql-clusterip-service.yml
        06-UserMgmtWebApp-Deployment.yml
        07-UserMgmtWebApp-Service.yml
    README.md
  06-Azure-MySQL-for-AKS-Storage/
    README.md
    kube-manifests/
      01-MySQL-externalName-Service.yml
      02-UserMgmtWebApp-Deployment.yml
      03-UserMgmtWebApp-Service.yml
  07-Kubernetes-Secrets/
    README.md
    kube-manifests/
      01-storage-class.yml
      02-persistent-volume-claim.yml
      03-UserManagement-ConfigMap.yml
      04-mysql-deployment.yml
      05-mysql-clusterip-service.yml
      06-UserMgmtWebApp-Deployment.yml
      07-UserMgmtWebApp-Service.yml
      08-Kubernetes-Secrets.yml
  08-Azure-Files-for-AKS-Storage/
    README.md
    kube-manifests-v1/
      01-Storage-Class.yml
      02-Persistent-Volume-Claim.yml
      03-Nginx-Deployment.yml
      04-Nginx-Service.yml
    kube-manifests-v2/
      01-Persistent-Volume-Claim.yml
      02-Nginx-Deployment.yml
      03-Nginx-Service.yml
    nginx-files/
      file1.html
      file2.html
  09-Ingress-Basic/
    FOR-Review-purpose-azure-nginx-ingress-controller-deploy.yml
    FOR-Review-purpose-values.yml
  … (548 more entries)
```

## File type distribution

| Extension | Files | Lines |
| --- | --- | --- |
| .yml | 266 | 8322 |
| .md | 72 | 9336 |
| .tf | 46 | 1468 |
| .java | 21 | 1187 |
| .html | 6 | 51 |
| .dockerfile | 5 | 12 |
| .yaml | 4 | 53 |
| .jsp | 4 | 0 |
| (none) | 3 | 0 |
| .txt | 3 | 543 |
| .jspf | 3 | 0 |
| .json | 3 | 21 |
| .sh | 2 | 33 |
| .pptx | 2 | 0 |
| .properties | 2 | 45 |
| .pdf | 1 | 0 |
| .cmd | 1 | 0 |
| .xml | 1 | 131 |
| .jar | 1 | 0 |
| .sql | 1 | 4 |

## Entry points

_No conventional entry point (main/app/index/server) detected. This may be a library, a notebook collection, or a documentation repo._

## Largest files

| File | Size |
| --- | --- |
| `ppt-presentation/Azure-AKS-Kubernetes-Masterclass-V17.pptx` | 42 MB |
| `ppt-presentation/Azure-AKS-Kubernetes-Masterclass-V16.pdf` | 40 MB |
| `ppt-presentation/Azure-AKS-Kubernetes-Masterclass-V16.pptx` | 40 MB |
| `azure-aks-usermgmt-webapp-demo/.mvn/wrapper/maven-wrapper.jar` | 47 KB |
| `25-Azure-DevOps-Terraform-Azure-AKS/README.md` | 21 KB |
| `23-AKS-Production-Grade-Cluster-Design-using-az-aks-cli/23-01-Create-AKSCluster-with-az-aks-cli/az-aks-create-man-page.txt` | 19 KB |
| `09-Ingress-Basic/FOR-Review-purpose-azure-nginx-ingress-controller-deploy.yml` | 18 KB |
| `BACKUP-BEFORE-JULY2022-UPDATES/09-Ingress-Basic/FOR-Review-purpose-azure-nginx-ingress-controller-deploy.yml` | 18 KB |
| `09-Ingress-Basic/FOR-Review-purpose-values.yml` | 17 KB |
| `BACKUP-BEFORE-JULY2022-UPDATES/09-Ingress-Basic/FOR-Review-purpose-values.yml` | 17 KB |
| `24-Azure-AKS-Terraform/24-02-Terraform-Language-Basics/README.md` | 11 KB |
| `README.md` | 11 KB |
| `24-Azure-AKS-Terraform/24-03-Create-AKS-Cluster/README.md` | 11 KB |
| `23-AKS-Production-Grade-Cluster-Design-using-az-aks-cli/23-01-Create-AKSCluster-with-az-aks-cli/README.md` | 11 KB |
| `azure-aks-usermgmt-webapp-demo/mvnw` | 9 KB |

## Core modules

- `08-Azure-Files-for-AKS-Storage/nginx-files/file1.html`
- `08-Azure-Files-for-AKS-Storage/nginx-files/file2.html`
- `18-Azure-Container-Registry-ACR/18-01-ACR-attach-to-AKS/docker-manifests/Dockerfile`
- `18-Azure-Container-Registry-ACR/18-01-ACR-attach-to-AKS/docker-manifests/index.html`
- `18-Azure-Container-Registry-ACR/18-02-ACR-not-attached-to-AKS-Schedule-to-NodePools/docker-manifests/Dockerfile`
- `18-Azure-Container-Registry-ACR/18-02-ACR-not-attached-to-AKS-Schedule-to-NodePools/docker-manifests/index.html`
- `18-Azure-Container-Registry-ACR/18-02-ACR-not-attached-to-AKS-Schedule-to-NodePools/shell-script/generate-service-principal.sh`
- `18-Azure-Container-Registry-ACR/18-03-ACR-not-attached-to-AKS-Schedule-to-VirtualNodes/docker-manifests/Dockerfile`
- `18-Azure-Container-Registry-ACR/18-03-ACR-not-attached-to-AKS-Schedule-to-VirtualNodes/docker-manifests/index.html`
- `19-Azure-DevOps-with-AKS/19-01-Azure-DevOps-BuildandPush-to-ACR/Git-Repository-files/Dockerfile`
- `19-Azure-DevOps-with-AKS/19-01-Azure-DevOps-BuildandPush-to-ACR/Git-Repository-files/index.html`
- `24-Azure-AKS-Terraform/24-01-Terraform-Commands-Basics/v1-terraform-azurerm-provider/main.tf`
- `24-Azure-AKS-Terraform/24-01-Terraform-Commands-Basics/v2-terraform-azurerm-resource-group/main.tf`
- `24-Azure-AKS-Terraform/24-02-Terraform-Language-Basics/terraform-manifests-aks/01-main.tf`
- `24-Azure-AKS-Terraform/24-02-Terraform-Language-Basics/terraform-manifests-aks/02-variables.tf`
- `24-Azure-AKS-Terraform/24-02-Terraform-Language-Basics/terraform-manifests-aks/03-resource-group.tf`
- `24-Azure-AKS-Terraform/24-02-Terraform-Language-Basics/terraform-manifests-aks/08-outputs.tf`
- `24-Azure-AKS-Terraform/24-03-Create-AKS-Cluster/terraform-manifests-aks/01-main.tf`
- `24-Azure-AKS-Terraform/24-03-Create-AKS-Cluster/terraform-manifests-aks/02-variables.tf`
- `24-Azure-AKS-Terraform/24-03-Create-AKS-Cluster/terraform-manifests-aks/03-resource-group.tf`
- `24-Azure-AKS-Terraform/24-03-Create-AKS-Cluster/terraform-manifests-aks/04-aks-versions-datasource.tf`
- `24-Azure-AKS-Terraform/24-03-Create-AKS-Cluster/terraform-manifests-aks/05-log-analytics-workspace.tf`
- `24-Azure-AKS-Terraform/24-03-Create-AKS-Cluster/terraform-manifests-aks/06-aks-administrators-azure-ad.tf`
- `24-Azure-AKS-Terraform/24-03-Create-AKS-Cluster/terraform-manifests-aks/07-aks-cluster.tf`
- `24-Azure-AKS-Terraform/24-03-Create-AKS-Cluster/terraform-manifests-aks/08-outputs.tf`
- `24-Azure-AKS-Terraform/24-04-Create-AKS-NodePools-using-Terraform/terraform-manifests-aks/01-main.tf`
- `24-Azure-AKS-Terraform/24-04-Create-AKS-NodePools-using-Terraform/terraform-manifests-aks/02-variables.tf`
- `24-Azure-AKS-Terraform/24-04-Create-AKS-NodePools-using-Terraform/terraform-manifests-aks/03-resource-group.tf`
- `24-Azure-AKS-Terraform/24-04-Create-AKS-NodePools-using-Terraform/terraform-manifests-aks/04-aks-versions-datasource.tf`
- `24-Azure-AKS-Terraform/24-04-Create-AKS-NodePools-using-Terraform/terraform-manifests-aks/05-log-analytics-workspace.tf`
