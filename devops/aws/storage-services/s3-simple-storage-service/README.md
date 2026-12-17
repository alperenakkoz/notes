# Amazon S3 (Simple Storage Service)

**Amazon S3** is a scalable, high-durability **object storage** service that stores data as objects inside globally uniquely named **buckets**.

* **Durability & Availability**: Designed for **99.999999999% (11 nines) durability** and **99.99% availability** (S3 Standard) by redundantly storing data across at least **3 Availability Zones**.

---

## Core Concepts: Buckets & Objects

* **Bucket**: Logical container created in a specific AWS Region with a **globally unique DNS-compliant name** across all AWS accounts. Stores an unlimited number of objects.
* **Object**: Consists of:
  * **Data**: `0 bytes` to **`5 TB`** maximum per object. Objects larger than **5 GB** must use **Multipart Upload** (AWS recommends Multipart Upload for objects **>= 100 MB**).
  * **Key**: Unique identifier (full path) within a bucket; `/` characters mimic folders in a flat namespace.
  * **Metadata**:
    * **System-defined**: Automatically managed by S3 (e.g., `Content-Type`, `Content-Length`, `Last-Modified`, `ETag`).
    * **User-defined**: Custom key-value HTTP headers prefixed with `x-amz-meta-`.
  * **Version ID**: Assigned automatically when **S3 Versioning** is enabled.

---

## Bucket Types: General Purpose vs. Directory Buckets

| Feature | General Purpose Buckets *(Default)* | Directory Buckets |
| --- | --- | --- |
| **Namespace** | Flat namespace (`/` prefixes mimic folders) | True hierarchical directory structure |
| **Availability Zones** | Spans multiple AZs (`>= 3` for most classes) | **Single Availability Zone** |
| **Supported Storage Classes** | Standard, IA, Intelligent-Tiering, One Zone-IA, Glacier classes | **S3 Express One Zone** |
| **Naming Convention** | Globally unique DNS-compliant name | Suffix `--<azid>--x-s3` |
| **Best For** | General-purpose object storage, backups, data lakes, archival | **Single-digit millisecond latency** and high-throughput compute workloads |

---

## Data Management & Replication

### Versioning & Lifecycle Policies

* **S3 Versioning**: Retains multiple versions of every object to protect against accidental overwrites and deletions.
* **S3 Lifecycle Policies**: Automatically transition objects between storage classes (e.g., Standard → Glacier) or expire them after a defined age.

### S3 Replication: CRR vs. SRR

| Feature | Cross-Region Replication (CRR) | Same-Region Replication (SRR) |
| --- | --- | --- |
| **Scope** | Asynchronous replication across **different AWS Regions** | Asynchronous replication within the **same AWS Region** |
| **Common Use Cases** | Compliance, disaster recovery, lower-latency global access | Log aggregation, live replication between prod/test accounts |
| **Prerequisites** | **Versioning** enabled on both source & destination buckets + IAM replication role | Same |

> **Note:** S3 Replication only replicates **new** objects created after replication is configured. Use **S3 Batch Replication** to replicate pre-existing objects. Replication can optionally include delete markers and supports objects encrypted with **SSE-S3** or **SSE-KMS** (with KMS permissions configured).

---

## Security, Encryption & Access Control

### Encryption at Rest

| Method | Key Management | Key Characteristics |
| --- | --- | --- |
| **SSE-S3** *(Default)* | AWS-managed AES-256 keys | Transparent encryption (`x-amz-server-side-encryption: AES256`) |
| **SSE-KMS** | AWS KMS keys | CloudTrail audit trail + IAM/key-policy control. Enable **S3 Bucket Keys** to generate short-lived bucket-level data keys and reduce KMS API call costs by **up to 99%** |
| **DSSE-KMS** | AWS KMS (dual-layer) | Two independent KMS encryption layers for strict regulatory compliance |
| **SSE-C** | Customer-provided keys | Encryption key sent in HTTPS headers with every request; AWS never stores the key |

### Encryption in Transit

* Uses **HTTPS (SSL/TLS)** — enforce it with a bucket policy denying requests where `aws:SecureTransport` is `false`.

### Access Control & Ownership

* **IAM Policies & S3 Bucket Policies**: Identity-based and resource-based JSON policies controlling access.
* **S3 Block Public Access**: Account- and bucket-level guardrails that override bucket policies and ACLs to prevent unintended public access (enabled by default on new buckets).
* **S3 Object Ownership**: **`Bucket Owner Enforced`** is the recommended default—it disables legacy **ACLs** so the bucket owner automatically owns all objects uploaded by other accounts.
* **S3 Presigned URLs**: Time-limited URLs generated using an IAM user/role's credentials to grant temporary `GET` (download) or `PUT` (upload) access to private objects without making the bucket public.

### S3 Access Points vs. Multi-Region Access Points (MRAP)

| Feature | S3 Access Points | S3 Multi-Region Access Points (MRAP) |
| --- | --- | --- |
| **Scope** | Regional (attached to a single bucket) | Global (spans buckets across multiple Regions) |
| **How It Works** | Named network endpoints with dedicated IAM/resource policies | Single global endpoint backed by **AWS Global Accelerator** |
| **Best For** | Simplifying permissions for shared datasets (e.g., separate policies for analytics vs. finance teams on one bucket) | Dynamically routing S3 requests to the lowest-latency bucket across Regions (paired with **CRR** for active-active multi-Region storage) |

---

## WORM Compliance: S3 Object Lock vs. Glacier Vault Lock

| Feature | S3 Object Lock | S3 Glacier Vault Lock |
| --- | --- | --- |
| **Applies To** | **S3 Buckets** (requires **Versioning** enabled) | Legacy **S3 Glacier Vaults** |
| **Mechanism** | Retention modes & Legal Holds per object version | Immutable JSON Vault Lock policy validated in test mode before permanently locking |

### S3 Object Lock Modes

| Mode / Setting | Who Can Override or Delete? | Behavior |
| --- | --- | --- |
| **Governance Mode** | Only users with explicit `s3:BypassGovernanceRetention` IAM permission | Protects objects while allowing authorized overrides |
| **Compliance Mode** | **No one** — not even the AWS account root user | Strictly immutable until the retention period expires |
| **Legal Hold** | Any authorized user who explicitly removes the Legal Hold | Indefinitely prevents deletion or overwrite independently of retention periods |

---

## Performance, Hosting & Event-Driven Features

* **S3 Transfer Acceleration**: Accelerates long-distance uploads/downloads to S3 by routing traffic through the nearest **CloudFront Edge Location** over the AWS global backbone network.
* **Byte-Range Fetches**: Parallelize downloads of large S3 objects (or read only a file header) by requesting specific byte ranges via HTTP `Range` headers.
* **S3 Event Notifications**: Triggers downstream workflows on object events (`s3:ObjectCreated:*`, `s3:ObjectRemoved:*`, etc.) to **Amazon SNS**, **Amazon SQS**, **AWS Lambda**, or **Amazon EventBridge**.
* **S3 Static Website Hosting & CORS**: Hosts static HTML/CSS/JS sites directly from S3 (supports HTTP only; pair with **Amazon CloudFront** for HTTPS and custom domains). Configure **CORS** rules when web apps on another origin fetch S3 assets.
* **S3 Requester Pays**: Shifts data transfer and request costs from the bucket owner to the requester (requires authenticated AWS requests; anonymous access is not allowed).

---

## Monitoring, Auditing & Storage Analytics

* **AWS CloudTrail**: Audits S3 management events and object-level data events.
* **Amazon CloudWatch**: Tracks bucket metrics and request/replication telemetry.
* **S3 Server Access Logs**: Detailed request-level access logs written to a target S3 bucket.

> **Warning:** Never store **S3 Server Access Logs** in the **same bucket** being logged—it causes an infinite logging loop and runaway storage costs.

### S3 Storage Lens vs. S3 Inventory

| Feature | S3 Storage Lens | S3 Inventory |
| --- | --- | --- |
| **Output** | Organization-wide dashboards & metrics | Scheduled **CSV** or **Parquet** object listings |
| **Best For** | Storage usage trends, cost optimization, and security posture across accounts | Auditing objects and metadata (e.g., encryption status) without expensive `ListObjects` scans |

---

> **Note:** **S3 Select / Glacier Select** (closed to new customers July 2024) and **S3 Object Lambda** (closed to new customers November 2025) are in maintenance mode. AWS recommends **Amazon Athena** for querying S3 data and **CloudFront / AWS Lambda** for dynamic object transformations.
