# devops-task-3-terraform
# Task 3: Infrastructure as Code (IaC) with Terraform

## Project Overview

This project demonstrates Infrastructure as Code (IaC) using **Terraform** to provision and manage Docker infrastructure.

Using Terraform, I automated the creation of an Nginx Docker image and container instead of manually creating Docker resources.

## Tools & Technologies

- Terraform
- Docker
- Docker Desktop
- Ubuntu (WSL2)
- Git & GitHub
- Nginx

## Project Architecture

```text
Terraform Configuration (main.tf)
              |
              v
       Terraform Provider
              |
              v
         Docker Engine
              |
              v
       Download Nginx Image
              |
              v
       Create Docker Container
              |
              v
     Access via localhost:8080
```

## Project Configuration

| Component | Configuration |
|---|---|
| Docker Image | nginx:latest |
| Container Name | terraform-nginx |
| Internal Port | 80 |
| External Port | 8080 |
| Provider | kreuzwerker/docker |

## Project Files

```text
terraform-docker-task/
│
├── main.tf
├── .gitignore
├── .terraform.lock.hcl
└── README.md
```

## Implementation Steps

### 1. Configure Terraform Provider

Configured the Docker provider in `main.tf` to connect Terraform with the Docker Engine.

### 2. Initialize Terraform

```bash
terraform init
```

Downloads the required Docker provider.

### 3. Validate Configuration

```bash
terraform validate
```

Checks whether the Terraform configuration is valid.

### 4. Generate Execution Plan

```bash
terraform plan
```

Previews the infrastructure changes before applying them.

### 5. Apply Configuration

```bash
terraform apply
```

Creates the Docker image and container.

### 6. Verify Docker Container

```bash
docker ps
```

Checks whether the Nginx container is running.

### 7. Access Nginx

Open the following URL in your browser:

http://localhost:8080

The Nginx welcome page confirms that the container is accessible.

### 8. Inspect Terraform State

```bash
terraform state list
```

Displays the resources managed by Terraform.

### 9. Destroy Infrastructure

```bash
terraform destroy
```

Removes the Docker resources created by Terraform.

## Key Learnings

- Understanding Infrastructure as Code.
- Installing and configuring Terraform.
- Working with Terraform providers and resources.
- Automating Docker image and container creation.
- Using Terraform commands such as init, validate, plan, apply, and destroy.
- Managing infrastructure through Git and GitHub.

## Author

**Preetham V**

GitHub: https://github.com/preethamvs6

Portfolio: https://preethamv.vercel.app

---

**Internship:** Elevate Labs DevOps Internship  
**Task:** Task 3 – Infrastructure as Code with Terraform
