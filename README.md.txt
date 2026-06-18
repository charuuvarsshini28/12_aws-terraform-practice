# Terraform AWS VPC Infrastructure Automation

## Project Overview

This project demonstrates Infrastructure as Code (IaC) using Terraform to provision a complete AWS networking environment.

The entire infrastructure was created automatically using Terraform and removed using Terraform Destroy.

## Architecture Components

* Custom VPC
* Public Subnet
* Private Subnet
* Internet Gateway
* NAT Gateway
* Elastic IP
* Public Route Table
* Private Route Table
* Route Table Associations
* Security Groups
* Public EC2 Instance
* Private EC2 Instance

## Environment

* AWS Region: eu-west-2 (London)
* Terraform Version: 1.12.2
* Instance Type: t3.micro
* OS: Ubuntu
* Authentication: IAM Role attached to Terraform Server

---

## Prerequisites

### Create Terraform Server

* Launch Ubuntu EC2 Instance
* Name: Terraform
* Create Key Pair (.ppk)
* Create IAM Role: terra-role
* Attach role to EC2 Instance

### Connect Using PuTTY

Install Terraform:

```bash
sudo apt update

wget https://releases.hashicorp.com/terraform/1.12.2/terraform_1.12.2_linux_amd64.zip

sudo apt install unzip -y

unzip terraform_1.12.2_linux_amd64.zip

sudo mv terraform /usr/local/bin/

terraform version
```

---

## Terraform Deployment

Create file:

```bash
vi main.tf
```

Paste Terraform configuration.

Initialize Terraform:

```bash
terraform init
```

Validate:

```bash
terraform validate
```

Preview Changes:

```bash
terraform plan
```

Deploy Infrastructure:

```bash
terraform apply
```

Type:

```text
yes
```

Terraform automatically creates:

* VPC
* Public Subnet
* Private Subnet
* Internet Gateway
* NAT Gateway
* Route Tables
* Security Groups
* Public EC2
* Private EC2

---

## Verification

### Public Server

Connect to Public EC2 and verify internet access:

```bash
ping google.com
```

Successful responses received.

### Private Server

Copied PEM key to Public Server.

Connected to Private EC2 through Public EC2.

Verified internet connectivity:

```bash
ping google.com
```

Successful responses received through NAT Gateway.

---

## Cleanup

Destroy all resources:

```bash
terraform destroy --auto-approve
```

All AWS resources removed successfully.

---

## Key Terraform Concepts Practiced

* Infrastructure as Code (IaC)
* Terraform Providers
* Resource Dependencies
* AWS VPC Creation
* Public & Private Networking
* Internet Gateway
* NAT Gateway
* Route Tables
* Security Groups
* EC2 Provisioning
* Terraform State Management
* Terraform Destroy

---

## Outcome

Successfully automated deployment and deletion of a complete AWS VPC environment using Terraform, reducing manual configuration effort and improving infrastructure consistency.
g