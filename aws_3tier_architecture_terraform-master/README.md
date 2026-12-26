# ☁️ AWS Three-Tier Architecture using Terraform

<p align="center">
  <strong>Designing and Provisioning Scalable AWS Infrastructure with Infrastructure as Code (IaC)</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Cloud-AWS-orange?logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/IaC-Terraform-7B42BC?logo=terraform&logoColor=white" />
  <img src="https://img.shields.io/badge/Architecture-Three--Tier-blue" />
  <img src="https://img.shields.io/badge/Platform-Cloud%20Infrastructure-black" />
  <img src="https://img.shields.io/badge/Status-Project%20Repository-success" />
</p>

---

## 📌 Project Overview

This project demonstrates the implementation of a **Three-Tier Architecture on Amazon Web Services (AWS) using Terraform**.

The objective is to provision and manage cloud infrastructure through Infrastructure as Code (IaC), following a layered architecture that separates the presentation, application, and database tiers.

By using Terraform, infrastructure can be defined declaratively, version-controlled, reviewed, and provisioned consistently.

The architecture follows important cloud engineering principles:

- **Scalability:** Separate application layers for independent resource management.
- **Security:** Network isolation and controlled communication between tiers.
- **High Availability:** Architecture designed to support deployment across Availability Zones where configured.
- **Maintainability:** Infrastructure managed through reusable and organized Terraform configurations.
- **Automation:** Repeatable infrastructure provisioning using Terraform.

## 🏗️ Architecture Overview

The solution follows a traditional three-tier cloud architecture.

### 1. Presentation Tier (Web Layer)

Responsible for handling incoming user requests and delivering the application interface.

Typical AWS components:
- Amazon EC2
- Application Load Balancer (ALB)
- Public or appropriately isolated application subnets

### 2. Application Tier (Business Logic Layer)

Responsible for processing application requests, executing business logic, and communicating with the database.

Typical AWS components:
- Amazon EC2
- Internal Application Load Balancer (if configured)
- Private subnets
- Security Groups

### 3. Database Tier (Data Layer)

Responsible for persistent application data storage and database operations.

Typical AWS components:
- Amazon RDS
- DB Subnet Groups
- Private subnets
- Database Security Groups

### Architecture Flow

```text
                 INTERNET
                    |
                    |
              End Users
                    |
                    v
          +-------------------+
          |  Web / Frontend   |
          |       Tier        |
          +-------------------+
                    |
                    v
          +-------------------+
          | Application Tier  |
          | Business Logic    |
          +-------------------+
                    |
                    v
          +-------------------+
          |   Database Tier   |
          |   Amazon RDS      |
          +-------------------+
```

*Note: This is a conceptual three-tier architecture. Refer to the actual Terraform resources and configuration for the deployed network topology, load balancers, and connectivity.*

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Amazon Web Services (AWS) | Cloud infrastructure |
| Terraform | Infrastructure as Code |
| Amazon VPC | Network isolation |
| Amazon EC2 | Compute infrastructure |
| Amazon RDS | Managed database service |
| Application Load Balancer | Application traffic distribution |
| Security Groups | Network access control |
| AWS CLI | AWS account interaction |
| Git & GitHub | Version control |

*The specific AWS services provisioned depend on the Terraform configuration.*

## ✨ Key Highlights

- Infrastructure provisioning using Terraform.
- Implementation of a layered AWS architecture.
- Separation of presentation, application, and database responsibilities.
- Infrastructure configuration through declarative HCL.
- AWS resource management through Terraform providers.
- Repeatable deployment and infrastructure lifecycle management.
- Foundation for building scalable and maintainable cloud environments.

## 📂 Repository Structure

The repository contains a dedicated project directory:

```text
AWS3TIER_Architecture_Terraform_MASTER/
│
└── aws_3tier_architecture_terraform-master/
    │
    └── Terraform project configuration
```

Explore the nested directory for the actual `.tf` files, variables, outputs, modules, and other deployment configurations.

## ⚙️ Prerequisites

Before deploying this project, ensure that you have:

1. An active AWS account.
2. Terraform installed on your local machine.
3. AWS CLI installed and configured.
4. Appropriate AWS IAM permissions.
5. Git installed.
6. Basic knowledge of AWS networking and Terraform.

### Required Tools

- [Terraform](https://developer.hashicorp.com/terraform/install)
- [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
- [Git](https://git-scm.com/downloads)

## 🚀 Deployment Guide

Follow these steps to clone and deploy the infrastructure.

### Step 1: Clone the Repository

```bash
git clone https://github.com/BhaveshRawat/AWS3TIER_Architecture_Terraform_MASTER.git
```

### Step 2: Navigate to the Terraform Project

```bash
cd AWS3TIER_Architecture_Terraform_MASTER/aws_3tier_architecture_terraform-master
```

### Step 3: Configure AWS Credentials

Configure your AWS CLI:

```bash
aws configure
```

Provide your AWS credentials and preferred default region when prompted.

Verify your AWS identity:

```bash
aws sts get-caller-identity
```

**Security Note:** Never hardcode AWS access keys or secret keys inside Terraform files or commit them to GitHub.

### Step 4: Initialize Terraform

Download the required providers and initialize the working directory:

```bash
terraform init
```

### Step 5: Validate Terraform Configuration

Check the Terraform configuration for syntax and structural errors:

```bash
terraform validate
```

### Step 6: Review the Execution Plan

Inspect the infrastructure changes Terraform intends to make:

```bash
terraform plan
```

Review the planned resources carefully before proceeding.

### Step 7: Deploy AWS Infrastructure

Provision the infrastructure:

```bash
terraform apply
```

Review the execution plan and enter `yes` when prompted to approve the deployment.

### Step 8: Verify Deployment

Verify the provisioned AWS resources using:

- AWS Management Console.
- AWS CLI.
- Terraform outputs.
- Terraform state inspection.

```bash
terraform output
```

*Note: The availability of outputs depends on the project's `outputs.tf` configuration.*

## 🔐 Security Best Practices

When deploying or extending this infrastructure, consider the following security practices:

- Apply the principle of least privilege to IAM permissions.
- Keep databases inaccessible directly from the public internet.
- Restrict communication between application tiers using Security Groups.
- Avoid exposing unnecessary ports.
- Store sensitive information securely.
- Never commit `.tfstate`, credentials, or secret variable files to a public repository.
- Review Terraform plans before applying infrastructure changes.
- Enable encryption and database backups where supported.
- Regularly review AWS resource permissions and network access.

## 🧹 Infrastructure Cleanup

To remove the infrastructure provisioned by Terraform, navigate to the project directory and execute:

```bash
terraform destroy
```

Review the resources Terraform proposes to delete and confirm when prompted.

**Important:** Destroying infrastructure can permanently delete resources and data. Back up important information and verify the target AWS account and workspace before proceeding.

## 💡 Learning Outcomes

This project provides practical exposure to:

- AWS cloud infrastructure.
- Three-tier application architecture.
- Infrastructure as Code with Terraform.
- Terraform initialization, validation, planning, and deployment.
- AWS networking and infrastructure concepts.
- Cloud security and resource management.
- Infrastructure lifecycle management.

## 🔮 Future Enhancements

Potential improvements to extend this project include:

- Terraform modules for reusable infrastructure.
- Multi-Availability Zone deployment.
- Auto Scaling Groups for compute resources.
- Application Load Balancer integration.
- Remote Terraform state management using Amazon S3 and state locking.
- CI/CD automation using GitHub Actions.
- CloudWatch monitoring and alerting.
- Enhanced IAM policies and infrastructure security.
- Automated infrastructure testing.

## 👨‍💻 Author

**Bhavesh Rawat**

Cloud Computing | AWS | Terraform | DevOps | Infrastructure as Code

GitHub: [@BhaveshRawat](https://github.com/BhaveshRawat)

---

## ⭐ Support

If you find this project useful or educational, consider giving this repository a ⭐ on GitHub.

Feedback, suggestions, and contributions are always welcome!

**Building scalable cloud infrastructure, one Terraform configuration at a time.** ☁️
