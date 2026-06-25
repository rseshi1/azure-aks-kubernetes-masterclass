# Architecture Diagram

> _Auto-generated DeepWiki. Derived from static analysis of the repository at the referenced commit. Verify against source before relying on operational details._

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
