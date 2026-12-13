# Amazon S3 (Simple Storage Service)

**Amazon S3** is a scalable, high-durability **object storage** service that stores data as objects inside globally uniquely named **buckets**.

## Buckets & Objects

* **Bucket**: Logical container created in a specific AWS Region with a **globally unique DNS-compliant name** across all AWS accounts. Can store an unlimited number of objects.
* **Object**: Consists of:
  * **Data**: `0 bytes` to **`5 TB`** max per object (objects larger than **5 GB** must use **Multipart Upload**; AWS recommends Multipart Upload for objects >= 100 MB).
  * **Key**: Unique identifier (full path) within a bucket; `/` characters mimic folders in a flat namespace.
  * **Metadata**:
    * **System-defined**: Automatically managed by S3 (e.g., `Content-Type`, `Content-Length`, `Last-Modified`, `ETag`).
    * **User-defined**: Custom key-value HTTP headers prefixed with `x-amz-meta-`.
  * **Version ID**: Assigned automatically when **S3 Versioning** is enabled.

---

## Key Capabilities

* **Durability & Availability**: Designed for **99.999999999% (11 nines) durability** and **99.99% availability** (S3 Standard) by redundantly storing data across at least **3 Availability Zones**.
* **Versioning**: Retains multiple versions of every object to protect against accidental overwrites and deletions.
* **Lifecycle Policies**: Automatically transition objects between storage classes (e.g., Standard -> Glacier) or expire them after a defined age.
* **Security & Access Control**:
  * **Encryption at Rest**:
    * **SSE-S3** *(default)*: AWS-managed AES-256 keys (`x-amz-server-side-encryption: AES256`).
    * **SSE-KMS**: AWS KMS keys with CloudTrail audit trail and IAM/key-policy control. Enable **S3 Bucket Keys** to generate short-lived bucket-level data keys and reduce KMS API call costs by up to 99%.
    * **DSSE-KMS**: Dual-layer server-side encryption with two independent KMS encryption layers for strict regulatory compliance.
    * **SSE-C**: Customer-provided encryption keys sent in HTTPS headers with every request (AWS never stores the key).
  * **Encryption in Transit**: HTTPS (**SSL/TLS**) — enforce via a bucket policy denying `aws:SecureTransport: false`.
  * **Access Control**: **IAM policies**, **S3 Bucket Policies**, **Block Public Access**, and **S3 Object Ownership** (**`Bucket Owner Enforced`** is the recommended default—disables legacy **ACLs** so the bucket owner automatically owns all objects uploaded by other accounts).
* **Monitoring & Auditing**: Integrates with **AWS CloudTrail** (management and object-level data events), **Amazon CloudWatch**, and **S3 Server Access Logs** *(never store access logs in the **same bucket** being logged—it causes an infinite logging loop)*.

---

## Bucket Types: General Purpose vs. Directory Buckets

* **General Purpose Buckets**: The default S3 bucket type. Stores objects in a flat namespace (using `/` prefixes for visual grouping), spans multiple AZs, and supports most S3 storage classes (Standard, IA, Intelligent-Tiering, Glacier, etc.).
* **Directory Buckets**: Purpose-built for the **S3 Express One Zone** storage class. Stores data in a **single Availability Zone** with a true hierarchical directory structure for **single-digit millisecond latency** and high-throughput compute workloads (bucket names use the suffix `--<azid>--x-s3`).

---

## WORM Compliance: S3 Object Lock vs. S3 Glacier Vault Lock

### S3 Object Lock *(for S3 Buckets)*

Prevents object versions from being deleted or overwritten (Write-Once-Read-Many) for compliance or backup protection (requires Versioning enabled):

* **Governance Mode**: Users cannot overwrite or delete an object version unless granted the explicit `s3:BypassGovernanceRetention` IAM permission.
* **Compliance Mode**: **No one**—not even the AWS account root user—can delete or overwrite the object version until the retention period expires.
* **Legal Hold**: Indefinitely prevents deletion or overwrite independently of retention periods until explicitly removed by an authorized user.

### S3 Glacier Vault Lock *(for Legacy S3 Glacier Vaults)*

Enforces immutable compliance retention policies on legacy **Amazon S3 Glacier vaults** using a JSON Vault Lock policy. You can validate the policy in test mode before permanently locking it—once locked, it cannot be changed or deleted.

---

## Core Exam Features (SAA-C03)

* **S3 Block Public Access**: Account- and bucket-level guardrails that override bucket policies and ACLs to block unintended public access (enabled by default on new buckets).
* **S3 Replication (CRR & SRR)**:
  * **Cross-Region Replication (CRR)** and **Same-Region Replication (SRR)** asynchronously replicate new objects between buckets (requires **Versioning** enabled on both source and destination buckets and an IAM replication role).
  * Does not replicate existing objects automatically—use **S3 Batch Replication** for pre-existing objects.
  * Can replicate delete markers (optional) and objects encrypted with SSE-S3 or SSE-KMS (with KMS permissions configured).
* **S3 Presigned URLs**: Time-limited URLs generated using an IAM user/role's credentials to grant temporary `GET` (download) or `PUT` (upload) access to private objects without making the bucket public.
* **S3 Transfer Acceleration**: Accelerates long-distance uploads/downloads to S3 by routing traffic through the nearest **CloudFront Edge Location** over the AWS global backbone network.
* **S3 Event Notifications**: Triggers downstream workflows on object events (`s3:ObjectCreated:*`, `s3:ObjectRemoved:*`, etc.) to **Amazon SNS**, **Amazon SQS**, **AWS Lambda**, or **Amazon EventBridge**.
* **S3 Static Website Hosting & CORS**: Hosts static HTML/CSS/JS sites directly from S3 (supports HTTP only; pair with **CloudFront** for HTTPS and custom domains). Configure **CORS** rules when web apps on another origin fetch S3 assets.
* **S3 Access Points**: Named network endpoints with dedicated IAM/resource policies to simplify managing access for shared datasets (e.g., separate permissions for analytics vs. finance teams on the same bucket).
* **S3 Multi-Region Access Points (MRAP)**: Single global endpoint backed by **AWS Global Accelerator** that dynamically routes S3 requests to the lowest-latency bucket across Regions (paired with S3 Cross-Region Replication for active-active multi-Region storage).
* **Byte-Range Fetches**: Parallelize downloads of large S3 objects (or read only a file header) by requesting specific byte ranges via HTTP `Range` headers.
* **S3 Storage Lens & S3 Inventory**: **Storage Lens** provides organization-wide storage usage, cost optimization, and security metrics; **S3 Inventory** generates scheduled CSV/Parquet reports listing objects and metadata (e.g., encryption status) without expensive `ListObjects` scans.
* **S3 Requester Pays**: Shifts data transfer and request costs from the bucket owner to the requester (requires authenticated AWS requests; anonymous access is not allowed).

> **Info:** **S3 Select / Glacier Select** (closed to new customers July 2024) and **S3 Object Lambda** (closed to new customers Nov 2025) are in maintenance mode—AWS recommends **Amazon Athena** for querying S3 data and **CloudFront / Lambda** for dynamic object transformations.
