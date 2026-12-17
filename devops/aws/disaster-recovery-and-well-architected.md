# Disaster Recovery & Well-Architected Framework

Core architectural trade-offs tested across **Domain 2 (Resilient Architectures)** and **Domain 4 (Cost-Optimized Architectures)** of the SAA-C03 exam.

---

## RPO vs. RTO

```text
Time -------------------------------------------------------------------------->
     [ Last Backup ] <--- RPO (Data Loss) ---> [ Disaster ] <--- RTO (Downtime) ---> [ Restored ]
```

| Metric | Stands For | Measures | Example |
| --- | --- | --- | --- |
| **RPO** | **Recovery Point Objective** | Maximum acceptable **data loss** (measured in time) | An RPO of 15 minutes means backups/replication must run at least every 15 minutes |
| **RTO** | **Recovery Time Objective** | Maximum acceptable **downtime** (time to restore) | An RTO of 10 minutes means the system must be back online within 10 minutes of a disaster |

---

## AWS Disaster Recovery Strategies

Ordered from **lowest cost / highest RTO & RPO** to **highest cost / near-zero RTO & RPO**:

```text
Lowest Cost / Highest RTO-RPO                                    Highest Cost / Near-Zero RTO-RPO
[ 1. Backup & Restore ] --> [ 2. Pilot Light ] --> [ 3. Warm Standby ] --> [ 4. Multi-Site Active/Active ]
```

| Strategy | How It Works | RTO / RPO | Cost | AWS Pattern |
| --- | --- | --- | --- | --- |
| **1. Backup and Restore** | Back up data to another Region and provision infrastructure from scratch (IaC) during a disaster | **Hours** | Lowest | S3 CRR, AWS Backup, EBS/RDS cross-Region snapshots + CloudFormation |
| **2. Pilot Light** | Core data tier (DB) is continuously replicated in the DR Region; app/web compute servers stay **off** and are provisioned/scaled on failover | **Tens of minutes** | Low | Aurora Global DB / RDS Read Replica + CloudFormation/ASG launched on failover |
| **3. Warm Standby** | A **scaled-down, fully functional** copy of the production stack runs continuously in the DR Region and scales up on failover | **Minutes** | Medium | Scaled-down EC2/ECS/ASG + replicated DB + Route 53 failover |
| **4. Multi-Site Active/Active** | Production traffic is served simultaneously from **multiple Regions** at full capacity | **Near-zero / Zero** | Highest | Route 53 Latency/Weighted routing or Global Accelerator + DynamoDB Global Tables / Aurora Global DB |

> **Tip:** On the exam, if a question asks for the **most cost-effective** DR strategy with minutes of downtime, think **Pilot Light** or **Warm Standby**; if it requires **zero/near-zero downtime**, choose **Multi-Site Active/Active**; if hours of downtime are acceptable at minimal cost, choose **Backup and Restore**.

---

## Core Resilience & Architecture Concepts

### High Availability vs. Fault Tolerance

| Concept | Definition | AWS Example |
| --- | --- | --- |
| **High Availability (HA)** | Keeping systems operational across failures with **minimal downtime** | Multi-AZ ALB + Auto Scaling Group + RDS Multi-AZ |
| **Fault Tolerance** | Continuing to operate with **zero interruption** even when components fail | Active-active redundant deployments across AZs/Regions |

### Scalability vs. Elasticity

| Concept | Definition | Mechanism |
| --- | --- | --- |
| **Scalability** | Ability to grow capacity to handle increased load | **Vertical** (larger instance size) or **Horizontal** (more instances via Auto Scaling) |
| **Elasticity** | Automatically scaling capacity **out and back in** to match real-time demand | Target Tracking / Dynamic Auto Scaling policies |

### Essential Design Patterns

* **Stateless vs. Stateful Architectures**: Externalize user session state out of EC2/containers into **Amazon ElastiCache**, **DynamoDB**, **S3**, or **EFS** so compute tiers stay **stateless** and can scale horizontally or recover automatically without data loss.
* **Multi-Tier & Loosely Coupled Design**: Separate web, application, and data tiers across public/private subnets and decouple components with **ALB**, **SQS**, **SNS**, and **EventBridge** so traffic spikes or failures in one tier do not cascade.
* **Immutable Infrastructure**: Replace instances or containers with newly baked AMIs/images (e.g., Launch Templates + ASG Instance Refresh, CloudFormation) instead of mutating live servers in place.
* **Service Quotas in Standby/DR Environments**: Proactively verify and request **AWS Service Quotas** increases (e.g., EC2 vCPU limits, Elastic IPs, VPC/subnet quotas) in your **standby/DR Region** *before* a disaster occurs so failover scaling is not throttled.

---

## The 6 Pillars of the AWS Well-Architected Framework

Use the **AWS Well-Architected Tool** to review workloads against these six pillars:

| Pillar | Core Focus | Key AWS Services & Practices |
| --- | --- | --- |
| **1. Operational Excellence** | Run and monitor systems to deliver business value | Operations as code (CloudFormation), small frequent reversible changes, observability (CloudWatch, CloudTrail), automated runbooks (SSM) |
| **2. Security** | Protect data, systems, and assets | Least privilege (IAM), traceability (CloudTrail, GuardDuty), defense in depth (VPC, SGs, WAF), encryption at rest/in transit (KMS, ACM) |
| **3. Reliability** | Recover automatically from failure and meet demand | Test recovery procedures, scale horizontally (Multi-AZ / Multi-Region), stop guessing capacity |
| **4. Performance Efficiency** | Use computing resources efficiently as requirements evolve | Managed/serverless services, go global in minutes (CloudFront, Global Accelerator), right-size compute/storage, adopt newer instance families (e.g., Graviton) |
| **5. Cost Optimization** | Avoid unnecessary costs and maximize business value | Consumption-based models, measure efficiency (Cost Explorer, CUR), managed services, right-size (Compute Optimizer), Savings Plans, Spot, S3 Lifecycle / Intelligent-Tiering |
| **6. Sustainability** | Minimize environmental impact of cloud workloads | Maximize hardware utilization, energy-efficient processors (AWS Graviton), managed/serverless compute, delete unused data/resources |
