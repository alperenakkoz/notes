# Amazon FSx

**Amazon FSx** provides fully managed, high-performance, feature-rich third-party file systems in AWS supporting multiple protocols and enterprise storage engines.

## FSx File System Comparison

| File System | Protocols | Primary OS / Ecosystem | Key Characteristics & Exam Signals |
| --- | --- | --- | --- |
| **FSx for Windows File Server** | **SMB** (NTFS) | Windows | Native Windows shares, Active Directory integration, DFS, Single-AZ / Multi-AZ, SSD & HDD options |
| **FSx for Lustre** | **POSIX** (Lustre) | Linux (HPC / ML) | Ultra-high throughput (hundreds of GB/s), sub-ms latency, native bidirectional **S3 integration**; **Scratch** vs. **Persistent** |
| **FSx for NetApp ONTAP** | **NFS, SMB, iSCSI** | Linux, Windows, macOS | Multi-protocol enterprise SAN/NAS, snapshots, cloning, deduplication, compression, automatic tiering |
| **FSx for OpenZFS** | **NFS** (v3, v4, v4.1, v4.2) | Linux (ZFS) | Drop-in migration for on-premises ZFS workloads; sub-ms latency, up to **1M IOPS**, instant copy-on-write snapshots |

---

## 1. Amazon FSx for Windows File Server (WFS)

* Native **SMB** protocol support and full **Windows NTFS** compatibility (ACLs, shadow copies, DFS).
* Consistent sub-millisecond latencies with **SSD** or **HDD** storage options.
* Seamless integration with **Microsoft Active Directory** (AWS Managed Microsoft AD or self-managed AD).
* Accessible from **Amazon EC2**, **Amazon WorkSpaces**, **Amazon AppStream 2.0**, and existing **VMware Cloud on AWS** environments.

> **Note:** VMware Cloud on AWS is no longer resold by AWS since April 2024 and is managed through Broadcom.

### Deployment Options: Single-AZ vs. Multi-AZ

* **Single-AZ**: Lower cost, ideal for dev/test workloads.
* **Multi-AZ**: Production high availability with synchronous replication across AZs and automatic failover.

---

## 2. Amazon FSx for Lustre

Built for compute-intensive **HPC**, machine learning, financial modeling, and video processing workloads requiring hundreds of GB/s of throughput and sub-millisecond latency.

### Scratch vs. Persistent File Systems

| Feature | Scratch File System | Persistent File System |
| --- | --- | --- |
| **Replication** | Unreplicated (data not preserved on server failure) | Replicated within the same AZ (self-healing) |
| **Throughput** | Maximum burst speed at lower cost | Sustained high throughput for long-term workloads |
| **Best For** | Temporary short-term processing | Long-term storage and active HPC/ML workloads |

### Native Amazon S3 Integration

```text
Amazon S3 Bucket ◀──[Data Repository Associations]──▶ FSx for Lustre ◀──▶ EC2 / EKS / AWS Batch
```

* Links directly to an **Amazon S3 bucket** via **Data Repository Associations**.
* Lazy-loads S3 objects into the Lustre file system on first access and writes processed HPC/ML output back to S3.

---

## 3. Amazon FSx for NetApp ONTAP

* Fully managed multi-protocol (**NFS**, **SMB**, **iSCSI**) enterprise storage accessible simultaneously from **Linux**, **Windows**, and **macOS**.
* Supports enterprise NetApp features: point-in-time **snapshots**, instant **cloning**, **deduplication**, **compression**, and **automatic storage tiering**.

---

## 4. Amazon FSx for OpenZFS

* Drop-in replacement for migrating on-premises Linux **ZFS** workloads to AWS without modifying applications.
* Supports **NFS (v3, v4, v4.1, v4.2)** with sub-millisecond latency, **up to 1 million IOPS**, and instant copy-on-write snapshots.

---

## Quick AWS Storage Decision Guide (SAA-C03)

| Requirement | Choose |
| --- | --- |
| Single EC2 instance block storage / OS boot / DB disk | **Amazon EBS** (or Instance Store for ephemeral scratch) |
| Shared Linux NFS storage across Multi-AZ EC2 / ECS / EKS / Lambda | **Amazon EFS** |
| Shared Windows SMB file server with Active Directory & NTFS | **Amazon FSx for Windows File Server** |
| Ultra-fast HPC / ML parallel file system synced with S3 | **Amazon FSx for Lustre** |
| Multi-protocol (NFS / SMB / iSCSI) enterprise SAN/NAS migration | **Amazon FSx for NetApp ONTAP** |
| Drop-in Linux ZFS migration with up to 1M IOPS | **Amazon FSx for OpenZFS** |
| Global object storage, static websites, backups, data lakes | **Amazon S3** |

---

Source: [Choosing an Amazon FSx File System](https://aws.amazon.com/fsx/when-to-choose-fsx/)
