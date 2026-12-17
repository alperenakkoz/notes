# AWS Security, Identity & Compliance Services

Overview of key security services tested on the AWS Solutions Architect – Associate (SAA-C03) exam (see also [AWS IAM](aws-iam/README.md) and [Secret Management](secret-management.md)).

---

## 1. Edge & Network Protection

### Service Comparison

| Service | Layer / Scope | Primary Protection | Supported Services / Targets | Pricing / Notes |
| --- | --- | --- | --- | --- |
| **AWS WAF** | Layer 7 (HTTP/HTTPS) | Web ACLs: SQLi, XSS, geo-blocking, IP match, rate-based rules (HTTP floods) | CloudFront, ALB, API Gateway (REST APIs), AppSync, Cognito User Pools, AWS Verified Access | Does **not** attach directly to HTTP APIs or NLBs (put CloudFront in front) |
| **AWS Shield Standard** | Layer 3 & Layer 4 | Common network/transport DDoS attacks (e.g., SYN/UDP floods) | All AWS customers | **Free**, enabled automatically |
| **AWS Shield Advanced** | Layer 3, 4 & 7 | Enhanced DDoS protection, **24/7 AWS Shield Response Team (SRT)**, **DDoS cost protection** against scaling charges | EC2, ELB, CloudFront, Global Accelerator, Route 53 | **\$3,000/month** + 1-year commitment |
| **AWS Firewall Manager** | Organization-wide | Central configuration and enforcement of firewall policies across accounts in **AWS Organizations** | AWS WAF, AWS Shield Advanced, VPC Security Groups, AWS Network Firewall, Route 53 Resolver DNS Firewall | Multi-account governance |

### AWS WAF (Web Application Firewall)

Layer 7 firewall that filters malicious HTTP/HTTPS traffic using **Web ACLs** (SQL injection, XSS, geo-blocking, IP match, and **rate-based rules** to mitigate HTTP floods).

- **Supported Integrations**: **Amazon CloudFront**, **Application Load Balancer (ALB)**, **Amazon API Gateway (REST APIs)**, **AWS AppSync**, **Amazon Cognito User Pools**, and **AWS Verified Access**.

> **Note:** AWS WAF does **not** attach directly to API Gateway HTTP APIs or Network Load Balancers (NLBs)—place **Amazon CloudFront** in front for WAF protection.

### AWS Shield

Managed **DDoS** protection service available in two tiers:

- **AWS Shield Standard** *(Free, automatic)*: Protects all AWS customers against common Layer 3 and Layer 4 network/transport DDoS attacks (e.g., SYN/UDP floods).
- **AWS Shield Advanced** *(Paid, \$3,000/month + 1-year commitment)*: Enhanced L3/L4/L7 protection for EC2, ELB, CloudFront, Global Accelerator, and Route 53, with **24/7 AWS Shield Response Team (SRT)** access and **DDoS cost protection** against scaling charges during an attack.

### AWS Firewall Manager

Centrally configures and enforces **AWS WAF**, **AWS Shield Advanced**, **VPC Security Groups**, **AWS Network Firewall**, and **Route 53 Resolver DNS Firewall** rules across all accounts in **AWS Organizations**.

---

## 2. Threat Detection, Vulnerability Scanning & Data Discovery

```text
  Detection & Discovery                        Aggregation & Investigation
┌─────────────────────────┐                  ┌─────────────────────────────┐
│ Amazon GuardDuty        │──┐               │ AWS Security Hub            │
│ (Threat detection)      │  │               │ (Central CSPM & compliance) │
├─────────────────────────┤  ├──► Findings ─►├─────────────────────────────┤
│ Amazon Inspector        │──┤               │ Amazon Detective            │
│ (CVE / network scanning)│  │               │ (Root-cause visualization)  │
├─────────────────────────┤  │               └─────────────────────────────┘
│ Amazon Macie            │──┘
│ (S3 sensitive data/PII) │
└─────────────────────────┘
```

| Service | Primary Role | What It Detects / Does | Data Sources / Scope |
| --- | --- | --- | --- |
| **Amazon GuardDuty** | **Threat Detection** | Continuous intelligent threat detection using ML + threat intelligence | CloudTrail logs, VPC Flow Logs, DNS Logs, EKS Audit Logs, S3 Data Events, RDS login activity, Lambda, EC2 runtime |
| **Amazon Inspector** | **Vulnerability Scanning** | Automated scanning for **CVEs** and unintended network exposure | Amazon EC2 (via SSM Agent or agentless), Amazon ECR container images, AWS Lambda functions |
| **Amazon Macie** | **Sensitive Data Discovery** | Discovers and classifies **PII, credentials, and financial data** using ML | Amazon S3 buckets |
| **AWS Security Hub** | **Central CSPM Dashboard** | Aggregates security findings and runs automated compliance checks (**CIS, PCI-DSS, AWS FSBP**) | GuardDuty, Inspector, Macie, Firewall Manager, IAM Access Analyzer, and partner tools |
| **Amazon Detective** | **Root-Cause Investigation** | Analyzes and visualizes security findings to investigate **root cause** | GuardDuty, CloudTrail, VPC Flow Logs, Security Hub |

---

## 3. Certificates & Hardware Encryption

### AWS Certificate Manager (ACM)

Provisions, manages, and deploys public and private **SSL/TLS certificates**:

- **Public Certificates**: Free for use on integrated AWS services (**CloudFront**, **ALB**, **NLB**, **API Gateway**); automatically renewed when validated via DNS (Route 53).
- **Region Scope**: Regional service—issue certificates in the same Region as your ALB/API Gateway, or in **`us-east-1`** for CloudFront distributions.
- **AWS Private Certificate Authority (Private CA)**: Paid service for issuing internal private certificates for enterprise workloads.

### AWS CloudHSM vs. AWS KMS

| Feature | AWS CloudHSM | AWS KMS |
| --- | --- | --- |
| **Tenancy** | **Single-tenant** dedicated HSM appliances in your VPC | **Multi-tenant** managed service |
| **Key Management Control** | Managed by you (full control over key generation & management) | Managed by AWS with IAM/Key Policies |
| **Compliance Standard** | **FIPS 140-3 Level 3** validated | Standard AWS compliance |
| **When to Choose** | Strict compliance requirements mandating dedicated single-tenant hardware | Default choice for almost all AWS encryption workloads |

---

## 4. Application Authentication & Compliance

### Amazon Cognito

Managed identity service for **web and mobile applications** (millions of external end users, as opposed to workforce users in **IAM Identity Center**):

| Component | Purpose | Issued Credentials / Tokens | Primary Integrations |
| --- | --- | --- | --- |
| **Cognito User Pools** | User directory for sign-up, sign-in, MFA, password recovery, and social/SAML/OIDC federation | **JWT tokens** | API Gateway, Application Load Balancer (ALB) |
| **Cognito Identity Pools (Federated Identities)** | Exchanges Cognito User Pool JWTs or social login tokens (Google, Apple, Facebook) for AWS access | **Temporary AWS IAM credentials via STS** | Direct client access to AWS services (e.g., S3, DynamoDB) |

### AWS Artifact

Self-service portal providing on-demand access to:

- **AWS Security & Compliance Reports**: SOC 1/2/3, ISO 27001, PCI-DSS.
- **Online Agreements**: Business Associate Agreements (**BAA**) for HIPAA and other compliance agreements.
