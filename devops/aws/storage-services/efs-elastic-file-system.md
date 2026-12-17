# Amazon EFS (Elastic File System)

**Amazon Elastic File System (EFS)** is a serverless, fully managed, elastic **NFSv4** file storage service for AWS compute services and on-premises resources.

* Automatically grows (up to petabytes) and shrinks as files are added or removed—pay only for storage used (Standard storage starts around \$0.30/GB-month).
* Can be mounted concurrently by thousands of **Amazon EC2** instances (plus **ECS**, **EKS**, **AWS Fargate**, and **AWS Lambda**) via **mount targets** across VPC subnets.
* Designed primarily for **Linux** workloads (also supports [EC2 macOS](https://docs.aws.amazon.com/efs/latest/ug/mounting-fs-mount-helper-ec2-mac.html) instances; **not supported on Windows**).

---

## Redundancy & Storage Classes

### File System Redundancy: Regional vs. One Zone

| Feature | Regional (Multi-AZ) | One Zone |
| --- | --- | --- |
| **Availability Zones** | Redundantly stored across multiple AZs | Stored in a single AZ |
| **Cost** | Standard | Lower cost |
| **Best For** | Production workloads requiring high availability | Dev/test, build artifacts, or easily recreatable data |

### Storage Classes (Hot → Cold)

Managed automatically via **EFS Lifecycle Policies**:

| Storage Class | Access Pattern | Latency & Retrieval Fees |
| --- | --- | --- |
| **Standard** | Frequently accessed active files | Lowest latency; **no retrieval fees** |
| **Infrequent Access (IA)** | Files accessed infrequently (e.g., once a quarter) | Lower storage cost; incurs **per-GB retrieval fees** |
| **Archive** | Long-lived, rarely accessed data (a few times per year or less) | Lowest storage cost; incurs retrieval fees |

---

## Performance Modes & Throughput Modes

### Performance Modes *(Set at File System Creation)*

| Performance Mode | Characteristics | Best For |
| --- | --- | --- |
| **General Purpose** *(Default)* | Lowest per-operation latency | Web servers, CMS, home directories, general apps |
| **Max I/O** | Higher aggregate IOPS/throughput for tens to thousands of concurrent EC2 instances, with slightly higher latency | Big data analytics, media processing, parallel workloads |

### Throughput Modes

| Throughput Mode | How Throughput Scales | Best For |
| --- | --- | --- |
| **Elastic** *(Recommended Default)* | Automatically scales throughput up and down to match workload spikes; pay only for data read/written | Unpredictable or spiky workloads |
| **Bursting** | Throughput scales proportionally with file system storage size (uses burst credits) | Workloads where throughput grows with stored data |
| **Provisioned** | Explicitly specify fixed throughput (MiB/s) independent of stored data size | High-throughput workloads with small stored datasets |

---

## Security & Access Control

* **EFS Access Points**: Application-specific entry points into an EFS file system that enforce a specific **POSIX user/group identity** and **root directory**—ideal for isolating **ECS**, **EKS**, and **AWS Lambda** workloads sharing one file system.
* **Encryption at Rest**: Enabled at file system creation using **AWS KMS** (AWS managed or customer managed keys).
* **Encryption in Transit**: Enforced via **TLS** when mounting with `-o tls` (via `amazon-efs-utils`).

---

## Backups & Replication

| Option | How It Works | Best For |
| --- | --- | --- |
| **EFS Replication** | Managed, continuous asynchronous replication to a read-only destination EFS file system in the **same or another AWS Region** (typical **RPO < 15 minutes**) | Disaster recovery with low RPO |
| **AWS Backup** *(Recommended)* | Fully managed automated schedules, cross-Region/cross-account copies, and item-level or full restores | Compliance backups & scheduled retention |
| **AWS DataSync / EFS-to-EFS / Amazon S3** | Sync or archive EFS data to another EFS file system or Amazon S3 / S3 Glacier | Data migration or long-term archival to S3 |

---

## Mounting EFS (`amazon-efs-utils`)

[`amazon-efs-utils`](https://github.com/aws/efs-utils) is an open-source collection of Amazon EFS tools that includes the **EFS mount helper** and CloudWatch mount-status monitoring.

```bash
# Install on Amazon Linux 2 / AL2023
sudo yum install -y amazon-efs-utils
```

> **Note:** The EFS mount helper provides the `efs` file system type for standard Linux `mount` and `/etc/fstab` entries, supporting TLS encryption in transit, IAM authorization, EFS Access Points, and automatic remount on reboot. Always include `_netdev` in `/etc/fstab` so the instance doesn't hang on boot.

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

| Option | Purpose |
| --- | --- |
| `nfsvers=4.1` *(Linux)* / `nfsvers=4.0` + `mountport=2049` *(EC2 Mac)* | Specifies NFSv4 protocol version |
| `rsize=1048576`, `wsize=1048576` | Maximum read/write buffer size (**1 MiB**) for optimal throughput |
| `hard` | Retries NFS requests indefinitely on timeout to preserve data integrity |
| `timeo=600`, `retrans=2` | 60-second timeout and 2 retries before recovery |
| `noresvport` | Uses a new non-privileged TCP source port after network reconnection for uninterrupted availability |

---

Source: [Amazon EFS Pricing](https://aws.amazon.com/efs/pricing/)
