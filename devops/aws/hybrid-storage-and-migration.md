# Hybrid Storage & Data Migration

Overview of hybrid storage gateways, managed file transfers, and online/offline migration patterns tested on the SAA-C03 exam (see also [AWS DMS](amazon-rds/aws-database-migration-service.md) and [AWS 7Rs](aws-7rs.md)).

---

## AWS Storage Gateway

Bridges **on-premises** applications with AWS cloud storage using a local VM or hardware appliance with **low-latency local caching**.

```text
On-Premises Apps ──(NFS / SMB / iSCSI)──▶ Storage Gateway VM/Appliance (Local Cache) ──▶ S3 / FSx / EBS Snapshots / Glacier
```

### Storage Gateway Types

| Gateway Type | Protocol | AWS Storage Backend | Best Use Case |
| --- | --- | --- | --- |
| **Amazon S3 File Gateway** | NFS, SMB | **Amazon S3** (objects) | On-premises apps accessing S3 buckets as file shares with local caching of hot files |
| **Amazon FSx File Gateway** | SMB | **Amazon FSx for Windows File Server** | Low-latency on-premises caching access to Windows/AD file shares in FSx |
| **Volume Gateway — Cached** | iSCSI (block) | **Amazon S3** (primary data) + local cache | Primary data stored in S3; frequently accessed data cached locally; backed up as EBS snapshots |
| **Volume Gateway — Stored** | iSCSI (block) | **Local disk** (primary) + async backup to S3 | Entire dataset stored locally for low-latency access, asynchronously backed up to S3 as EBS snapshots |
| **Tape Gateway (VTL)** | iSCSI (Virtual Tape Library) | **Amazon S3** & **S3 Glacier** | Drop-in replacement for physical tape backup workflows (Veeam, Veritas, Commvault) |

> **Tip:** Distinguish **Volume Gateway Cached vs. Stored** by where the **primary dataset** lives: **Cached** keeps primary data in **S3** (caching hot blocks locally), whereas **Stored** keeps the entire dataset on **local disk** and asynchronously backs it up to S3 as EBS snapshots.

---

## AWS Transfer Family

A fully managed, serverless file transfer service for transferring files directly into and out of **Amazon S3** or **Amazon EFS** over standard protocols:

* **Supported Protocols**: **SFTP** (SSH File Transfer Protocol), **FTPS** (FTP over TLS), **FTP** (VPC-only), and **AS2** (B2B EDI).
* **Authentication**: Integrates with **AWS Directory Service**, **IAM**, **Amazon Cognito**, or custom identity providers (via Lambda/API Gateway).

> **Tip:** Choose **AWS Transfer Family** whenever external partners or legacy clients need **SFTP/FTPS/AS2** access backed directly by S3 or EFS without managing EC2 SFTP servers.

---

## Choosing a Data & Server Migration Service

### Quick Decision Comparison: Storage Gateway vs. Transfer Family vs. DataSync vs. Snowball Edge

| Service | Primary Pattern | Transfer Method | Best For |
| --- | --- | --- | --- |
| **AWS Storage Gateway** | Ongoing **hybrid** access with local cache | Online (VM / appliance) | On-premises apps needing low-latency cached access to S3/FSx/tapes |
| **AWS Transfer Family** | Managed **partner/client** file exchange | Online (SFTP / FTPS / FTP / AS2) | External B2B or legacy clients pushing/pulling files directly to S3 or EFS |
| **AWS DataSync** | Automated bulk **migration / scheduled sync** | Online (TLS, agent-based) | High-speed sync between on-premises NFS/SMB/HDFS/object storage and **S3, EFS, or FSx** (preserves file permissions & metadata) |
| **AWS Snowball Edge** | **Offline** physical bulk transfer & edge compute | Offline (physical device) | Terabytes to petabytes when bandwidth is limited, unreliable, or online transfer would take **> 1 week**; also supports edge compute (EC2/Lambda) |

### Full Migration Services Reference

| Service | Category | Transfer Method | Best Use Case |
| --- | --- | --- | --- |
| **AWS DataSync** | File / Object Migration | Online (TLS, agent-based) | Automated, scheduled, high-speed migration/sync between on-premises NFS/SMB/HDFS/object storage and **S3, EFS, or FSx** (preserves file permissions & metadata) |
| **AWS Snowball Edge** | Offline Bulk Transfer | Offline (physical device) | Terabytes to petabytes when network bandwidth is limited, unreliable, or transfer would take > 1 week; also supports edge compute (EC2/Lambda) |
| **AWS Direct Connect** | Dedicated Network Link | Online (dedicated fiber) | Ongoing high-throughput, low-latency, consistent private transfer between on-premises and AWS |
| **S3 Transfer Acceleration** | Global S3 Ingest | Online (CloudFront Edge) | Accelerating distributed user uploads to S3 over long geographic distances |
| **AWS Application Migration Service (MGN)** | Server Migration | Online (continuous block replication) | Lift-and-shift (*rehost*) migration of physical, virtual, or cloud servers to **Amazon EC2** with minimal cutover downtime |
| **AWS DMS** | Database Migration | Online (Full Load + CDC) | Homogeneous or heterogeneous **database** migrations (pair with **AWS SCT** / DMS Schema Conversion for heterogeneous engines) |

---

## Migration Planning & Tracking

* **AWS Application Discovery Service**: Collects on-premises server utilization and dependency data to plan migrations.
* **AWS Migration Hub**: Single dashboard to track migration progress across **MGN**, **DMS**, and partner tools.
