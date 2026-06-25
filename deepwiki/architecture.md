# Architecture

> _Auto-generated DeepWiki. Derived from static analysis of the repository at the referenced commit. Verify against source before relying on operational details._

**Repository:** [`rseshi1/azure-aks-kubernetes-masterclass`](https://github.com/rseshi1/azure-aks-kubernetes-masterclass)  
**Default branch:** `master`  
**Generated:** 2026-06-25 01:19 UTC

## System architecture

The architecture below is derived from the repository's top-level structure and
detected components. Each top-level directory is treated as a logical component.

```mermaid
graph TD
    U["Consumer / User"]
    C0["24-Azure-AKS-Terraform<br/>(62 files)"]
    U --> C0
    C1["BACKUP-BEFORE-JULY2022-UPDATES<br/>(49 files)"]
    U --> C1
    C2["azure-aks-usermgmt-webapp-demo<br/>(38 files)"]
    U --> C2
    C3["25-Azure-DevOps-Terraform-Azure-AKS<br/>(26 files)"]
    U --> C3
    C4["10-Ingress-Context-Path-Based-Routing<br/>(25 files)"]
    U --> C4
    C5["13-Ingress-ExternalDNS-Domain-Name-Based-Routing<br/>(25 files)"]
    U --> C5
    C6["04-Kubernetes-Fundamentals-with-YAML<br/>(20 files)"]
    U --> C6
    C7["05-Azure-Disks-for-AKS-Storage<br/>(20 files)"]
    U --> C7
    C8["23-AKS-Production-Grade-Cluster-Design-using-az-aks-cli<br/>(18 files)"]
    U --> C8
    C9["18-Azure-Container-Registry-ACR<br/>(17 files)"]
    U --> C9
    RT["Runtime: Containers/Kubernetes"]
    C0 --> RT
    C1 --> RT
    C2 --> RT
    C3 --> RT
    C4 --> RT
    C5 --> RT
    C6 --> RT
    C7 --> RT
    C8 --> RT
    C9 --> RT
```

## Component responsibilities

| Component | Inferred responsibility | Evidence (path) |
| --- | --- | --- |
| `24-Azure-AKS-Terraform` | Project module / content | `24-Azure-AKS-Terraform/` (62 files) |
| `BACKUP-BEFORE-JULY2022-UPDATES` | Project module / content | `BACKUP-BEFORE-JULY2022-UPDATES/` (49 files) |
| `azure-aks-usermgmt-webapp-demo` | Project module / content | `azure-aks-usermgmt-webapp-demo/` (38 files) |
| `25-Azure-DevOps-Terraform-Azure-AKS` | Project module / content | `25-Azure-DevOps-Terraform-Azure-AKS/` (26 files) |
| `10-Ingress-Context-Path-Based-Routing` | Project module / content | `10-Ingress-Context-Path-Based-Routing/` (25 files) |
| `13-Ingress-ExternalDNS-Domain-Name-Based-Routing` | Project module / content | `13-Ingress-ExternalDNS-Domain-Name-Based-Routing/` (25 files) |
| `04-Kubernetes-Fundamentals-with-YAML` | Project module / content | `04-Kubernetes-Fundamentals-with-YAML/` (20 files) |
| `05-Azure-Disks-for-AKS-Storage` | Project module / content | `05-Azure-Disks-for-AKS-Storage/` (20 files) |
| `23-AKS-Production-Grade-Cluster-Design-using-az-aks-cli` | Project module / content | `23-AKS-Production-Grade-Cluster-Design-using-az-aks-cli/` (18 files) |
| `18-Azure-Container-Registry-ACR` | Project module / content | `18-Azure-Container-Registry-ACR/` (17 files) |
| `14-Ingress-SSL-with-LetsEncrypt` | Project module / content | `14-Ingress-SSL-with-LetsEncrypt/` (14 files) |
| `17-Azure-VirtualNodes-for-AKS` | Project module / content | `17-Azure-VirtualNodes-for-AKS/` (12 files) |
| `19-Azure-DevOps-with-AKS` | Project module / content | `19-Azure-DevOps-with-AKS/` (12 files) |
| `16-Kubernetes-Namespaces` | Project module / content | `16-Kubernetes-Namespaces/` (12 files) |
| `12-ExternalDNS-for-AzureDNS-on-AKS` | Project module / content | `12-ExternalDNS-for-AzureDNS-on-AKS/` (11 files) |
| `21-Azure-AKS-Authentication-and-RBAC` | Project module / content | `21-Azure-AKS-Authentication-and-RBAC/` (10 files) |
| `08-Azure-Files-for-AKS-Storage` | Project module / content | `08-Azure-Files-for-AKS-Storage/` (10 files) |
| `15-Kubernetes-Requests-Limits` | Project module / content | `15-Kubernetes-Requests-Limits/` (10 files) |
| `03-Kubernetes-Fundamentals-with-kubectl` | Project module / content | `03-Kubernetes-Fundamentals-with-kubectl/` (10 files) |
| `09-Ingress-Basic` | Project module / content | `09-Ingress-Basic/` (9 files) |

## Design patterns & layering

- **Declarative IaC** — desired-state infrastructure via Terraform.
- **Container orchestration** — workloads described as Kubernetes objects.

## Layer boundaries

- **Source / logic:** code files in the primary languages
  (Markdown, YAML, Terraform (HCL)).
- **Configuration:** 4 config file(s) (see [Code Structure](code-structure.md)).
- **Infrastructure / deploy:** Terraform, Kubernetes, Docker.
- **Automation:** no CI detected.

See the [data flow](diagrams/data-flow.md) and
[deployment topology](diagrams/deployment.md) diagrams for runtime views.
