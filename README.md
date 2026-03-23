# Azure Cloud Infrastructure & AKS GitOps POC

Demonstrates enterprise-grade Azure cloud infrastructure patterns: Terraform-provisioned AKS cluster with Flux CD GitOps, multi-stage Azure DevOps CI/CD pipeline, Helm chart deployment, and PowerShell automation for Windows/SQL operations.

## Architecture

```
Azure DevOps YAML Pipeline
  Stage 1: Terraform Plan/Apply (AKS + Networking + Key Vault)
  Stage 2: Packer VM Image Build
  Stage 3: Helm Chart Deploy → AKS
  Stage 4: PowerShell SQL Health Check
        │
        ▼
Azure Kubernetes Service (AKS)
  ├── Node Pool (Standard_D4s_v3)
  ├── Flux CD (GitOps reconciliation)
  │     └── HelmRelease → app-chart
  └── Network Policy (Calico)
        │
        ▼
Azure Infrastructure (Terraform)
  ├── Resource Group
  ├── VNET + Subnets + NSGs
  ├── AKS Cluster (RBAC + Managed Identity)
  ├── Azure Key Vault (secrets)
  └── Azure Monitor + Log Analytics
```

## Components

| Component | Purpose |
|-----------|---------|
| `terraform/` | AKS cluster, VNET, NSG, Key Vault, Log Analytics |
| `helm/app-chart/` | Helm chart for sample application deployment |
| `flux/` | Flux CD GitOps configuration (HelmRelease, Kustomization) |
| `scripts/` | PowerShell automation (Windows config, SQL health checks) |
| `tests/` | pytest suite validating all infrastructure patterns |

## Author

Haswanth Varma Gangaraju — [github.com/haswanth-gangaraju](https://github.com/haswanth-gangaraju)
