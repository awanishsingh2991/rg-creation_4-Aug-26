<div align="center">

# ☁️ Azure Resource Group Creation (`rg-creation_4-Aug-26`)

**Dynamic multi-Resource-Group provisioning on Microsoft Azure using Terraform `for_each` and `azurerm` provider `5.0.0`.**

<br/>

[![Terraform](https://img.shields.io/badge/Terraform-IaC-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)](https://www.terraform.io/)
[![Azure Provider](https://img.shields.io/badge/azurerm-5.0.0-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://registry.terraform.io/providers/hashicorp/azurerm/latest)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue?style=for-the-badge)](LICENSE)

</div>

---

## 📌 Overview

This repository provisions multiple **Azure Resource Groups** dynamically using Terraform's `for_each` meta-argument driven by a map variable (`var.rg`).

Currently configured resources (from `terraform.tfvars`):

| Map Key | Resource Group Name | Azure Region |
| :--- | :--- | :--- |
| `rg1` | `rg-test` | `westus` |
| `rg2` | `rg-test1` | `westus` |

## 🏗️ Workflow Diagram

```mermaid
flowchart LR
    TFV["terraform.tfvars (var.rg map)"] --> VAR["variable.tf (variable rg)"]
    VAR --> MAIN["main.tf (azurerm_resource_group.rgss)"]
    PROV["provider.tf (azurerm 5.0.0)"] --> MAIN
    MAIN --> RG1["rg-test (westus)"]
    MAIN --> RG2["rg-test1 (westus)"]
```

---

## 📁 Folder Structure

```text
rg-creation_4-Aug-26/
├── main.tf           # azurerm_resource_group resource using for_each
├── provider.tf       # hashicorp/azurerm provider configuration (version 5.0.0)
├── variable.tf       # Input variable declaration (rg)
├── terraform.tfvars  # Resource Group map values (rg1, rg2)
├── .gitignore        # Excludes .terraform/, *.tfstate, *.tfvars.json, overrides
├── LICENSE           # GNU General Public License v3.0
└── README.md
```

---

## 🚀 Prerequisites & Quick Start

### Prerequisites
- [Terraform](https://developer.hashicorp.com/terraform/downloads) installed locally
- [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) authenticated to an active Azure subscription

### Deploy

```bash
# 1. Authenticate to Azure
az login

# 2. Initialize Terraform & download hashicorp/azurerm 5.0.0
terraform init

# 3. Validate formatting & configuration
terraform fmt -check
terraform validate

# 4. Preview changes
terraform plan -out=tfplan

# 5. Apply changes
terraform apply tfplan
```

### Add Another Resource Group

Add a new entry to `terraform.tfvars` (the `for_each` block handles creation automatically without duplicating resource blocks):

```hcl
rg = {
  rg1 = {
    name     = "rg-test"
    location = "westus"
  }
  rg2 = {
    name     = "rg-test1"
    location = "westus"
  }
  rg3 = {
    name     = "rg-test2"
    location = "westus"
  }
}
```

### Destroy Resources

```bash
terraform destroy
```

---

## 📝 Best Practices Notes

- Add explicit type constraints (e.g., `map(object({ name = string, location = string }))`) to `variable "rg"` in `variable.tf` for early input validation.
- For shared or production environments, ignore `*.tfvars` in `.gitignore` and commit only a `terraform.tfvars.example` template.
- Add mandatory resource tags (`environment`, `owner`, `project`) and consider configuring a remote Azure Storage backend for state management.

---

<div align="center">
  Maintained by <a href="https://github.com/awanishsingh2991"><b>Awanish Kumar Singh</b></a> &nbsp;&bull;&nbsp; DevSecOps Engineer
</div>
