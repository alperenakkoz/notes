# AWS

**Amazon Web Services (AWS)** is a global cloud platform offering on-demand compute, storage, databases, networking, security, and managed services on a pay-as-you-go model.

---

## AWS Global Infrastructure

AWS organizes its physical infrastructure in layers—from **core cloud regions** down to **edge compute extensions** and **global content-delivery PoPs** closest to end users.

```text
Core Cloud:         AWS Region ──► Availability Zone (AZ)
Edge/Hybrid Ext.:   AWS Region ──► Local Zone (Metro) / Wavelength (5G) / Outposts (On-Prem)
Content Delivery:   Origin (Region) ──► Regional Edge Cache ──► Edge Location (PoP) ──► End User
```

### 1. Core Cloud Infrastructure

- **AWS Region**: A physical geographic area (e.g., `us-east-1`, `eu-central-1`) containing **3 or more** isolated Availability Zones connected by low-latency, high-throughput private fiber.
  - **How to choose a Region**: **Compliance & data residency** (legal requirements), **proximity/latency** to users, **service availability** (not every service launches in all Regions simultaneously), and **pricing** (varies by Region).
- **Availability Zone (AZ)**: One or more discrete data centers inside a Region, each with independent power, cooling, and networking. AZs are physically separated (typically miles apart) to isolate failures while remaining close enough for synchronous, low-latency replication.

### 2. Edge & Hybrid Compute Extensions

These extend a parent AWS Region's VPC and services closer to users or into customer facilities:

- **AWS Local Zones**: Places AWS compute, storage, and database services directly inside **major metropolitan areas** (closer to end users than the parent Region) for **single-digit millisecond latency** (e.g., media rendering, real-time gaming, hybrid migrations).
- **AWS Wavelength**: Embeds AWS compute and storage **inside telecom providers' 5G networks** (at the carrier edge), bypassing the public internet for ultra-low-latency mobile and IoT workloads.
- **AWS Outposts**: Fully managed **AWS hardware racks/servers installed directly in your own on-premises data center**, running native AWS services locally for strict data residency or local-processing requirements.

### 3. Global Edge Network (Points of Presence)

Used to accelerate content delivery, DNS resolution, and perimeter security globally:

- **Edge Locations (PoPs)**: Hundreds of globally distributed Points of Presence closest to end users. Used by **CloudFront** (caching popular objects), **Route 53** (DNS), **AWS WAF**, **AWS Shield**, and **Global Accelerator** (network entry onto the AWS backbone).
- **Regional Edge Caches**: Larger mid-tier cache layers positioned **between your origin and Edge Locations** (used by **CloudFront**).
  - **Key difference from Edge Locations**: Regional Edge Caches have **much larger cache capacity** and **longer object retention**. When an object is evicted from a smaller Edge Location due to lower traffic, CloudFront checks the Regional Edge Cache before going back to the origin—reducing origin load and latency for less-frequently accessed content.

### Global Infrastructure Comparison

| Layer | Location | Primary Purpose | Latency Target | Key AWS Services |
| :--- | :--- | :--- | :--- | :--- |
| **AWS Region** | Geographic area (cluster of 3+ AZs) | Regional isolation, compliance, full service catalog | Regional | All AWS services |
| **Availability Zone (AZ)** | Discrete data center(s) within a Region | High availability & fault isolation | Low-latency private fiber (between AZs) | EC2, RDS, EBS, EKS, subnets |
| **AWS Local Zones** | Metropolitan cities | Low-latency compute/storage near metro users | Single-digit ms | EC2, EBS, VPC, ECS/EKS |
| **AWS Wavelength** | Telecom 5G carrier edge | Ultra-low-latency mobile/5G workloads | Single-digit ms (over 5G) | EC2, EBS, VPC, EKS |
| **AWS Outposts** | Customer's on-premises data center | True on-prem hybrid cloud with native AWS APIs | Sub-ms local LAN | EC2, EBS, S3 on Outposts, RDS |
| **Regional Edge Caches** | Regional mid-tier PoPs (between origin & edge) | Larger, longer-lived mid-tier cache to shield origins | Regional / edge | CloudFront |
| **Edge Locations (PoPs)** | Global cities closest to end users | Frontline caching, DNS, DDoS/WAF, backbone entry | Lowest global user latency | CloudFront, Route 53, WAF, Shield, Global Accelerator |

---

## AWS Shared Responsibility Model

Reference: [AWS Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)

Security and compliance are divided between **AWS ("Security *of* the Cloud")** and the **Customer ("Security *in* the Cloud")**, with the exact boundary shifting depending on the service model:

| Service Tier | Examples | AWS Responsibility (*of* the Cloud) | Customer Responsibility (*in* the Cloud) |
| :--- | :--- | :--- | :--- |
| **Infrastructure (IaaS)** | EC2, EBS, VPC | Physical data centers, hardware, hypervisor, host OS, virtualization, global network | Guest OS patching, application software, host firewalls, Security Groups, NACLs, IAM, encryption, data |
| **Managed Services (PaaS)** | RDS, ElastiCache, MSK, EMR | Hardware + underlying OS patching, DB engine patching, managed backups/failover | Schema/query design, parameter groups, IAM/DB users, Security Groups, encryption settings, data |
| **Abstract / Serverless** | S3, DynamoDB, Lambda, SQS, SNS | Hardware, OS, runtime/platform scaling, built-in durability & availability | Data classification, IAM policies, bucket/resource policies, encryption configuration, application code (Lambda) |

<figure><img src="../../.gitbook/assets/7a404923-5572-409c-b30e-6d44706bcd89.aab7071e889e7cc27c172ba1ff4fd8a97cdbb6bf.jpg" alt="AWS Shared Responsibility Model"><figcaption></figcaption></figure>

---

## AWS Well-Architected Framework (6 Pillars)

Reference: [The 6 Pillars of the AWS Well-Architected Framework](https://aws.amazon.com/blogs/apn/the-6-pillars-of-the-aws-well-architected-framework/) (detailed breakdown in [Disaster Recovery & Well-Architected](disaster-recovery-and-well-architected.md))

| Pillar | Core Focus |
| :--- | :--- |
| **1. Operational Excellence** | Operations as code, observability, frequent small reversible changes, game days |
| **2. Security** | Least privilege, defense in depth, traceability, encryption at rest and in transit |
| **3. Reliability** | Multi-AZ / Multi-Region resilience, automated recovery, horizontal scaling, DR planning |
| **4. Performance Efficiency** | Managed/serverless services, right-sizing, modern compute, global edge delivery |
| **5. Cost Optimization** | Consumption-based models, storage lifecycle tiering, Savings Plans / RIs / Spot |
| **6. Sustainability** | High resource utilization, AWS Graviton processors, serverless/managed compute |

---

## Accessing AWS Services

Reference: [How can you access AWS services?](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/accessing-aws-services.html)

| Access Method | Interface | Recommended Authentication | Best For |
| :--- | :--- | :--- | :--- |
| **AWS Management Console** | Web browser GUI | IAM Identity Center (SSO) or IAM user + MFA | Visual exploration, initial setup, dashboards |
| **AWS CLI** | Terminal / shell (`aws`) | Temporary credentials via `aws sso login` / STS | Scripting, automation, repeatable admin tasks |
| **AWS SDKs** | Language libraries (Python, .NET, Go, JS, Java) | IAM Roles (EC2/ECS/Lambda execution roles) | Application-level programmatic AWS API calls |
| **Infrastructure as Code** | Terraform, CloudFormation, CDK | Short-lived CI/CD OIDC roles / STS | Version-controlled, repeatable infrastructure |
