# Azure Infrastructure Provisioning with Terraform (IaC)

This repository demonstrates **Infrastructure as Code (IaC)** fundamentals using **Terraform** to define, validate, and manage cloud resources on **Microsoft Azure**.

## Architecture Defined
- **Azure Resource Group (`azurerm_resource_group`):** Logical container for managing resource lifecycle.
- **Azure Storage Account (`azurerm_storage_account`):** Standard LRS storage configured via variables.
- **Azure Blob Container (`azurerm_storage_container`):** Private container designed for remote state or log storage.

## Key DevOps Practices Applied
- **Declarative Configuration (`main.tf`):** Defining the target cloud infrastructure state as code.
- **Parameterization (`variables.tf`):** Decoupling environment-specific values (location, naming) from core resource definitions.
- **State Security (`.gitignore`):** Preventing local `.terraform/` provider binaries and sensitive `.tfstate` files from being committed to version control.
- **Execution Plan Validation:** Verified resource dependency graphs and changes using `terraform init` and `terraform plan`.
