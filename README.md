# 🛠️ TASK 3: Infrastructure as Code (IaC) with Terraform

## 📌 Objective
Use Terraform to provision a local Docker container running **NGINX v1.18**, demonstrating Infrastructure as Code (IaC) principles.

---

## ⚙️ Tools
- Terraform
- Docker

---


## Step 1: Install Requirements (Ubuntu)
sudo apt update
sudo apt install -y docker.io terraform

## Step 2: Enable Docker
sudo systemctl start docker
sudo systemctl enable docker

## Step 3: Create a folder
mkdir terraform-docker
cd terraform-docker
- `nano main.tf`  – Terraform config to provision the container


## Step 4: Initialize Terraform
terraform init
## Initializes the working directory and downloads required providers (like Docker).


## Step 5: Preview Resources
terraform plan
## Shows what Terraform will do without making any changes — safe way to verify.

## Step 6: Apply to Provision NGINX Container
terraform apply -auto-approve
## Provisions the container based on the config.
## Step 7: Access NGINX in Browser
http://localhost:8080

## Step 8: Check Resources Managed by Terraform
terraform state list
## Lists resources currently tracked by Terraform (like image and container).

## Step 9: Destroy Infrastructure When Done
terraform destroy -auto-approve
## Destroys everything created by Terraform.
