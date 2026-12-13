# AWS Organizations, Cost Management & Backup

Multi-account governance, cost optimization, and centralized backup concepts for the AWS Solutions Architect – Associate (SAA-C03) exam.

---

## Multi-Account Governance

### AWS Organizations

Centrally manages and governs multiple AWS accounts under a single **Organization**:

* **Organizational Units (OUs)**: Logical tree hierarchy grouping accounts (e.g., `Prod`, `Dev`, `Security`) to apply policies at scale.
* **Consolidated Billing**: Combines usage across all member accounts onto a single bill—automatically pooling **volume pricing discounts** (e.g., S3/Data Transfer tiers) and sharing **Reserved Instances (RIs)** and **Savings Plans** discounts across accounts.
* **Service Control Policies (SCPs)** & **Resource Control Policies (RCPs)**: Organization-level guardrails defining maximum available permissions for IAM principals (SCPs) and resources (RCPs) in member accounts (do **not** restrict the management account).

### AWS Control Tower

Orchestrates a multi-account **Landing Zone** built on AWS Organizations, IAM Identity Center, CloudTrail, and AWS Config—providing pre-packaged **preventive** (SCPs), **detective** (AWS Config), and **proactive** (CloudFormation hooks) guardrails.

### AWS Resource Access Manager (AWS RAM)

Securely shares AWS resources across accounts or within an AWS Organization without duplicating infrastructure—including **VPC subnets** (VPC Sharing), **Transit Gateways**, **Route 53 Resolver rules**, **Aurora clones**, and **License Manager** configurations.

### AWS Config & AWS License Manager

* **AWS Config**: Records resource configuration history, evaluates compliance via **Config Rules**, deploys bundled compliance templates across an Organization with **Conformance Packs**, and runs **automatic remediation** using **SSM Automation** documents.
* **AWS License Manager**: Tracks and enforces software license rules (e.g., BYOL Windows Server, SQL Server, Oracle on Dedicated Hosts) across AWS and on-premises environments to prevent license overages.

---

## Cost Management & Optimization

* **Cost Allocation Tags**: User-defined or AWS-generated tags that must be **activated in the Billing console** before appearing as cost breakdown dimensions in Cost Explorer and CUR.
* **AWS Pricing Calculator**: Web tool to estimate monthly architecture costs *before* provisioning resources.
* **AWS Budgets**: Sets custom cost, usage, Reserved Instance, or Savings Plans budgets and triggers **SNS/email alerts** or **automated IAM/SCP/EC2 actions** when actual or forecasted spend crosses thresholds.
* **AWS Cost Explorer**: Interactive UI/API to visualize, filter, and analyze historical AWS spend (up to 13 months) and **forecast** the next 12 months, plus Savings Plans/RI purchase recommendations.
* **AWS Cost and Usage Report (CUR) / Data Exports**: Most granular billing dataset delivered to **Amazon S3** (hourly/daily line items with resource IDs and tags) for analysis in Athena or QuickSight.
* **AWS Compute Optimizer**: Uses ML to analyze CloudWatch metrics and recommend optimal instance types/sizes for **EC2**, **EBS**, **Lambda**, and **ECS on Fargate** to eliminate over-provisioning.
* **Savings Plans**: Flexible 1- or 3-year commit (`$/hour`) offering up to ~72% discount:
  * **Compute Savings Plans**: Automatically apply across EC2 (any Region/family/OS), **AWS Fargate**, and **AWS Lambda**.
  * **EC2 Instance Savings Plans**: Deepest discount, locked to a specific EC2 instance family in one Region.
  * **SageMaker Savings Plans**: Applies across SageMaker instance usage.

---

## AWS Backup

Centralized, policy-based backup service automating data protection across AWS services and hybrid environments.

* **Supported Services**: Amazon EBS, EFS, FSx, RDS, Aurora, DynamoDB, S3, EC2 instances, Redshift, DocumentDB, Neptune, and Storage Gateway volumes.
* **Core Features**:
  * **Backup Plans & Vaults**: Schedule frequency, lifecycle transitions (warm -> cold storage), and retention rules centrally.
  * **Cross-Region & Cross-Account Copy**: Automatically copy backups to another Region or isolated security account for disaster recovery and ransomware protection.
  * **AWS Backup Vault Lock**: Enforces **WORM** (Write-Once-Read-Many) immutability so backups cannot be deleted early—even by the root user in Compliance mode.
