# Repository Overview

> _Auto-generated DeepWiki. Derived from static analysis of the repository at the referenced commit. Verify against source before relying on operational details._

**Repository:** [`rseshi1/azure-aks-kubernetes-masterclass`](https://github.com/rseshi1/azure-aks-kubernetes-masterclass)  
**Default branch:** `master`  
**Generated:** 2026-06-25 01:19 UTC

## Executive summary

`azure-aks-kubernetes-masterclass` is a **infrastructure-as-code / cloud provisioning project**. Based on static analysis of the codebase, it
provisions and configures cloud infrastructure. This page summarizes *what* the repository does, *why* it exists, and its
*major components*.

- **What it does:** Provisions and configures cloud infrastructure.
- **Why it exists:** Inferred from repository contents and the README (see
  excerpt below). This is a derived statement — confirm with the maintainers.
- **Major components:** 29 top-level component(s); see
  [Code Structure](code-structure.md).

## Business capabilities

- Provision cloud infrastructure declaratively via Terraform.
- Define Kubernetes workloads and deploy to a cluster.
- Build and run containerized services.
- Execute SQL-based data transformations/queries.

## Technology stack

| Layer | Detected technologies |
| --- | --- |
| Languages | Markdown, YAML, Terraform (HCL), Java, XML, HTML |
| Containerization | Docker (`19-Azure-DevOps-with-AKS/19-01-Azure-DevOps-BuildandPush-to-ACR/Git-Repository-files/Dockerfile`, `18-Azure-Container-Registry-ACR/18-01-ACR-attach-to-AKS/docker-manifests/Dockerfile`, `18-Azure-Container-Registry-ACR/18-02-ACR-not-attached-to-AKS-Schedule-to-NodePools/docker-manifests/Dockerfile`, `18-Azure-Container-Registry-ACR/18-03-ACR-not-attached-to-AKS-Schedule-to-VirtualNodes/docker-manifests/Dockerfile`, `azure-aks-usermgmt-webapp-demo/Dockerfile`) |
| IaC | Terraform (46 .tf files) |
| Orchestration | Kubernetes (262 manifests) |

## Major components

| Component (top-level dir) | Files |
| --- | --- |
| `24-Azure-AKS-Terraform` | 62 |
| `BACKUP-BEFORE-JULY2022-UPDATES` | 49 |
| `azure-aks-usermgmt-webapp-demo` | 38 |
| `25-Azure-DevOps-Terraform-Azure-AKS` | 26 |
| `10-Ingress-Context-Path-Based-Routing` | 25 |
| `13-Ingress-ExternalDNS-Domain-Name-Based-Routing` | 25 |
| `04-Kubernetes-Fundamentals-with-YAML` | 20 |
| `05-Azure-Disks-for-AKS-Storage` | 20 |
| `23-AKS-Production-Grade-Cluster-Design-using-az-aks-cli` | 18 |
| `18-Azure-Container-Registry-ACR` | 17 |
| `14-Ingress-SSL-with-LetsEncrypt` | 14 |
| `17-Azure-VirtualNodes-for-AKS` | 12 |
| `19-Azure-DevOps-with-AKS` | 12 |
| `16-Kubernetes-Namespaces` | 12 |
| `12-ExternalDNS-for-AzureDNS-on-AKS` | 11 |
| `21-Azure-AKS-Authentication-and-RBAC` | 10 |
| `08-Azure-Files-for-AKS-Storage` | 10 |
| `15-Kubernetes-Requests-Limits` | 10 |
| `03-Kubernetes-Fundamentals-with-kubectl` | 10 |
| `09-Ingress-Basic` | 9 |
| `07-Kubernetes-Secrets` | 9 |
| `20-Azure-AKS-HTTP-Application-Routing` | 7 |
| `22-Azure-AKS-Autoscaling` | 5 |
| `06-Azure-MySQL-for-AKS-Storage` | 4 |
| `ppt-presentation` | 3 |

## README (`README.md`) excerpt

# Azure Kubernetes Service with Azure DevOps and Terraform 

[![Image](https://stacksimplify.com/course-images/azure-kubernetes-service-with-azure-devops-and-terraform-bestseller.png "Azure Kubernetes Service with Azure DevOps and Terraform")](https://www.udemy.com/course/azure-kubernetes-service-with-azure-devops-and-terraform/?referralCode=2499BF7F5FAAA506ED42)


## Course Modules

| S.No | Azure Service Name |
| ---- | ---------------- |
| 1.   | Create Azure AKS Cluster using Azure Portal |
| 2.   | [Docker Fundamentals](https://github.com/stacksimplify/docker-fundamentals) |
| 3.   | Imperative Method: Kubernetes Fundamentals using kubectl |
| 4.   | Declarative Method: Kubernetes Fundamentals using YAML |
| 5.   | Azure Disks for AKS Storage |
| 5.1  | Custom Storage Class, PVC and PV |
| 5.2  | AKS default Storage class, PVC and PV |
| 5.3  | User Management Web Application Deployment with MySQL as storage using Storage Class, PVC and PV |
| 6.   | Azure MySQL for AKS Storage |
| 7.   | Kubernetes Secrets |
| 8.   | Azure Files for AKS Storage |
| 9.   | Ingress Basics |
| 10.  | Ingress Context path based Routing |
| 11.  | Azure DNS Zones - Delegate domain from AWS to Azure |
| 12.  | Ingress and External DNS with Azure DNS Zones|
| 13.  | Ingress Domain Name based Routing with External DNS |
| 14.  | Ingress SSL with LetsEncrypt |
| 15.  | Kubernetes Requests & Limits |
| 16.  | Kubernetes Namespaces |
| 16.1 | Kubernetes Namespaces - Imperative |
| 16.2 | Kubernetes Namespaces - Limit Range |
| 16.3 | Kubernetes Namespaces - Resource Quota |
| 17   | Azure Virtual Nodes for AKS |
| 17.1 | Azure Virtual Nodes Basics |
| 17.2 | Azure AKS Virtual Nodes Mixed Mode Deployments |
| 18   | Azure Container Registry for AKS |
| 18.1 | Integrate Azure Container Registry ACR with AKS |
| 18.2 | Azure AKS Pull Docker Images from ACR using Service Principal |
| 18.3 | Pull Docker Images from ACR using Service Principal and Run on Azure Virtual Nodes |
| 19   | Azure DevOps with AKS Cluster |
| 19.1 | Azure DevOps - Build and Push Docker Image to Azure Container Registry |
| 19.2 | Azure DevOps - Build, Push to ACR and Deploy to AKS |
| 19.3 | Azure DevOps - Create Starter Pipeline |
| 19.4 | Azure DevOps - Release Pipelines |
| 20   | Azure AKS - Enable HTTP Application Routing AddOn |
| 21   | Azure AKS Authentication with Azure AD and Kubernetes RBAC |
| 21.1 | Azure AKS Cluster Access with Multiple Clusters |
| 21.2 | Azure AD Integration with Azure AKS for Authentication |
| 21.3 | Kubernetes RBAC Role & Role Binding with Azure AD on AKS |
| 21.4 | Kubernetes RBAC Cluster Role & Role Binding with AD on AKS |
| 22   | Azure AKS Cluster Autoscaling |
| 22.1 | Azure AKS - Cluster Autoscaler |
| 22.2 | Azure AKS - Horizontal Pod Autoscaler HPA |
| 23   | Azure AKS Production Grade Cluster Design using AZ AKS CLI |
| 23.1 | Create Azure AKS Cluster using AZ AKS CLI |
| 23.2 | Create Azure AKS Linux, Windows and Virtual Node Pools |
| 23.3 | Deploy Apps to Azure AKS Linux, Windows and Virtual Node Pools|
| 24   | Provision Azure AKS Clusters using Terraform |
| 24.1 | Terraform Command Basics |
| 24.2 | Terraform Language Basics |
| 24.3 | Provision AKS Cluster using Terraform |
| 24.4 | Create AKS Cluster Linux and Windows Node Pools |
| 24.5 | Create Azure AKS Cluster using Custom Virtual Network |
| 25   | Provision Azure AKS using Terraform & Azure DevOps |

## Azure Services Covered

| S.No | Azure Service Name |
| -----| ------------------ |
| 01.  | Azure AKS  |
| 02.  | Azure Disks  |
| 03.  | Azure Files  |
| 04.  | Azure MySQL Database  |
| 05.  | Azure Storage Accounts  |
| 06.  | Azure Cloud Shell  |
| 07.  | Azure Load Balancer  |
| 08.  | Azure DNS Zones  |
| 09.  | Azure Container Registries ACR  |
| 10.  | Azure Container Registries ACR with Azure Service Principal |
| 11.  | Azure DevOps - Build Pipelines with ACR & Github Repositories |
| 12.  | Azure DevOps - Release Pipelines with AKS|
| 13.  | Azure Public IP 

_…(truncated; see full README)_

