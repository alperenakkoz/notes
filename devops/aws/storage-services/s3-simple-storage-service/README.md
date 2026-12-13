# Amazon S3 (Simple Storage Service)

**Amazon S3** is a scalable, high-durability **object storage** service that stores data as objects inside globally uniquely named **buckets**.

## Buckets & Objects

* **Bucket**: Logical container created in a specific AWS Region with a **globally unique DNS-compliant name** across all AWS accounts. Can store an unlimited number of objects.
* **Object**: Consists of:
  * **Data**: `0 bytes` to **`5 TB`** max per object (objects larger than **5 GB** must use **Multipart Upload**).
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
  * **Encryption at Rest**: Server-Side Encryption (**SSE-S3** enabled by default, **SSE-KMS**, **SSE-C**).
  * **Encryption in Transit**: HTTPS (**SSL/TLS**).
  * **Access Control**: **IAM policies**, **S3 Bucket Policies**, **Block Public Access**, and legacy **ACLs** (disabled by default).
* **Monitoring & Auditing**: Integrates with **AWS CloudTrail** (management and object-level data events), **Amazon CloudWatch**, and **S3 Server Access Logs**.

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
