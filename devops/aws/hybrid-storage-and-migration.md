# Hybrid Storage & Data Migration

Overview of hybrid storage gateways, managed file transfers, and online/offline migration patterns tested on the SAA-C03 exam (see also [AWS DMS](amazon-rds/aws-database-migration-service.md) and [AWS 7Rs](aws-7rs.md)).

---

## AWS Storage Gateway

Bridges **on-premises** applications with AWS cloud storage using a local VM or hardware appliance with **low-latency local caching**.

| Gateway Type | Protocol | AWS Storage Backend | Best Use Case |
| --- | --- | --- | --- |
| **Amazon S3 File Gateway** | NFS, SMB | **Amazon S3** (objects) | On-premises apps accessing S3 buckets as file shares with local caching of hot files |
| **Amazon FSx File Gateway** | SMB | **Amazon FSx for Windows File Server** | Low-latency on-premises caching access to Windows/AD file shares in FSx |
| **Volume Gateway — Cached** | iSCSI (block) | **Amazon S3** (primary data) + local cache | Primary data stored in S3; frequently accessed data cached locally; backed up as EBS snapshots |
| **Volume Gateway — Stored** | iSCSI (block) | **Local disk** (primary) + async backup to S3 | Entire dataset stored locally for low-latency access, asynchronously backed up to S3 as EBS snapshots |
| **Tape Gateway (VTL)** | iSCSI (Virtual Tape Library) | **Amazon S3** & **S3 Glacier** | Drop-in replacement for physical tape backup workflows (Veeam, Veritas, Commvault) |

---

## AWS Transfer Family

A fully managed, serverless file transfer service for transferring files directly into and out of **Amazon S3** or **Amazon EFS** over standard protocols:

* **Supported Protocols**: **SFTP** (SSH File Transfer Protocol), **FTPS** (FTP over TLS), **FTP** (VPC-only), and **AS2** (B2B EDI).
* **Authentication**: Integrates with **AWS Directory Service**, **IAM**, **Amazon Cognito**, or custom identity providers (via Lambda/API Gateway).
* **Exam Tip**: Choose **AWS Transfer Family** whenever external partners or legacy clients need **SFTP/FTPS** access backed directly by S3 or EFS without managing EC2 SFTP servers.

---

## Choosing a Data Migration Service

| Service | Transfer Method | Best Use Case |
| --- | --- | --- |
| **AWS DataSync** | Online (TLS, agent-based) | Automated, scheduled, high-speed migration/sync between on-premises NFS/SMB/HDFS/object storage and **S3, EFS, or FSx** (preserves file permissions & metadata) |
| **AWS Snowball Edge** | Offline (physical device) | Terabytes to petabytes when network bandwidth is limited, unreliable, or transfer would take > 1 week; also supports edge compute (EC2/Lambda) |
| **AWS Direct Connect** | Online (dedicated fiber) | Ongoing high-throughput, low-latency, consistent private transfer between on-premises and AWS |
| **S3 Transfer Acceleration** | Online (CloudFront Edge) | Accelerating distributed user uploads to S3 over long geographic distances |
| **AWS Application Migration Service (MGN)** | Online (continuous block replication) | Lift-and-shift (*rehost*) migration of physical, virtual, or cloud servers to **Amazon EC2** with minimal cutover downtime |
| **AWS DMS** | Online (Full Load + CDC) | Homogeneous or heterogeneous **database** migrations (pair with **AWS SCT** / DMS Schema Conversion for heterogeneous engines) |

* **AWS Application Discovery Service**: Collects on-premises server utilization and dependency data to plan migrations.
* **AWS Migration Hub**: Single dashboard to track migration progress across MGN, DMS, and partner tools.
