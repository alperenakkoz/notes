# Amazon EFS (Elastic File System)

**Amazon Elastic File System (EFS)** is a serverless, fully managed, elastic **NFSv4** file storage service for AWS compute services and on-premises resources.

* Automatically grows (up to petabytes) and shrinks as files are added or removed—pay only for storage used (Standard storage starts around \$0.30/GB-month).
* Can be mounted concurrently by thousands of **Amazon EC2** instances (plus **ECS**, **EKS**, **AWS Fargate**, and **AWS Lambda**) via **mount targets** across VPC subnets.
* Designed primarily for **Linux** workloads (also supports [EC2 macOS](https://docs.aws.amazon.com/efs/latest/ug/mounting-fs-mount-helper-ec2-mac.html) instances; not supported on Windows).

---

## EFS Client (`amazon-efs-utils`)

[`amazon-efs-utils`](https://github.com/aws/efs-utils) is an open-source collection of Amazon EFS tools that includes the **EFS mount helper** and CloudWatch mount-status monitoring.

```bash
# Install on Amazon Linux 2 / AL2023
sudo yum install -y amazon-efs-utils
```

> **Info:** The EFS mount helper provides the `efs` file system type for standard Linux `mount` and `/etc/fstab` entries, supporting TLS encryption in transit, IAM authorization, EFS Access Points, and automatic remount on reboot (always include `_netdev` in `/etc/fstab` so the instance doesn't hang on boot).

### Mounting Examples

```bash
# Using file system DNS name
sudo mount -t efs -o tls fs-example.efs.us-west-2.amazonaws.com:/ /mnt/efs

# Using file system ID
sudo mount -t efs -o tls fs-12345678:/ /mnt/efs

# Using mount target IP and an EFS Access Point
sudo mount -t efs -o tls,accesspoint=fsap-12345678 203.0.113.25:/ /mnt/efs
```

### Default Recommended Mount Options

* `nfsvers=4.1` (Linux) / `nfsvers=4.0` + `mountport=2049` (EC2 Mac)
* `rsize=1048576`, `wsize=1048576`: Maximum read/write buffer size (1 MiB) for optimal throughput.
* `hard`: Retries NFS requests indefinitely on timeout to preserve data integrity.
* `timeo=600` (60s timeout) and `retrans=2` (2 retries before recovery).
* `noresvport`: Uses a new non-privileged TCP source port after network reconnection for uninterrupted availability.

---

## EFS Storage Classes & Redundancy

EFS supports **Regional** (Multi-AZ) and **One Zone** (single-AZ, lower cost for dev/test or recreatable data) file systems, with three storage tiers managed via Lifecycle Policies:

1. **Standard**: Frequently accessed active files with lowest latency and no retrieval fees.
2. **Infrequent Access (IA)**: Lower storage cost for files accessed infrequently (e.g., once a quarter); incurs per-GB data retrieval fees.
3. **Archive**: Lowest-cost tier for long-lived, rarely accessed data (accessed a few times per year or less).

---

## Performance Modes, Throughput Modes & Access Points (SAA-C03)

* **Throughput Modes**:
  * **Elastic** *(recommended default)*: Automatically scales throughput up and down to match workload spikes—pay only for data read/written (best for unpredictable workloads).
  * **Bursting**: Throughput scales proportionally with file system storage size (uses burst credits).
  * **Provisioned**: Explicitly specify fixed throughput (MiB/s) independent of stored data size.
* **Performance Modes** *(set at creation)*:
  * **General Purpose** *(default)*: Lowest per-operation latency (web servers, CMS, home directories).
  * **Max I/O**: Higher aggregate IOPS/throughput for tens to thousands of concurrent EC2 instances, with slightly higher latency (big data, media processing).
* **EFS Access Points**: Application-specific entry points into an EFS file system that enforce a specific POSIX user/group identity and root directory—ideal for isolating **ECS**, **EKS**, and **AWS Lambda** workloads sharing one file system.

---

## Encryption & Backup

* **Encryption at Rest**: Enabled at file system creation using **AWS KMS** (AWS managed or customer managed keys).
* **Encryption in Transit**: Enforced via **TLS** when mounting with `-o tls` (via `amazon-efs-utils`).
* **Backups & Replication**:
  * **EFS Replication**: Managed, continuous asynchronous replication to a read-only destination EFS file system in the **same or another AWS Region** (typical RPO < 15 minutes) for disaster recovery.
  * **AWS Backup** *(recommended)*: Fully managed automated schedules, cross-Region/cross-account copies, and item-level or full restores.
  * **AWS DataSync / EFS-to-EFS / Amazon S3**: Sync or archive EFS data to another EFS file system or Amazon S3 / S3 Glacier.

Source: [Amazon EFS Pricing](https://aws.amazon.com/efs/pricing/)
