# Amazon FSx

**Amazon FSx** provides fully managed, high-performance, feature-rich third-party file systems in AWS supporting multiple protocols.

## Supported File Systems

| File System | Protocols | Key Exam Characteristics |
| --- | --- | --- |
| **FSx for Windows File Server** | SMB (NTFS) | Native Windows shares, Active Directory integration, DFS, Multi-AZ, SSD/HDD options |
| **FSx for Lustre** | POSIX (Lustre) | Ultra-high throughput (hundreds of GB/s) & sub-ms latency for **HPC / ML**; native bidirectional **S3 integration**. **Scratch** (temporary, unreplicated, max speed) vs. **Persistent** (replicated within AZ, long-term). |
| **FSx for NetApp ONTAP** | NFS, SMB, iSCSI | Multi-protocol enterprise storage (Linux, Windows, macOS), snapshots, cloning, deduplication, compression, automatic tiering |
| **FSx for OpenZFS** | NFS (v3, v4, v4.1, v4.2) | Drop-in migration for on-premises Linux ZFS workloads; sub-ms latency, up to 1M IOPS, instant copy-on-write snapshots |

---

## Amazon FSx for Windows File Server (WFS)

* Native **SMB** protocol support and full Windows NTFS compatibility.
* Consistent sub-millisecond latencies with **SSD** or **HDD** storage options.
* Seamless integration with **Microsoft Active Directory** (AWS Managed Microsoft AD or self-managed AD).
* Accessible from **Amazon EC2**, **Amazon WorkSpaces**, **Amazon AppStream 2.0**, and existing **VMware Cloud on AWS** environments *(note: VMware Cloud on AWS is no longer resold by AWS since April 2024 and is managed through Broadcom)*.

Source: [Choosing an Amazon FSx File System](https://aws.amazon.com/fsx/when-to-choose-fsx/)
