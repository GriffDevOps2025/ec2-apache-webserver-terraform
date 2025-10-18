# EC2 Apache Webserver - Terraform Infrastructure

A production-ready Infrastructure as Code (IaC) solution for deploying a secure, scalable Apache web server on Amazon Web Services (AWS) using Terraform. This project automates the provisioning of EC2 instances with pre-configured Apache HTTP Server, networking components, and security controls.

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Security Considerations](#security-considerations)
- [Customization](#customization)
- [Troubleshooting](#troubleshooting)
- [Cost Optimization](#cost-optimization)
- [Contributing](#contributing)
- [License](#license)

## Overview

This Terraform project provides a streamlined approach to deploying web infrastructure on AWS. It eliminates manual server configuration by codifying all infrastructure requirements, ensuring consistent, repeatable deployments across different environments.

**What This Project Does:**
- Provisions an AWS EC2 instance with appropriate instance type and AMI
- Configures networking components (VPC, subnets, internet gateway, route tables)
- Sets up security groups with customizable firewall rules
- Installs and configures Apache HTTP Server automatically
- Enables SSH access for server management
- Provides infrastructure outputs for easy access to server details

**Use Cases:**
- Hosting static websites and web applications
- Development and testing environments
- Learning infrastructure automation and cloud computing
- Proof-of-concept deployments
- Personal projects and portfolios

## Architecture

```
┌─────────────────────────────────────────────┐
│              AWS Cloud (Region)             │
│                                             │
│  ┌───────────────────────────────────────┐ │
│  │    VPC (10.0.0.0/16)                  │ │
│  │                                       │ │
│  │  ┌─────────────────────────────────┐ │ │
│  │  │  Public Subnet (10.0.1.0/24)    │ │ │
│  │  │                                 │ │ │
│  │  │  ┌───────────────────────────┐ │ │ │
│  │  │  │   EC2 Instance            │ │ │ │
│  │  │  │   - Apache Web Server     │ │ │ │
│  │  │  │   - Elastic IP            │ │ │ │
│  │  │  │   - Security Group        │ │ │ │
│  │  │  └───────────────────────────┘ │ │ │
│  │  │                                 │ │ │
│  │  └─────────────────────────────────┘ │ │
│  │             │                         │ │
│  │  ┌──────────▼──────────┐              │ │
│  │  │  Internet Gateway   │              │ │
│  │  └─────────────────────┘              │ │
│  │                                       │ │
│  └───────────────────────────────────────┘ │
│                                             │
└─────────────────────────────────────────────┘
                    │
                    │ HTTP/HTTPS/SSH
                    ▼
              [Internet Users]
```

## Features

### Infrastructure Components

- **EC2 Instance**: Configurable compute resource running Amazon Linux 2 or Ubuntu
- **VPC**: Isolated virtual network with customizable CIDR block
- **Public Subnet**: Internet-accessible subnet for web server placement
- **Internet Gateway**: Enables communication between VPC and the internet
- **Route Tables**: Manages traffic routing for public internet access
- **Security Groups**: Stateful firewall controlling inbound and outbound traffic
- **Elastic IP**: Static public IP address for consistent endpoint access
- **SSH Key Pair**: Secure authentication for server management

### Automation Features

- **Automated Installation**: Apache HTTP Server installed via user data script
- **Service Configuration**: Apache automatically starts on boot
- **Infrastructure as Code**: All resources version-controlled and reproducible
- **Idempotent Deployments**: Safe to run multiple times without unintended changes
- **Resource Tagging**: Organized resource management with custom tags
- **Output Values**: Automatic display of connection details post-deployment

## Prerequisites

### Required Tools

1. **Terraform** (>= 1.0.0)
   ```bash
   # MacOS
   brew install terraform
   
   # Linux
   wget https://releases.hashicorp.com/terraform/1.6.0/terraform_1.6.0_linux_amd64.zip
   unzip terraform_1.6.0_linux_amd64.zip
   sudo mv terraform /usr/local/bin/
   
   # Windows
   # Download from: https://www.terraform.io/downloads
   ```

2. **AWS CLI** (>= 2.0)
   ```bash
   # MacOS
   brew install awscli
   
   # Linux
   curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
   unzip awscliv2.zip
   sudo ./aws/install
   
   # Windows
   # Download MSI installer from: https://aws.amazon.com/cli/
   ```

3. **Git** (for cloning repository)
   ```bash
   # MacOS
   brew install git
   
   # Linux (Ubuntu/Debian)
   sudo apt-get install git
   
   # Linux (RHEL/CentOS)
   sudo yum install git
   ```

### AWS Requirements

1. **AWS Account**: Active AWS account with billing enabled
2. **IAM User**: User with programmatic access and appropriate permissions
3. **Access Keys**: AWS Access Key ID and Secret Access Key
4. **Required IAM Permissions**:
   - `ec2:*` (EC2 full access)
   - `vpc:*` (VPC full access)
   - `iam:CreateRole` (for instance profiles, if used)
   - `iam:AttachRolePolicy` (for instance profiles, if used)

### Knowledge Prerequisites

- Basic understanding of AWS services (EC2, VPC, Security Groups)
- Familiarity with command-line interfaces
- Basic networking concepts (CIDR, subnets, routing)
- Understanding of SSH and public key authentication

## Project Structure

```
ec2-apache-webserver-terraform/
├── main.tf                 # Primary Terraform configuration
├── variables.tf            # Input variable definitions
├── outputs.tf             # Output value definitions
├── terraform.tfvars       # Variable values (create this file)
├── provider.tf            # AWS provider configuration
├── vpc.tf                 # VPC and networking resources (optional split)
├── security-groups.tf     # Security group definitions (optional split)
├── ec2.tf                 # EC2 instance configuration (optional split)
├── userdata.sh           # Apache installation script (if external)
├── .gitignore            # Git ignore patterns
├── README.md             # This documentation
└── examples/             # Example configurations
    └── production/       # Production environment example
```

## Installation

### Step 1: Clone the Repository

```bash
git clone https://github.com/GriffDevOps2025/ec2-apache-webserver-terraform.git
cd ec2-apache-webserver-terraform
```

### Step 2: Configure AWS Credentials

**Option A: Environment Variables**
```bash
export AWS_ACCESS_KEY_ID="your-access-key"
export AWS_SECRET_ACCESS_KEY="your-secret-key"
export AWS_DEFAULT_REGION="us-east-1"
```

**Option B: AWS CLI Configuration**
```bash
aws configure
# Enter your AWS Access Key ID, Secret Access Key, and default region
```

**Option C: AWS Profile**
```bash
export AWS_PROFILE="your-profile-name"
```

### Step 3: Create SSH Key Pair

```bash
# Generate new SSH key pair
ssh-keygen -t rsa -b 4096 -f ~/.ssh/aws-ec2-key -C "your-email@example.com"

# Verify key creation
ls -l ~/.ssh/aws-ec2-key*
```

### Step 4: Configure Variables

Create a `terraform.tfvars` file in the project root:

```hcl
# AWS Configuration
aws_region = "us-east-1"

# EC2 Configuration
instance_type = "t2.micro"
ami_id        = "ami-0c55b159cbfafe1f0"  # Amazon Linux 2 in us-east-1

# Network Configuration
vpc_cidr           = "10.0.0.0/16"
public_subnet_cidr = "10.0.1.0/24"

# Security Configuration
ssh_key_name   = "my-ec2-keypair"
allowed_ssh_ip = "YOUR.PUBLIC.IP.ADDRESS/32"  # Replace with your IP

# Tagging
project_name = "apache-webserver"
environment  = "development"

# Optional: Custom Apache configuration
enable_https = false
domain_name  = ""
```

### Step 5: Initialize Terraform

```bash
# Initialize Terraform and download providers
terraform init
```

## Configuration

### Essential Variables

| Variable | Description | Type | Default | Required |
|----------|-------------|------|---------|----------|
| `aws_region` | AWS region for deployment | string | `us-east-1` | No |
| `instance_type` | EC2 instance type | string | `t2.micro` | No |
| `ami_id` | Amazon Machine Image ID | string | - | Yes |
| `vpc_cidr` | VPC CIDR block | string | `10.0.0.0/16` | No |
| `public_subnet_cidr` | Public subnet CIDR | string | `10.0.1.0/24` | No |
| `ssh_key_name` | SSH key pair name | string | - | Yes |
| `allowed_ssh_ip` | IP allowed for SSH access | string | `0.0.0.0/0` | No |
| `project_name` | Project identifier for tagging | string | `apache-server` | No |
| `environment` | Environment name | string | `dev` | No |

### Finding the Right AMI

**Amazon Linux 2 (Recommended for this project):**
```bash
# Get latest Amazon Linux 2 AMI
aws ec2 describe-images \
  --owners amazon \
  --filters "Name=name,Values=amzn2-ami-hvm-*-x86_64-gp2" \
  --query 'sort_by(Images, &CreationDate)[-1].ImageId' \
  --output text
```

**Ubuntu 22.04 LTS:**
```bash
# Get latest Ubuntu 22.04 AMI
aws ec2 describe-images \
  --owners 099720109477 \
  --filters "Name=name,Values=ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*" \
  --query 'sort_by(Images, &CreationDate)[-1].ImageId' \
  --output text
```

### Security Group Rules

The default configuration includes:

**Inbound Rules:**
- Port 22 (SSH): Limited to `allowed_ssh_ip`
- Port 80 (HTTP): Open to `0.0.0.0/0` (all internet traffic)
- Port 443 (HTTPS): Open to `0.0.0.0/0` (if enabled)

**Outbound Rules:**
- All traffic: Allowed to `0.0.0.0/0`

## Usage

### Deploying the Infrastructure

**Step 1: Validate Configuration**
```bash
# Check syntax and configuration
terraform validate
```

**Step 2: Plan Deployment**
```bash
# Preview changes without applying
terraform plan

# Save plan for review
terraform plan -out=tfplan
```

**Step 3: Apply Configuration**
```bash
# Deploy infrastructure
terraform apply

# Or use saved plan
terraform apply tfplan
```

**Step 4: Access Server Information**
```bash
# Display all outputs
terraform output

# Get specific output
terraform output public_ip
terraform output instance_id
```

### Connecting to Your Server

**SSH Connection:**
```bash
# Connect using SSH key
ssh -i ~/.ssh/aws-ec2-key ec2-user@$(terraform output -raw public_ip)

# For Ubuntu AMI, use 'ubuntu' instead of 'ec2-user'
ssh -i ~/.ssh/aws-ec2-key ubuntu@$(terraform output -raw public_ip)
```

**Test Apache:**
```bash
# Open in browser or use curl
curl http://$(terraform output -raw public_ip)

# Expected response: Apache default page HTML
```

### Managing the Infrastructure

**Update Infrastructure:**
```bash
# Modify terraform.tfvars or *.tf files, then:
terraform plan
terraform apply
```

**Destroy Infrastructure:**
```bash
# Remove all resources (WARNING: This is permanent!)
terraform destroy

# Auto-approve without confirmation (use cautiously)
terraform destroy -auto-approve
```

**View Current State:**
```bash
# List all managed resources
terraform state list

# Show specific resource details
terraform state show aws_instance.webserver
```

**Refresh State:**
```bash
# Update state from actual infrastructure
terraform refresh
```

## Security Considerations

### Network Security

1. **Restrict SSH Access**: Always limit SSH access to your specific IP address
   ```hcl
   allowed_ssh_ip = "YOUR.IP.ADDRESS/32"  # Not 0.0.0.0/0
   ```

2. **Use Security Groups Effectively**: Only open necessary ports
   - SSH (22): Restricted to known IPs
   - HTTP (80): Public access for web traffic
   - HTTPS (443): Public access if SSL configured

3. **Implement Network ACLs**: Add subnet-level controls for defense in depth

### Access Control

1. **SSH Key Management**:
   - Never commit private keys to version control
   - Use strong passphrases for key protection
   - Rotate keys regularly
   - Store keys securely (use SSH agent or key manager)

2. **AWS IAM Best Practices**:
   - Use IAM roles instead of access keys when possible
   - Enable MFA on AWS accounts
   - Follow principle of least privilege
   - Audit IAM permissions regularly

3. **Secrets Management**:
   - Never hardcode credentials in Terraform files
   - Use AWS Secrets Manager or Parameter Store for sensitive data
   - Leverage Terraform's sensitive variables feature
   - Add `terraform.tfvars` to `.gitignore`

### Application Security

1. **Keep Apache Updated**:
   ```bash
   sudo yum update -y httpd  # Amazon Linux
   sudo apt update && sudo apt upgrade apache2 -y  # Ubuntu
   ```

2. **Configure Apache Security Headers**:
   ```apache
   # Add to /etc/httpd/conf/httpd.conf
   Header always set X-Frame-Options "SAMEORIGIN"
   Header always set X-Content-Type-Options "nosniff"
   Header always set X-XSS-Protection "1; mode=block"
   ```

3. **Enable HTTPS**:
   - Use AWS Certificate Manager (ACM) for SSL certificates
   - Configure Application Load Balancer for SSL termination
   - Use Let's Encrypt with Certbot for free certificates

4. **Web Application Firewall**:
   - Consider AWS WAF for additional protection
   - Implement rate limiting
   - Set up DDoS protection with AWS Shield

### Monitoring and Logging

1. **Enable CloudWatch Logging**:
   - EC2 instance metrics
   - Apache access and error logs
   - Security group traffic logs

2. **Set Up Alerts**:
   - CPU/Memory usage thresholds
   - Unusual traffic patterns
   - Failed SSH attempts

3. **Regular Security Audits**:
   - Review security group rules
   - Check for unnecessary open ports
   - Audit IAM permissions
   - Scan for vulnerabilities

## Customization

### Custom Apache Configuration

**Add Custom Index Page:**

Update user data in `main.tf`:
```bash
#!/bin/bash
yum update -y
yum install -y httpd
systemctl start httpd
systemctl enable httpd

cat > /var/www/html/index.html <<EOF
<!DOCTYPE html>
<html>
<head>
    <title>My Custom Apache Server</title>
</head>
<body>
    <h1>Welcome to My Web Server!</h1>
    <p>Deployed with Terraform on AWS</p>
</body>
</html>
EOF

systemctl restart httpd
```

### Installing Additional Software

```bash
#!/bin/bash
# Install Apache and PHP
yum update -y
yum install -y httpd php php-mysql

# Start services
systemctl start httpd
systemctl enable httpd

# Configure firewall
systemctl start firewalld
firewall-cmd --permanent --add-service=http
firewall-cmd --permanent --add-service=https
firewall-cmd --reload
```

### Multiple Environments

Create environment-specific variable files:

**dev.tfvars:**
```hcl
environment   = "development"
instance_type = "t2.micro"
```

**prod.tfvars:**
```hcl
environment   = "production"
instance_type = "t3.medium"
```

**Deploy specific environment:**
```bash
terraform apply -var-file="prod.tfvars"
```

### Adding Load Balancer

Extend the infrastructure with an Application Load Balancer:

```hcl
resource "aws_lb" "web" {
  name               = "${var.project_name}-alb"
  internal           = false
  load_balancer_type = "application"
  security_groups    = [aws_security_group.alb.id]
  subnets            = [aws_subnet.public.id, aws_subnet.public2.id]

  tags = {
    Name        = "${var.project_name}-alb"
    Environment = var.environment
  }
}
```

## Troubleshooting

### Common Issues and Solutions

**1. Permission Denied Errors**
```
Error: Error launching source instance: UnauthorizedOperation
```
**Solution**: Verify IAM permissions include `ec2:RunInstances` and related permissions

**2. SSH Connection Refused**
```
ssh: connect to host X.X.X.X port 22: Connection refused
```
**Solutions**:
- Verify security group allows SSH from your IP
- Check instance status is "running"
- Verify SSH service is running: `sudo systemctl status sshd`
- Ensure correct SSH key is used

**3. Apache Not Accessible**
```
curl: (7) Failed to connect to X.X.X.X port 80: Connection refused
```
**Solutions**:
- Verify Apache is running: `sudo systemctl status httpd`
- Check security group allows port 80
- Ensure user data script executed successfully
- Check logs: `sudo tail -f /var/log/httpd/error_log`

**4. Terraform State Lock**
```
Error: Error locking state: state already locked
```
**Solution**:
```bash
# Force unlock (use cautiously)
terraform force-unlock <LOCK_ID>
```

**5. AMI Not Found**
```
Error: Error launching instance: InvalidAMIID.NotFound
```
**Solution**: Use region-specific AMI IDs or update to latest AMI

**6. Insufficient Capacity**
```
Error: InsufficientInstanceCapacity
```
**Solution**: Try different instance type or availability zone

### Debug Commands

**Check Terraform Version:**
```bash
terraform version
```

**Detailed Error Output:**
```bash
terraform apply -debug
export TF_LOG=DEBUG
```

**Verify AWS Credentials:**
```bash
aws sts get-caller-identity
```

**Check EC2 Instance Status:**
```bash
aws ec2 describe-instances --instance-ids <INSTANCE_ID>
```

**View Instance Console Output:**
```bash
aws ec2 get-console-output --instance-id <INSTANCE_ID>
```

**Test Security Group Rules:**
```bash
aws ec2 describe-security-groups --group-ids <SG_ID>
```

## Cost Optimization

### AWS Free Tier Eligibility

- **EC2**: 750 hours/month of t2.micro instances (first 12 months)
- **EBS**: 30 GB of General Purpose (SSD) storage
- **Data Transfer**: 15 GB of bandwidth out per month

### Cost-Saving Strategies

1. **Use Appropriate Instance Types**:
   - Development: `t2.micro` or `t3.micro`
   - Production: `t3.small` or `t3.medium` (burstable)

2. **Implement Auto-Stop for Dev Environments**:
   ```bash
   # Stop instance when not in use
   aws ec2 stop-instances --instance-ids <INSTANCE_ID>
   
   # Start when needed
   aws ec2 start-instances --instance-ids <INSTANCE_ID>
   ```

3. **Use Reserved Instances**: Up to 75% savings for predictable workloads

4. **Enable Detailed Billing**: Monitor costs in AWS Cost Explorer

5. **Set Billing Alerts**: Get notified before costs exceed budget

6. **Clean Up Resources**: Always destroy unused infrastructure
   ```bash
   terraform destroy
   ```

### Estimated Monthly Costs

**t2.micro (Free Tier Eligible):**
- Instance: $0 (first 750 hours) or ~$8.50/month
- EBS Volume: $0 (first 30 GB) or ~$3/month
- Data Transfer: $0 (first 15 GB) or $0.09/GB
- **Total**: $0-$12/month

**t3.small (Production):**
- Instance: ~$15/month
- EBS Volume: ~$3/month
- Data Transfer: Varies
- **Total**: ~$18-$25/month

## Contributing

Contributions are welcome! Please follow these guidelines:

1. **Fork the Repository**: Create your own fork
2. **Create Feature Branch**: `git checkout -b feature/your-feature-name`
3. **Make Changes**: Follow Terraform best practices
4. **Test Thoroughly**: Validate with `terraform plan` and `terraform validate`
5. **Commit Changes**: Use clear, descriptive commit messages
6. **Push to Branch**: `git push origin feature/your-feature-name`
7. **Submit Pull Request**: Describe changes and testing performed

### Code Standards

- Use consistent indentation (2 spaces)
- Include comments for complex logic
- Follow Terraform naming conventions
- Update documentation for new features
- Add examples for new configurations

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Additional Resources

### Official Documentation

- [Terraform AWS Provider Documentation](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [AWS EC2 Documentation](https://docs.aws.amazon.com/ec2/)
- [Apache HTTP Server Documentation](https://httpd.apache.org/docs/)

### Learning Resources

- [Terraform Getting Started Guide](https://learn.hashicorp.com/terraform)
- [AWS Free Tier](https://aws.amazon.com/free/)
- [Apache Configuration Tutorial](https://httpd.apache.org/docs/2.4/configuring.html)

### Community and Support

- **GitHub Issues**: Report bugs or request features
- **Terraform Community Forum**: [discuss.hashicorp.com](https://discuss.hashicorp.com/)
- **AWS Forums**: [forums.aws.amazon.com](https://forums.aws.amazon.com/)

## Acknowledgments

- HashiCorp Terraform Team
- AWS Documentation Team
- Apache Software Foundation
- Open Source Community Contributors

---

**Project Maintained By**: [GriffDevOps2025](https://github.com/GriffDevOps2025)

**Last Updated**: October 2025

**Version**: 1.0.0
