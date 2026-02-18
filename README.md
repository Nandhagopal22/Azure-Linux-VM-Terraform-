# Azure Linux VM — Terraform

Provisions an Ubuntu 20.04 LTS Virtual Machine on Azure with all required networking infrastructure using Terraform.

---

## What This Creates

- Resource Group
- Virtual Network (10.0.0.0/16) and Subnet (10.0.1.0/24)
- Network Security Group with SSH (22) and HTTP (80) inbound rules
- Static Public IP
- Network Interface
- Ubuntu 20.04 LTS VM (Standard_B1s)

---

## Prerequisites

- Terraform >= 1.3.0
- Azure CLI installed and logged in (`az login`)
- SSH key pair on your machine (`~/.ssh/id_rsa.pub`)

---

## Usage

```bash
# 1. Clone the repo
git clone https://github.com/your-username/azure-linux-vm-terraform.git
cd azure-linux-vm-terraform

# 2. Copy and fill in your variables
cp terraform.tfvars.example terraform.tfvars

# 3. Initialize
terraform init

# 4. Preview
terraform plan

# 5. Apply
terraform apply

# 6. Connect to VM (shown in outputs)
ssh azureuser@<public-ip>

# 7. Destroy when done
terraform destroy
```

---

## Variables

| Name | Description | Default |
|---|---|---|
| project_name | Prefix for resource names | devops-demo |
| environment | dev / uat / prod | dev |
| location | Azure region | East US |
| vm_size | VM SKU | Standard_B1s |
| admin_username | Linux admin user | azureuser |
| ssh_public_key_path | Path to SSH public key | ~/.ssh/id_rsa.pub |

---

## Notes

- `terraform.tfvars` is excluded from Git — contains environment-specific values
- Terraform state files are excluded — use Azure Blob Storage for remote state in team environments
- SSH key authentication only — password login is disabled

---

## Author

Nandhagopal M — DevOps Engineer
