# AWS

## Core Concepts

### AWS Global Infrastructure

- **AWS Region**: Physical geographic area containing **3 or more** isolated Availability Zones connected by low-latency private fiber. Choose Regions based on **compliance/data residency**, **proximity/latency**, **service availability**, and **pricing**.
- **Availability Zone (AZ)**: One or more discrete data centers with redundant power, networking, and connectivity inside a Region—isolated from other AZs to protect against local failures.
- **Edge Locations & Regional Edge Caches**: Global Points of Presence (PoPs) used by **CloudFront**, **Route 53**, **WAF**, **Shield**, and **Global Accelerator** to serve users with minimal latency.
- **AWS Local Zones & Wavelength**: Extend AWS compute/storage into metropolitan areas (Local Zones) or telecom 5G networks (Wavelength) for single-digit millisecond latency.

### AWS Shared Responsibility Model

Reference: [AWS Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)

- **AWS ("Security *of* the Cloud")**: Physical data centers, hardware, hypervisor, host OS, virtualization layer, and global network infrastructure.
- **Customer ("Security *in* the Cloud")**: Customer data, IAM/access control, encryption configuration, network/firewall rules (Security Groups, NACLs), and—for IaaS like **Amazon EC2**—guest OS patching, software updates, and host firewalls.
- **Shifts by Service Type**: On **managed services** (RDS, ElastiCache), AWS also patches the OS and database engine; on **abstract/serverless services** (S3, DynamoDB, Lambda), the customer focuses purely on data classification, IAM permissions, and encryption settings.

<figure><img src="../../.gitbook/assets/7a404923-5572-409c-b30e-6d44706bcd89.aab7071e889e7cc27c172ba1ff4fd8a97cdbb6bf.jpg" alt="AWS Shared Responsibility Model"><figcaption></figcaption></figure>

### AWS Well-Architected Framework (6 Pillars)

Reference: [The 6 Pillars of the AWS Well-Architected Framework](https://aws.amazon.com/blogs/apn/the-6-pillars-of-the-aws-well-architected-framework/) (detailed breakdown in [Disaster Recovery & Well-Architected](disaster-recovery-and-well-architected.md))

1. **Operational Excellence** — Operations as code, observability, frequent reversible changes.
2. **Security** — Least privilege, defense in depth, encryption at rest and in transit.
3. **Reliability** — Multi-AZ/Multi-Region resilience, automated recovery, DR planning.
4. **Performance Efficiency** — Managed/serverless services, right-sizing, global edge delivery.
5. **Cost Optimization** — Consumption models, lifecycle tiering, Savings Plans/RIs/Spot.
6. **Sustainability** — High utilization, Graviton processors, serverless compute.

## Accessing AWS Services

[How can you access AWS services?](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/accessing-aws-services.html)

- **AWS Management Console** — Browser-based GUI (protected with password + MFA or IAM Identity Center).
- **AWS Command Line Interface (AWS CLI)** — Terminal-based automation and management (authenticated via temporary credentials/SSO or access keys).
- **Software Development Kits (SDKs)** — Programmatic access from application code (use IAM Roles on EC2/ECS/Lambda instead of hardcoded keys).
