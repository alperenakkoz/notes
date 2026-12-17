# Other AWS Topics

Quick-reference index of specialized AWS edge, hybrid, data transfer, governance, and provisioning services.

---

## 1. Edge, Hybrid & Specialized Compute

| Service | Where It Runs | Key Use Case & Characteristics | Docs |
| --- | --- | --- | --- |
| **AWS Local Zones** | Metropolitan areas close to end users (extends a parent Region's VPC) | Runs EC2, ECS, EKS, EBS, FSx, and RDS for **single-digit millisecond latency** (real-time gaming, media rendering, financial trading) | [Docs](https://aws.amazon.com/about-aws/global-infrastructure/localzones/) |
| **AWS Wavelength** | Inside **telecom carriers' 5G networks** (via a **Carrier Gateway**) | Ultra-low-latency mobile/edge workloads (AR/VR, connected vehicles, live video inference) | [Docs](https://aws.amazon.com/wavelength/) |
| **AWS Outposts Family** | Physical AWS-managed hardware installed **on-premises** (**Outposts Racks** for data centers; **Outposts Servers** 1U/2U for branch offices/retail) | Run native AWS APIs and services (EC2, EBS, S3, EKS, RDS) locally for strict data residency or ultra-low-latency local processing | [Docs](https://aws.amazon.com/outposts/) |
| **AWS Ground Station** *(out of scope on SAA-C03)* | AWS satellite ground stations | Fully managed service for controlling satellites and ingesting satellite data directly into AWS | [Docs](https://aws.amazon.com/ground-station/) |

---

## 2. Data Streaming, Hybrid Storage & Migration

| Service | Category | Key Characteristics & Internal Reference | Docs |
| --- | --- | --- | --- |
| **Amazon Kinesis** | Real-time streaming | Collects, processes, and analyzes real-time video and data streams at scale (see [Analytics & Data Processing](../analytics-services.md)) | [Docs](https://aws.amazon.com/kinesis/) |
| **AWS Snowball Edge** | Offline transfer & edge compute | Rugged, secure physical appliances for offline data migration (terabytes to petabytes) and edge computing when network transfer is impractical (see [Hybrid Storage & Data Migration](../hybrid-storage-and-migration.md)) | [Snowball Edge Docs](https://docs.aws.amazon.com/snowball/latest/developer-guide/whatisedge.html) |
| **AWS Storage Gateway** | Hybrid cloud storage | Gives on-premises apps seamless access to AWS storage via **S3 File**, **FSx File**, **Cached/Stored Volume**, and **Tape Gateways** (see [Hybrid Storage & Data Migration](../hybrid-storage-and-migration.md)) | [Docs](https://docs.aws.amazon.com/storagegateway/latest/vgw/WhatIsStorageGateway.html) |
| **AWS DataSync** | Online data transfer | Automated online transfer between on-premises storage and AWS (S3, EFS, FSx) while preserving POSIX/SMB metadata (see [Hybrid Storage & Data Migration](../hybrid-storage-and-migration.md)) | [Docs](https://docs.aws.amazon.com/datasync/latest/userguide/what-is-datasync.html) |
| **AWS Application Migration Service (MGN)** | Server migration (*rehost*) | Automates lift-and-shift migrations of physical, virtual, or cloud servers to Amazon EC2 using continuous block-level replication with minimal cutover downtime | [Docs](https://docs.aws.amazon.com/mgn/latest/ug/what-is-application-migration-service.html) |

> **Note:** **AWS Snowmobile** was discontinued in 2024 and **AWS Snowcone** has been phased out; AWS recommends **AWS DataSync** and **AWS Direct Connect** for large online transfers.

---

## 3. Security, Governance & Self-Service Provisioning

| Service | Category | Key Characteristics & Internal Reference | Docs |
| --- | --- | --- | --- |
| **Amazon Macie** | Data security (PII) | ML-powered service discovering PII and sensitive data in Amazon S3 (see [Security Services](../security-services.md)) | [Docs](https://docs.aws.amazon.com/macie/latest/user/what-is-macie.html) |
| **AWS Config** | Configuration & compliance | Tracks resource configuration history, evaluates compliance rules/Conformance Packs, and triggers SSM auto-remediation (see [Organizations, Cost & Backup](../organizations-and-cost-management.md)) | [Docs](https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html) |
| **AWS Security Hub** | Central CSPM dashboard | Aggregates security findings and compliance checks across AWS accounts (see [Security Services](../security-services.md)) | [Docs](https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html) |
| **AWS Control Tower** | Multi-account Landing Zone | Orchestrates a multi-account AWS Landing Zone with preventive, detective, and proactive guardrails (see [Organizations, Cost & Backup](../organizations-and-cost-management.md)) | [Docs](https://docs.aws.amazon.com/controltower/latest/userguide/what-is-control-tower.html) |
| **AWS Service Catalog** | Self-service IaC governance | Packages approved **CloudFormation** templates into **Products** organized into **Portfolios**. Using **Launch Constraints** (an assigned IAM role), developers launch approved stacks without direct IAM permissions to create underlying EC2/RDS/VPC resources | [Docs](https://docs.aws.amazon.com/servicecatalog/latest/adminguide/introduction.html) |
| **AWS Proton** *(support ended Oct 2026)* | Standardized container/serverless templates | Automated infrastructure provisioning and deployment management for container and serverless apps using standardized templates *(listed in SAA-C03 in-scope services; AWS ended service support in October 2026)* | — |
