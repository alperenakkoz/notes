# AWS Trusted Advisor

**AWS Trusted Advisor** inspects your AWS environment and provides real-time best-practice recommendations to optimize costs, security, reliability, and performance.

## Evaluation Categories

1. **Cost Optimization**: Identifies idle or underutilized resources (e.g., low-utilization EC2/RDS instances, unassociated Elastic IPs, unused EBS volumes).
2. **Security**: Flags security misconfigurations (e.g., open security group ports, public S3 buckets, missing MFA on the root account, overly permissive IAM policies).
3. **Fault Tolerance**: Checks high-availability and backup configurations (e.g., Multi-AZ RDS, EBS snapshots, Auto Scaling Group health).
4. **Performance**: Recommends right-sizing and configuration improvements for compute, storage, and networking.
5. **Service Quotas (Limits)**: Alerts when resource usage approaches AWS service limits (e.g., > 80% of quota).
6. **Operational Excellence**: Highlights operational best practices for monitoring, resilience, and governance.

---

## Status Indicators (Traffic Light System)

* **Green**: Compliant with best practices; no action needed.
* **Yellow** *(Investigation Recommended)*: Potential optimization or configuration improvement identified.
* **Red** *(Action Recommended)*: Critical issue requiring prompt remediation (e.g., exposed security groups or missing root MFA).

> **Info:** Core security and service-limit checks are available on **Basic** and **Developer** Support plans. Access to the full set of checks and the **AWS Support / Trusted Advisor API** requires **Business**, **Enterprise On-Ramp**, or **Enterprise Support**.

Source: [AWS Trusted Advisor Documentation](https://docs.aws.amazon.com/awssupport/latest/user/trusted-advisor.html)
