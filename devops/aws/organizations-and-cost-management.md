# AWS Organizations, Cost Management & Backup

Multi-account governance, cost optimization, and centralized backup concepts for the AWS Solutions Architect – Associate (SAA-C03) exam.

---

## 1. Multi-Account Governance

### Governance Services Overview

| Service | Primary Purpose | Key Mechanism |
| --- | --- | --- |
| **AWS Organizations** | Central management, billing, and guardrails for multiple AWS accounts | OUs, Consolidated Billing, SCPs, RCPs |
| **AWS Control Tower** | Turnkey multi-account **Landing Zone** orchestration | Pre-packaged preventive, detective, and proactive guardrails |
| **AWS Resource Access Manager (RAM)** | Share AWS resources across accounts without duplicating infrastructure | VPC subnets, Transit Gateways, Route 53 Resolver rules, Aurora clones, License Manager |
| **AWS Config** | Continuous resource configuration recording, compliance evaluation, and remediation | Config Rules, Conformance Packs, SSM Automation remediation |
| **AWS License Manager** | Track and enforce BYOL software license limits across AWS and on-premises | License rules (Windows Server, SQL Server, Oracle on Dedicated Hosts) |

### AWS Organizations

Centrally manages and governs multiple AWS accounts under a single **Organization**:

- **Organizational Units (OUs)**: Logical tree hierarchy grouping accounts (e.g., `Prod`, `Dev`, `Security`) to apply policies at scale.
- **Consolidated Billing**: Combines usage across all member accounts onto a single bill—automatically pooling **volume pricing discounts** (e.g., S3/Data Transfer tiers) and sharing **Reserved Instances (RIs)** and **Savings Plans** discounts across accounts.

#### SCPs vs. RCPs

| Policy Type | Restricts | Purpose | Affects Management Account? |
| --- | --- | --- | --- |
| **Service Control Policy (SCP)** | **IAM principals** (users & roles) in member accounts | Defines maximum available permissions for identities | **No** |
| **Resource Control Policy (RCP)** | **Resources** in member accounts | Defines maximum available permissions for resources | **No** |

### AWS Control Tower

Orchestrates a multi-account **Landing Zone** built on **AWS Organizations**, **IAM Identity Center**, **CloudTrail**, and **AWS Config**, providing three types of pre-packaged guardrails:

| Guardrail Type | Enforcement | Backed By |
| --- | --- | --- |
| **Preventive** | Blocks disallowed actions before they happen | Service Control Policies (SCPs) |
| **Detective** | Detects non-compliant resources after deployment | AWS Config rules |
| **Proactive** | Scans resources before provisioning | CloudFormation hooks |

### AWS Resource Access Manager (AWS RAM)

Securely shares AWS resources across accounts or within an AWS Organization without duplicating infrastructure—including **VPC subnets** (VPC Sharing), **Transit Gateways**, **Route 53 Resolver rules**, **Aurora clones**, and **License Manager** configurations.

### AWS Config

Records resource configuration history, evaluates compliance via **Config Rules**, deploys bundled compliance templates across an Organization with **Conformance Packs**, and runs **automatic remediation** using **SSM Automation** documents.

### AWS License Manager

Tracks and enforces software license rules (e.g., BYOL Windows Server, SQL Server, Oracle on Dedicated Hosts) across AWS and on-premises environments to prevent license overages.

---

## 2. Cost Management & Optimization

### Cost Tools Comparison (Lifecycle Order)

| Tool | Lifecycle Stage | Primary Purpose | Key Capabilities |
| --- | --- | --- | --- |
| **AWS Pricing Calculator** | **Pre-Deployment Estimate** | Estimate monthly architecture costs *before* provisioning | Web-based cost modeling |
| **Cost Allocation Tags** | **Attribution Setup** | Break down costs by project, team, or environment | User-defined or AWS-generated tags; must be **activated in the Billing console** before appearing in Cost Explorer and CUR |
| **AWS Budgets** | **Monitoring & Alerting** | Track spend/usage thresholds and take automated actions | Custom cost, usage, RI, or Savings Plans budgets; triggers **SNS/email alerts** or **automated IAM/SCP/EC2 actions** on actual or forecasted spend |
| **AWS Cost Explorer** | **Interactive Analysis & Forecasting** | Visualize, filter, and forecast AWS spend | Up to **13 months** historical data, **12-month forecast**, plus Savings Plans/RI purchase recommendations |
| **AWS Cost and Usage Report (CUR) / Data Exports** | **Deep Granular Analytics** | Most granular billing dataset for custom BI/SQL queries | Hourly/daily line items with resource IDs and tags delivered to **Amazon S3** for **Athena** or **QuickSight** |
| **AWS Compute Optimizer** | **Rightsizing Optimization** | Eliminate over-provisioning using ML | Analyzes CloudWatch metrics to recommend optimal instance types/sizes for **EC2**, **EBS**, **Lambda**, and **ECS on Fargate** |

### Savings Plans

Flexible **1- or 3-year** commitment (`$/hour`) offering up to **~72% discount**:

| Savings Plan Type | Covered Services | Flexibility | Discount Level |
| --- | --- | --- | --- |
| **Compute Savings Plans** | **EC2** (any Region, family, OS), **AWS Fargate**, **AWS Lambda** | Highest | High |
| **EC2 Instance Savings Plans** | Specific **EC2 instance family** in **one Region** | Lower (locked to family & Region) | **Deepest** |
| **SageMaker Savings Plans** | **Amazon SageMaker** instance usage | SageMaker workloads | High |

---

## 3. AWS Backup

Centralized, policy-based backup service automating data protection across AWS services and hybrid environments.

- **Supported Services**: Amazon EBS, EFS, FSx, RDS, Aurora, DynamoDB, S3, EC2 instances, Redshift, DocumentDB, Neptune, and Storage Gateway volumes.

### Core Features

- **Backup Plans & Vaults**: Schedule frequency, lifecycle transitions (warm → cold storage), and retention rules centrally.
- **Cross-Region & Cross-Account Copy**: Automatically copy backups to another Region or isolated security account for disaster recovery and ransomware protection.
- **AWS Backup Vault Lock**: Enforces **WORM** (Write-Once-Read-Many) immutability so backups cannot be deleted early—even by the **root user** in Compliance mode.
