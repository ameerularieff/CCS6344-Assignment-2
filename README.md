# CCS6344 – Assignment 2  
## Secure Migration of a Traditional Application to AWS

This repository contains the Infrastructure as Code (IaC) templates and DevSecOps configuration used to securely migrate a traditional web application to the AWS cloud as part of **CCS6344 Assignment 2**.

The solution demonstrates the migration of an application into a secure, multi-tier AWS architecture using Infrastructure as Code (CloudFormation), following cloud security best practices such as network segmentation, least-privilege IAM, encryption at rest and in transit, monitoring, logging, and web application protection.

A simple DevSecOps pipeline is also implemented to validate infrastructure security configurations automatically.

## 📁 Repository Structure

```text
DBCS_A2_IAC/
├── 01-network.yml          # VPC, public & private subnets, routing
├── 02-security-groups.yml  # Security groups for ALB, App, and RDS
├── 03-rds-mysql.yml        # Encrypted RDS MySQL (Multi-AZ)
├── 04-app-alb.yml          # Application tier, ALB, EC2, IAM role
├── 05-s3-secure.yml        # Secure S3 bucket with encryption & public access block
├── 06-waf.yml              # AWS WAFv2 Web ACL with managed rules
├── buildspec.yml           # DevSecOps pipeline (cfn-lint security checks)
└── README.md
