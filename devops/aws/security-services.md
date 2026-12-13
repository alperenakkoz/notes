# AWS Security, Identity & Compliance Services

Overview of key security services tested on the AWS Solutions Architect – Associate (SAA-C03) exam (see also [AWS IAM](aws-iam/README.md) and [Secret Management](secret-management.md)).

---

## Edge & Network Protection

### AWS WAF (Web Application Firewall)

Layer 7 firewall that filters malicious HTTP/HTTPS traffic using **Web ACLs** (SQL injection, XSS, geo-blocking, IP match, and **rate-based rules** to mitigate HTTP floods).

* **Supported Integrations**: **Amazon CloudFront**, **Application Load Balancer (ALB)**, **Amazon API Gateway (REST APIs)**, **AWS AppSync**, **Amazon Cognito User Pools**, and **AWS Verified Access**. *(Does not attach directly to HTTP APIs or NLBs—place CloudFront in front for WAF protection.)*

### AWS Shield

Managed **DDoS** protection service:

* **AWS Shield Standard** *(Free, automatic)*: Protects all AWS customers against common Layer 3 and Layer 4 network/transport DDoS attacks (e.g., SYN/UDP floods).
* **AWS Shield Advanced** *(Paid, \$3,000/month + 1-year commitment)*: Enhanced L3/L4/L7 protection for EC2, ELB, CloudFront, Global Accelerator, and Route 53, with **24/7 AWS Shield Response Team (SRT)** access and **DDoS cost protection** against scaling charges during an attack.

### AWS Firewall Manager

Centrally configures and enforces **AWS WAF**, **AWS Shield Advanced**, **VPC Security Groups**, **AWS Network Firewall**, and **Route 53 Resolver DNS Firewall** rules across all accounts in **AWS Organizations**.

---

## Certificates & Encryption

### AWS Certificate Manager (ACM)

Provisions, manages, and deploys public and private **SSL/TLS certificates**:

* **Public Certificates**: Free for use on integrated AWS services (**CloudFront**, **ALB**, **NLB**, **API Gateway**); automatically renewed when validated via DNS (Route 53).
* **Region Scope**: Regional service—issue certificates in the same Region as your ALB/API Gateway, or in **`us-east-1`** for CloudFront distributions.
* **Private CA (AWS Private Certificate Authority)**: Paid service for issuing internal private certificates for enterprise workloads.

### AWS CloudHSM

Dedicated, single-tenant **Hardware Security Module (HSM)** appliances in your VPC managed by you (FIPS 140-3 Level 3 validated). Use when compliance strictly requires single-tenant hardware control over key generation and management instead of multi-tenant **AWS KMS**.

---

## Threat Detection, Vulnerability & Data Discovery

| Service | Purpose | Data Sources / Scope |
| --- | --- | --- |
| **Amazon GuardDuty** | Intelligent continuous **threat detection** (ML + threat intelligence) | CloudTrail logs, VPC Flow Logs, DNS Logs, EKS Audit Logs, S3 Data Events, RDS login activity, Lambda, EC2 runtime |
| **Amazon Inspector** | Automated **vulnerability scanning** (CVEs & unintended network exposure) | Amazon EC2 (via SSM Agent or agentless), Amazon ECR container images, AWS Lambda functions |
| **Amazon Macie** | Discovers and classifies **sensitive data (PII, credentials, financial data)** using ML | Amazon S3 buckets |
| **Amazon Detective** | Analyzes and visualizes security findings to investigate **root cause** | GuardDuty, CloudTrail, VPC Flow Logs, Security Hub |
| **AWS Security Hub** | Central **CSPM** dashboard aggregating findings and running compliance checks (CIS, PCI-DSS, AWS FSBP) | Aggregates GuardDuty, Inspector, Macie, Firewall Manager, IAM Access Analyzer, and partner tools |

---

## Authentication & Compliance

### Amazon Cognito

Managed identity service for **web and mobile applications** (millions of external end users, rather than workforce users in IAM Identity Center):

* **Cognito User Pools**: User directory for sign-up, sign-in, MFA, password recovery, and social/SAML/OIDC federation; issues **JWT tokens** (integrates directly with API Gateway and ALB).
* **Cognito Identity Pools (Federated Identities)**: Exchanges Cognito User Pool JWTs or social login tokens (Google, Apple, Facebook) for **temporary AWS IAM credentials via STS** so mobile/web clients can directly access S3 or DynamoDB.

### AWS Artifact

Self-service portal providing on-demand access to AWS **security and compliance reports** (SOC 1/2/3, ISO 27001, PCI-DSS) and online **agreements** (such as Business Associate Agreements / BAA for HIPAA).
