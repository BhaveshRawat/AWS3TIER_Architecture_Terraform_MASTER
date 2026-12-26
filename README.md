# ☁️ AWS Load-Balanced Web + Private Database Tier with Terraform

![Terraform](https://img.shields.io/badge/IaC-Terraform-7B42BC?logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/Cloud-AWS-FF9900)
![Provider](https://img.shields.io/badge/hashicorp%2Faws-4.20.1-blue)
![Region](https://img.shields.io/badge/Region-ap--south--1-232F3E)

A custom AWS network and compute stack defined entirely in Terraform: a VPC across two Availability Zones, an internet-facing Application Load Balancer in front of two EC2 web servers, and a database host isolated in a private subnet with outbound access through a NAT Gateway.

![Architecture diagram](docs/architecture.png)

## ✨ At a glance

| Area | What is built |
|---|---|
| **Networking** | VPC `10.0.0.0/16`, 2 public subnets, 1 private subnet, Internet Gateway, NAT Gateway, route tables |
| **Load balancing** | Application Load Balancer, HTTP listener, target group with health checks |
| **Compute** | 3 × `t2.micro` EC2 (2 web, 1 database host) |
| **Security** | Separate security groups for web and database; database host has no public IP |
| **IaC** | 21 resources, `count`-driven subnets, instances and attachments, pinned provider version |

## 🔄 Request flow

```mermaid
sequenceDiagram
    participant U as User
    participant A as Load Balancer
    participant W as Web servers (2 AZs)
    U->>A: HTTP request on port 80
    A->>W: Forward to a registered target
    W-->>A: Response
    A-->>U: Response
    loop Every 10 seconds
        A->>W: Health check GET /
    end
```

The database host accepts port 3306 for future application use. No database engine or application code is installed by this configuration.

## 🧩 How Terraform builds it

```mermaid
flowchart LR
    VPC --> SUB[Subnets]
    VPC --> IGW[Internet Gateway]
    VPC --> SG[Security Groups]
    IGW --> NAT[NAT Gateway]
    EIP[Elastic IP] --> NAT
    SUB --> NAT
    IGW --> PUBRT[Public route table]
    NAT --> PRIRT[Default route table]
    SUB --> EC2[EC2 instances]
    SG --> EC2
    SUB --> ALB[Load Balancer]
    SG --> ALB
    ALB --> L[Listener]
    VPC --> TG[Target Group]
    TG --> L
    EC2 --> ATT[Target attachments]
    TG --> ATT
```

## 🔐 Network design

| Subnet | CIDR | AZ | Default route | Hosts |
|---|---|---|---|---|
| Public 1 | `10.0.1.0/24` | ap-south-1a | Internet Gateway | Web server, NAT Gateway, ALB |
| Public 2 | `10.0.2.0/24` | ap-south-1b | Internet Gateway | Web server, ALB |
| Private | `10.0.3.0/24` | ap-south-1b | NAT Gateway | Database host |

| Security group | Inbound | Outbound | Attached to |
|---|---|---|---|
| `allow_tls` | 22, 80 from `0.0.0.0/0` | All | Web servers, ALB |
| `allow_tls_db` | 22, 3306 from `0.0.0.0/0` | All | Database host |

These rules are deliberately simple for a learning lab. See [Known limitations](#-known-limitations-and-roadmap) before reusing them.

## 📂 Project structure

```text
.
├── README.md
├── docs/architecture.png
└── aws_3tier_architecture_terraform-master/
    ├── provider.tf      # AWS provider and region
    ├── variables.tf     # Public subnet CIDRs and AZs
    ├── vpc.tf           # VPC
    ├── subnet.tf        # Public and private subnets
    ├── internetgw.tf    # Internet Gateway
    ├── eip.tf           # Elastic IP for NAT
    ├── natgw.tf         # NAT Gateway
    ├── route-tb.tf      # Public and private routing
    ├── sg.tf            # Security groups
    ├── ec2.tf           # Web and database instances
    ├── alb.tf           # Load balancer, target group, listener
    └── nacl.tf          # Network ACL draft (commented out)
```

## 🚀 Deployment

**You need:** Terraform, AWS CLI with configured credentials, and permissions for EC2, VPC and Elastic Load Balancing.

> 💰 The NAT Gateway, load balancer, public IPv4 addresses and instances can incur charges. Destroy the stack when you finish.

```bash
git clone https://github.com/BhaveshRawat/AWS3TIER_Architecture_Terraform_MASTER.git
cd AWS3TIER_Architecture_Terraform_MASTER/aws_3tier_architecture_terraform-master

# The code expects a key pair named "pswain" and its .pem file in this folder
aws ec2 create-key-pair --key-name pswain --region ap-south-1 \
  --query KeyMaterial --output text > pswain.pem
chmod 400 pswain.pem

terraform init
terraform validate
terraform plan
terraform apply
```

### Serve a test page

The instances start without a web server, so the load balancer returns an error until you install one. SSH into **each** web server and run:

```bash
ssh -i pswain.pem ec2-user@<web-server-public-ip>

sudo yum install -y httpd
echo "Hello from $(hostname)" | sudo tee /var/www/html/index.html
sudo systemctl enable --now httpd
```

Then get the load balancer address and open it over `http://`:

```bash
aws elbv2 describe-load-balancers --names test-lb-tf --region ap-south-1 \
  --query 'LoadBalancers[0].DNSName' --output text
```

### Clean up

```bash
terraform destroy
aws ec2 delete-key-pair --key-name pswain --region ap-south-1
```

## 🛣 Known limitations and roadmap

- [ ] Restrict SSH to a trusted IP, or replace it with SSM Session Manager
- [ ] Give the ALB its own security group and allow web traffic only from it
- [ ] Allow port 3306 only from the web/application security group
- [ ] Remove the provisioner that copies the private key onto the web servers
- [ ] Bootstrap web servers with `user_data`
- [ ] Add a dedicated private application tier for a full three-tier design
- [ ] Replace the database host with Amazon RDS in a Multi-AZ subnet group
- [ ] Add HTTPS with AWS Certificate Manager
- [ ] Add Auto Scaling, `outputs.tf`, AMI lookup and remote state
- [ ] Add CI checks with GitHub Actions

## 🙏 Credits

The Terraform configuration is based on work by [Ranjit Kumar Swain](https://github.com/ranjit4github).

## 👨‍💻 Maintainer

**Bhavesh Rawat**, AWS Cloud Engineer · [GitHub](https://github.com/BhaveshRawat)
