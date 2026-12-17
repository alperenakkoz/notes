# Amazon EBS (Elastic Block Store)

**Amazon Elastic Block Store (EBS)** provides scalable, persistent, network-attached block storage volumes for **Amazon EC2 instances**. Data persists independently of the EC2 instance lifecycle and is automatically replicated within its Availability Zone (AZ) to protect against hardware failure.

## Performance Terminology

* **IOPS** *(Input/Output Operations Per Second)*: Rate of small, non-contiguous read/write operations.
* **Throughput**: Rate of data transfer to/from the volume (measured in MiB/s).
* **Bandwidth**: Maximum capacity of the network pipe carrying data (*Bandwidth = pipe; Throughput = water flowing through it*).

---

## EBS Volume Types: SSD vs. HDD

EBS offers **SSD-backed** volumes (optimized for transactional workloads and IOPS) and **HDD-backed** volumes (optimized for large sequential workloads and throughput).

### SSD-Backed Volumes (Bootable, Transactional & Random I/O)

* **General Purpose SSD (`gp3`, `gp2`)**: Balanced price and performance. `gp3` is **up to 20% cheaper per GB** than `gp2` and lets you provision IOPS and throughput independently without scaling volume size.
* **Provisioned IOPS SSD (`io2 Block Express`, `io1`)**: Sustained high IOPS and sub-millisecond latency for mission-critical databases.

> **Note:** All `io2` volumes created after **November 21, 2023** are automatically provisioned as **io2 Block Express** volumes.

| Feature | `gp3` *(Recommended)* | `gp2` | `io2 Block Express` | `io1` |
| --- | --- | --- | --- | --- |
| **Category** | General Purpose SSD | General Purpose SSD | Provisioned IOPS SSD | Provisioned IOPS SSD |
| **Use Case** | General workloads, boot volumes, dev/test, medium DBs (better price/flexibility) | General workloads, boot volumes, dev/test, medium DBs | Sub-ms latency, > 64,000 IOPS or > 1,000 MiB/s | I/O-intensive DBs needing > 16,000 IOPS |
| **Durability** | 99.8% – 99.9% | 99.8% – 99.9% | **99.999%** | 99.8% – 99.9% |
| **Volume Size** | 1 GiB – 16 TiB | 1 GiB – 16 TiB | 4 GiB – **64 TiB** | 4 GiB – 16 TiB |
| **Max IOPS** | 16,000 | 16,000 | **256,000** | 64,000 |
| **Max Throughput** | 1,000 MiB/s | 250 MiB/s | **4,000 MiB/s** | 1,000 MiB/s |
| **Burst Credits?** | No | Yes (`BurstBalance`) | No | No |
| **EBS Multi-Attach** | No | No | Yes | Yes |
| **NVMe Reservations** | No | No | Yes | No |
| **Boot Volume** | Yes | Yes | Yes | Yes |

### HDD-Backed Volumes (Sequential & Throughput-Intensive)

* **Throughput Optimized HDD (`st1`)**: Low-cost magnetic volume for frequently accessed, throughput-intensive workloads (big data, log processing).
* **Cold HDD (`sc1`)**: Lowest-cost magnetic volume for infrequently accessed sequential workloads.
* **Magnetic (`standard`)**: Previous-generation HDD.

| Feature | Throughput Optimized HDD (`st1`) | Cold HDD (`sc1`) | Magnetic (`standard`) |
| --- | --- | --- | --- |
| **Use Case** | Big data, data warehouses, log processing | Infrequently accessed sequential data at lowest cost | Legacy infrequently accessed workloads |
| **Durability** | 99.8% – 99.9% | 99.8% – 99.9% | N/A |
| **Volume Size** | 125 GiB – 16 TiB | 125 GiB – 16 TiB | 1 GiB – 1 TiB |
| **Max IOPS** | 500 (1 MiB I/O) | 250 (1 MiB I/O) | 40 – 200 |
| **Max Throughput** | 500 MiB/s | 250 MiB/s | 40 – 90 MiB/s |
| **EBS Multi-Attach** | No | No | No |
| **Boot Volume** | **No** | **No** | Yes |

> **Tip:** See also [EC2 Instance Store vs. EBS comparison](../ec2/compute-storage.md).

---

## EBS Multi-Attach

Allows attaching a single **`io1`** or **`io2`** volume to up to **16 Nitro-based EC2 instances simultaneously** within the **same Availability Zone**.

> **Warning:** Multi-Attach requires a **cluster-aware file system**—standard file systems like XFS or ext4 are not safe for concurrent multi-host writes.

---

## EBS Snapshots & Lifecycle Management

**EBS Snapshots** are point-in-time, **incremental** backups of EBS volumes stored durably in Amazon S3 (managed via the EBS API, not directly visible in your S3 buckets).

### Core Snapshot Capabilities

* **AMI Creation**: Create Amazon Machine Images (AMIs) from snapshots to launch identical EC2 instances.
* **Cross-Region & Cross-AZ Copy**: Copy snapshots to other Regions for disaster recovery or migration, or restore volumes in any AZ.
* **Volume Initialization (Pre-Warming)**: Blocks on volumes restored from snapshots load lazily from S3 on first read; use **EBS Fast Snapshot Restore (FSR)** or read all blocks to pre-warm for immediate full performance.

### Snapshot Management & Cost Protection Features

| Feature | Purpose | Key Details |
| --- | --- | --- |
| **Amazon Data Lifecycle Manager (DLM)** | Automated backup scheduling | Automates scheduled creation, retention, and deletion of EBS snapshots and EBS-backed AMIs |
| **EBS Snapshot Archive** | Cold storage cost savings | Moves full snapshots rarely needed to a cold tier (**up to 75% cheaper**); **90-day** min retention; restore takes **24 to 72 hours** |
| **Recycle Bin** | Accidental deletion protection | Retention rules move deleted snapshots/AMIs into a Recycle Bin (**1 day to 1 year**) instead of permanently deleting them immediately |

---

## EBS Encryption

Transparently encrypts data at rest (volumes, snapshots, AMIs) and in transit (between EC2 and EBS) using **AWS KMS** (AWS managed or customer managed keys) with negligible performance impact.

* Supported on **all** EBS volume types.
* Snapshots of encrypted volumes—and volumes restored from encrypted snapshots—are automatically encrypted.
* **Encrypting an existing unencrypted volume**: Take a snapshot → copy it with encryption enabled → create a new volume from the encrypted snapshot.

---

## Key CloudWatch Metrics for EBS

| Metric | What It Measures | Operational Signal |
| --- | --- | --- |
| **`VolumeReadOps` / `VolumeWriteOps`** | Read and write I/O operations over a period | IOPS activity |
| **`VolumeReadBytes` / `VolumeWriteBytes`** | Bytes read from or written to the volume | Throughput utilization |
| **`VolumeQueueLength`** | Number of I/O operations waiting to be processed | Sustained high values indicate an **I/O bottleneck** |
| **`VolumeIdleTime`** | Time the volume spent with no active I/O | Helps spot unused or over-provisioned volumes |
| **`VolumeThroughputPercentage`** | Percentage of provisioned throughput delivered | Key metric for `io1`, `io2`, `st1`, and `sc1` |
| **`BurstBalance`** | Remaining burst credit percentage | Applies to **`gp2`**, **`st1`**, and **`sc1`** (`gp3` does not use burst credits) |
| **`VolumeTotalReadTime` / `VolumeTotalWriteTime`** | Total time spent on read/write operations | Used to calculate average read/write latency |
