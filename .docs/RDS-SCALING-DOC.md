# 📘 Scalable RDS Deployment with Read Replicas – CloudFormation Template

This repository will contain the infrastructure-as-code (IaC) definition for deploying a scalable **Amazon RDS database instance** with **5 Read Replicas** distributed across multiple **Availability Zones (AZs)**.

---

## 📋 Overview

This CloudFormation template will provision:
1. A **primary Amazon RDS instance** (e.g., MySQL or PostgreSQL).
2. **Five Read Replicas**, each configured in a different AZ where possible.
3. Security and networking resources (VPC, subnets, security groups) to support cross-AZ deployment.

This setup is ideal for **read-intensive applications** and supports **high availability**, **load distribution**, and **fault tolerance**.

---

## 🛠️ Architecture & Resources

### 1. **Amazon RDS**
- **Primary DB Instance** (MySQL/PostgreSQL)
- **5 Read Replicas** in separate subnets (AZ-aware)

### 2. **VPC & Networking**
- **VPC** with:
  - Multiple private subnets across at least 2-3 AZs
  - Internet Gateway (if needed for updates or initial access)
- **DB Subnet Group**
  - For placing the DB and replicas in multiple AZs
- **Security Group**
  - Allows internal traffic between instances and application layer

### 3. **IAM Role (optional)**
- If monitoring, logging, or enhanced features are enabled (like exporting logs to CloudWatch)

---

## 🧬 Database Deployment Logic

1. **Primary RDS Instance**
   - Deployed in a selected subnet within a VPC.
   - Configured with automatic backups, encryption, and appropriate instance class.

2. **Read Replicas**
   - Created using the `AWS::RDS::DBInstance` resource with the `SourceDBInstanceIdentifier` pointing to the primary.
   - Distributed across multiple subnets/AZs (if enough AZs are available in the region).

3. **Networking**
   - All RDS instances live in **private subnets** for security.
   - Application layer must be in the same VPC or connected via VPC peering/VPN.

---

## ✅ To-Do: Define CloudFormation Template

The following resources will be defined in the CloudFormation file (`rds-scalable.yaml`):

- [ ] **AWS::EC2::VPC**
  - Defines the virtual network

- [ ] **AWS::EC2::Subnet**
  - At least 3 subnets across multiple AZs

- [ ] **AWS::EC2::SecurityGroup**
  - Allows traffic from app tier or bastion host

- [ ] **AWS::RDS::DBSubnetGroup**
  - Required for multi-AZ and private subnet deployments

- [ ] **AWS::RDS::DBInstance**
  - Primary DB instance

- [ ] **AWS::RDS::DBInstance** *(x5 for replicas)*
  - Each with `SourceDBInstanceIdentifier` referencing the primary

---

## 🗂️ File Structure (Planned)

