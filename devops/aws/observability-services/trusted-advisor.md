# AWS Trusted Advisor

**AWS Trusted Advisor** inspects your AWS environment and provides real-time best-practice recommendations to optimize costs, security, reliability, and performance.

Source: [AWS Trusted Advisor Documentation](https://docs.aws.amazon.com/awssupport/latest/user/trusted-advisor.html)

---

## The 6 Evaluation Categories

| Category | Focus Area | Example Checks |
| --- | --- | --- |
| **1. Cost Optimization** | Idle or underutilized resources | Low-utilization EC2/RDS instances, unassociated Elastic IPs, unused EBS volumes |
| **2. Security** | Security misconfigurations | Open security group ports, public S3 buckets, missing MFA on root account, overly permissive IAM policies |
| **3. Fault Tolerance** | High-availability & backup configurations | Multi-AZ RDS, EBS snapshots, Auto Scaling Group health |
| **4. Performance** | Right-sizing & efficiency | Compute, storage, and networking configuration improvements |
| **5. Service Quotas (Limits)** | Approaching AWS service limits | Alerts when resource usage exceeds **> 80%** of quota |
| **6. Operational Excellence** | Operational maturity | Best practices for monitoring, resilience, and governance |

---

## Status Indicators (Traffic Light System)

| Status | Meaning |
| --- | --- |
| **Green** | Compliant with best practices; no action needed |
| **Yellow** *(Investigation Recommended)* | Potential optimization or configuration improvement identified |
| **Red** *(Action Recommended)* | Critical issue requiring prompt remediation (e.g., exposed security groups or missing root MFA) |

---

## Support Plan Requirements

| Support Plan Tier | Trusted Advisor Checks Available | AWS Support / Trusted Advisor API |
| --- | --- | --- |
| **Basic & Developer Support** | Core **Security** and **Service Quotas (Limits)** checks only | Not included |
| **Business, Enterprise On-Ramp & Enterprise Support** | **Full set** of checks across all 6 categories | Included |

> **Note:** Upgrading to at least **Business Support** is required to unlock full Trusted Advisor checks and programmatic access via the AWS Support / Trusted Advisor API.
