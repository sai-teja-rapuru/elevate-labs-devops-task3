# Elevate Labs DevOps Internship - Task 3

## Objective
Provision and manage a local Docker container using Infrastructure as Code (IaC) with Terraform.

## Tools Used
- Terraform
- Docker Desktop

## Workflow & Commands Executed
1. `terraform init` - Initialized the working directory and downloaded the `kreuzwerker/docker` provider.
2. `terraform plan` - Previewed the execution plan before provisioning resources.
3. `terraform apply` - Provisioned the `nginx:latest` Docker image and running container on port `8080`.
4. `terraform state list` - Verified the active resources tracked in the Terraform state file.
5. `terraform destroy` - Cleaned up and removed the provisioned Docker container and image.

## Files Included
- `main.tf` - Terraform configuration file defining the Docker provider, image, and container resources.
- `execution_logs.txt` - Terminal output logs of all Terraform commands.