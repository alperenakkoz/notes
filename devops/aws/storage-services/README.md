# AWS Storage Services

AWS organizes core cloud storage into three primary paradigms: **Block**, **File**, and **Object** storage. Choosing the right service depends on how your application accesses data, whether multiple compute nodes need concurrent access, and your latency/scale requirements.

## Block vs. File vs. Object Storage

| Dimension | Block Storage | File Storage | Object Storage |
| --- | --- | --- | --- |
| **Data Organization** | Fixed-size, independently addressable blocks | Hierarchical directories and files | Objects (data + metadata + unique key) in a flat namespace |
| **Access Protocol / Interface** | Raw block device attached to OS (NVMe / virtual disk) | Standard file protocols (**NFS**, **SMB**, **Lustre**) | HTTP/HTTPS REST API |
| **Concurrent Multi-Host Sharing** | Primarily single EC2 instance (except EBS Multi-Attach with cluster-aware FS) | Shared concurrent access across many compute instances | Virtually unlimited concurrent access globally |
| **Best Use Cases** | Relational/NoSQL databases, EC2 boot & data volumes, latency-sensitive transactional apps | Shared Linux/Windows file shares, CMS, container persistent volumes, HPC | Media assets, backups, data lakes/analytics, archival, static website hosting |
| **AWS Services** | **Amazon EBS**, **EC2 Instance Store** (ephemeral) | **Amazon EFS**, **Amazon FSx** | **Amazon S3** (including **S3 Glacier** classes) |

---

## 1. Block Storage

Stores data in fixed-size blocks that can be independently addressed—ideal for low-latency, high-performance workloads.

* **Amazon EBS (Elastic Block Store)**: Persistent, network-attached block storage volumes for Amazon EC2.
* **EC2 Instance Store**: Ephemeral, physically attached local disk storage for temporary scratch data, caches, and buffers.

---

## 2. File Storage

Stores and manages data in a hierarchical structure of directories and files, supporting shared concurrent access over standard file protocols (NFS/SMB).

* **Amazon EFS (Elastic File System)**: Serverless, elastic **NFS** file storage for Linux workloads.
* **Amazon FSx**: Fully managed third-party file systems (**Windows File Server**, **Lustre**, **NetApp ONTAP**, and **OpenZFS**).

---

## 3. Object Storage

Stores data as objects (data + metadata + unique key) in a flat namespace with virtually unlimited scalability.

* **Amazon S3 (Simple Storage Service)**: Highly durable, globally accessible object storage with tiered storage classes ranging from millisecond access to **S3 Glacier** archival tiers.
