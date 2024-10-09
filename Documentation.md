# DevSecOps Pipeline Documentation

## Table of Contents
- [Introduction](#introduction)
- [Project Architecture](#project-architecture)
- [Technologies Used](#technologies-used)
- [Directory Structure](#directory-structure)
- [Prerequisites](#prerequisites)
- [Infrastructure Setup](#infrastructure-setup)
- [Jenkins Setup](#jenkins-setup)
- [Pipeline Breakdown](#pipeline-breakdown)
  - [Infrastructure as Code (Terraform)](#infrastructure-as-code-terraform)
  - [Jenkins Pipelines](#jenkins-pipelines)
  - [Helm Deployment](#helm-deployment)
  - [Ansible Configuration](#ansible-configuration)
- [Kubernetes Setup](#kubernetes-setup)
- [AWS Resources](#aws-resources)
- [Security Considerations](#security-considerations)
- [Troubleshooting](#troubleshooting)
- [Contribution Guidelines](#contribution-guidelines)

---

## Introduction

This project implements a **DevSecOps Pipeline** to manage cloud infrastructure, applications, and security with a focus on automation using **Terraform**, **Jenkins**, **Ansible**, **Docker**, **Kubernetes**, and **Helm**. The infrastructure is deployed on AWS, following best practices for scalability, security, and modularity.

## Project Architecture

The project is designed to automate the provisioning and management of AWS resources using Infrastructure as Code (IaC) and handle CI/CD for applications deployed on Kubernetes.

### Key Components:
- **Terraform**: Manages AWS infrastructure.
- **Jenkins**: CI/CD server for running build, test, and deployment pipelines.
- **Helm**: Manages Kubernetes application deployments.
- **Ansible**: Configures EC2 instances and deploys software dependencies.
- **Docker**: Containerizes the applications for consistent deployment.
- **Kubernetes (EKS)**: Orchestrates the Docker containers.
- **Amazon ECR**: Stores Docker images.

---

## Technologies Used

- **Terraform**: Automating AWS infrastructure provisioning.
- **Jenkins**: Orchestrating CI/CD pipelines.
- **Ansible**: Configuration management.
- **Docker**: Containerization.
- **Kubernetes (EKS)**: Container orchestration.
- **Helm**: Kubernetes package manager.
- **AWS (IAM, EC2, S3, EKS, VPC, etc.)**

---

## Directory Structure

The project follows a modular structure to separate concerns and organize code by services:

```
├── ansible/
│   └── playbooks/
├── helm/
│   └── charts/
├── jenkins/
│   └── Jenkinsfile
├── src/
│   └── app/        # Source code of your application
├── terraform/
│   ├── backend/
│   ├── modules/
│   ├── resources/
│   ├── main.tf
│   ├── outputs.tf
│   └── variables.tf
└── .github/
    └── workflows/
```

- **terraform/**: Contains infrastructure code.
- **ansible/**: Playbooks for configuring instances and deploying dependencies.
- **helm/**: Helm charts for Kubernetes deployments.
- **jenkins/**: Jenkins pipelines and configuration.
- **src/**: Application source code.
- **.github/**: GitHub Actions workflows for CI/CD.

---

## Prerequisites

Before starting, ensure the following are installed:
- **Terraform**: v1.5.x or higher
- **AWS CLI**: Version 2.x
- **kubectl**: v1.25 or higher
- **Helm**: v3.x or higher
- **Docker**: v20.x or higher
- **Ansible**: v2.9.x or higher
- **Jenkins**: Version 2.346.x or higher (deployed on AWS EKS)

---

## Infrastructure Setup

### Terraform
1. Clone the project repository:
   ```bash
   git clone https://github.com/your-repo/devsecops-pipeline.git
   cd devsecops-pipeline/terraform
   ```

2. Initialize and apply the Terraform configuration:
   ```bash
   terraform init
   terraform apply
   ```

3. This will provision:
   - VPC with subnets, routes, and internet gateway.
   - EC2 instances and EKS cluster.
   - S3 bucket for Terraform state storage.
   - IAM roles and policies.

---

## Jenkins Setup

### Deploy Jenkins to EKS
1. Deploy Jenkins using Helm:
   ```bash
   helm install jenkins stable/jenkins --namespace devsecops
   ```

2. Configure Jenkins to use the following plugins:
   - **Terraform**: To handle IaC.
   - **Kubernetes**: To manage deployments.
   - **AWS Credentials**: For access to AWS resources.

---

## Pipeline Breakdown

### Infrastructure as Code (Terraform)
- **IAM, VPC, EC2**: Terraform manages the provisioning of IAM roles, VPC networks, and EC2 instances for development.
- **EKS Cluster**: Managed Kubernetes cluster on AWS.

### Jenkins Pipelines
Two Jenkins pipelines are configured:
1. **Infrastructure Pipeline**: Handles the provisioning and update of cloud resources using Terraform.
2. **Application Pipeline**: Dockerizes and deploys applications to EKS.

### Helm Deployment
Helm charts manage the Kubernetes deployment of Jenkins, as well as the applications.

### Ansible Configuration
Ansible playbooks configure EC2 instances by:
- Installing dependencies like Python, Node.js, and Docker.
- Setting up SSH access for remote development.

---

## Kubernetes Setup

- Deploy applications using Helm to your EKS cluster.
- A PersistentVolumeClaim (PVC) is created using Kubernetes manifests to provide persistent storage for Jenkins or other applications.

---

## AWS Resources

The following AWS resources are created:
- **VPC**: Virtual Private Cloud for network management.
- **EC2 Instances**: For running the applications and Jenkins agents.
- **IAM Roles**: To control access to AWS services.
- **EKS Cluster**: For managing Kubernetes workloads.
- **S3 Bucket**: For Terraform state storage and application logs.

---

## Security Considerations

- IAM roles are configured with least-privilege access.
- S3 buckets are encrypted with server-side encryption (SSE).
- Security groups are configured for restricted inbound access.
- Jenkins is secured using AWS IAM roles for access to sensitive credentials.

---

## Troubleshooting

- **EKS Cluster Fails to Start**: Check IAM roles and ensure proper permissions are granted for EKS service.
- **Terraform State Issues**: Ensure S3 bucket is accessible and properly versioned.
- **Jenkins Not Responding**: Verify Helm deployment and Kubernetes logs for troubleshooting.
- **Node Group Updates Fail**: Ensure the node group is in the "ACTIVE" state before attempting to update.

---

## Contribution Guidelines

Contributions are welcome! Please follow these steps:
1. Fork the repository.
2. Create a new branch for your feature or bugfix.
3. Make your changes and submit a pull request.

Ensure that your code follows best practices and passes all CI checks.
