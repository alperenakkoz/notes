# Other AWS Topics

## Edge, Hybrid & Specialized Compute

* **AWS Local Zones**: Places AWS compute (EC2, ECS, EKS), storage (EBS, FSx), and databases (RDS) inside **metropolitan areas** close to end users for **single-digit millisecond latency** (e.g., real-time gaming, media rendering, financial trading) while extending a parent Region's VPC. ([Docs](https://aws.amazon.com/about-aws/global-infrastructure/localzones/))
* **AWS Wavelength**: Embeds AWS compute and storage directly inside **telecom carriers' 5G networks** (connected via a **Carrier Gateway**) for ultra-low-latency mobile/edge apps (AR/VR, connected vehicles, live video inference). ([Docs](https://aws.amazon.com/wavelength/))
* **AWS Outposts Family**: Physical AWS-managed hardware (**Outposts Racks** for large data centers or **Outposts Servers** 1U/2U for branch offices/retail) installed **on-premises** so you run native AWS APIs and services (EC2, EBS, S3, EKS, RDS) locally for strict data residency or ultra-low-latency local processing. ([Docs](https://aws.amazon.com/outposts/))
* **AWS Ground Station** *(out of scope on SAA-C03)*: Fully managed service for controlling satellites and ingesting satellite data directly into AWS. ([Docs](https://aws.amazon.com/ground-station/))

## Data Streaming & Transfer

* **Amazon Kinesis**: Collects, processes, and analyzes real-time video and data streams at scale (see [Analytics & Data Processing](../analytics-services.md)). ([Docs](https://aws.amazon.com/kinesis/))
* **AWS Snowball Edge**: Rugged, secure physical appliances for offline data migration (terabytes to petabytes) and edge computing when network transfer is impractical (see [Hybrid Storage & Data Migration](../hybrid-storage-and-migration.md)). *(Note: **AWS Snowmobile** was discontinued in 2024 and **AWS Snowcone** has been phased out; AWS recommends **AWS DataSync** and **AWS Direct Connect** for large online transfers.)* ([Snowball Edge Docs](https://docs.aws.amazon.com/snowball/latest/developer-guide/whatisedge.html))
* **AWS Storage Gateway**: Hybrid cloud storage service giving on-premises applications seamless access to AWS cloud storage (S3 File, FSx File, Cached/Stored Volume, and Tape Gateways—see [Hybrid Storage & Data Migration](../hybrid-storage-and-migration.md)). ([Docs](https://docs.aws.amazon.com/storagegateway/latest/vgw/WhatIsStorageGateway.html))
* **AWS DataSync**: Automated online data transfer service for moving large datasets between on-premises storage and AWS storage services (S3, EFS, FSx) while preserving POSIX/SMB metadata (see [Hybrid Storage & Data Migration](../hybrid-storage-and-migration.md)). ([Docs](https://docs.aws.amazon.com/datasync/latest/userguide/what-is-datasync.html))
* **AWS Application Migration Service (MGN)**: Automates lift-and-shift (*rehost*) migrations of physical, virtual, or cloud servers to Amazon EC2 using continuous block-level replication with minimal cutover downtime. ([Docs](https://docs.aws.amazon.com/mgn/latest/ug/what-is-application-migration-service.html))

## Security, Governance & Compliance

* **Amazon Macie**: ML-powered data security service discovering PII and sensitive data in Amazon S3 (see [Security Services](../security-services.md)). ([Docs](https://docs.aws.amazon.com/macie/latest/user/what-is-macie.html))
* **AWS Config**: Tracks resource configuration history, evaluates compliance rules/Conformance Packs, and triggers SSM auto-remediation (see [Organizations, Cost & Backup](../organizations-and-cost-management.md)). ([Docs](https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html))
* **AWS Security Hub**: Central CSPM dashboard aggregating security findings and compliance checks (see [Security Services](../security-services.md)). ([Docs](https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html))
* **AWS Control Tower**: Orchestrates a multi-account AWS Landing Zone with preventive, detective, and proactive guardrails (see [Organizations, Cost & Backup](../organizations-and-cost-management.md)). ([Docs](https://docs.aws.amazon.com/controltower/latest/userguide/what-is-control-tower.html))
* **AWS Service Catalog**: Lets administrators package approved **CloudFormation** templates into **Products** organized into **Portfolios** for self-service provisioning. Using **Launch Constraints** (an assigned IAM role), developers can launch approved stacks without being granted direct IAM permissions to create underlying EC2/RDS/VPC resources. ([Docs](https://docs.aws.amazon.com/servicecatalog/latest/adminguide/introduction.html))
* **AWS Proton**: Automated infrastructure provisioning and deployment management for container and serverless applications using standardized templates. *(Listed in SAA-C03 in-scope services; note that AWS ended service support for AWS Proton in October 2026.)*
