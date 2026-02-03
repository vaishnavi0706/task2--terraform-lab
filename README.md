# AWS EC2 Provisioning with Terraform

##  Objective

The objective of this project is to learn AWS core concepts and practice both:
- Manual EC2 instance creation using the AWS Management Console
- Automated EC2 provisioning using Terraform (Infrastructure as Code)

##  AWS Core Concepts

Before creating any resources, I studied the following AWS concepts:

###  Region & Availability Zone
A **Region** is a physical AWS location (e.g., `us-east-1`).  
Each region has multiple **Availability Zones (AZs)** for high availability.

---

###  VPC (Virtual Private Cloud)
A VPC is a logically isolated network in AWS where I launch my resources.  
It allows me to define IP ranges, subnets, routing, and gateways.

---

###  Subnet
A **Subnet** is a sub-part of a VPC.

• **Public Subnet**  
A subnet that has a route to the Internet Gateway.  
Resources in a public subnet can access the internet.

• **Private Subnet** 
A subnet without direct internet access.  
Used for backend servers or databases.

---

### 🔹 AMI (Amazon Machine Image)
An AMI is a template with the OS and basic software.  
I used **Amazon Linux 2 AMI** to launch my EC2 instance.

---

### 🔹 EC2 (Elastic Compute Cloud)
EC2 provides virtual servers in the cloud.  
I launched a `t3.micro` instance (Free Tier eligible).

---

### 🔹 Security Group
A Security Group is a virtual firewall.  
I allowed:
• SSH – Port 22  
• HTTP – Port 80  

---

### 🔹 Key Pair
A Key Pair is used to securely connect to an EC2 instance using SSH.

---

### 🔹 IAM (Identity and Access Management)
IAM controls access to AWS resources.  

---
##  Part 1: Launch EC2 Manually (AWS Console)
## Part 2: Provision EC2 Using Terraform

### Tools Used
• Terraform  
• AWS CLI  

---

## 📁 Repository Structure

```text
Task2-Terraform/
├── main.tf
├── provider.tf
├── README.md
├── screenshot/

