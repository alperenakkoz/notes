# AWS Storage Services

## 1. File Storage

Stores and manages data in a hierarchical structure of directories and files, supporting shared concurrent access over standard file protocols (NFS/SMB).

* **Amazon EFS (Elastic File System)**: Serverless, elastic NFS file storage for Linux workloads.
* **Amazon FSx**: Fully managed third-party file systems (Windows File Server, Lustre, NetApp ONTAP, OpenZFS).

---

## 2. Block Storage

Stores data in fixed-size blocks that can be independently addressed—ideal for low-latency, high-performance workloads.

* **Use Cases**: Relational/NoSQL databases, EC2 boot and data volumes, latency-sensitive transactional apps.
* **AWS Service**: **Amazon EBS (Elastic Block Store)** (and ephemeral **EC2 Instance Store**).

---

## 3. Object Storage

Stores data as objects (data + metadata + unique key) in a flat namespace with virtually unlimited scalability.

* **Use Cases**: Media assets, backups, data lakes/analytics, archival, static website hosting.
* **AWS Service**: **Amazon S3 (Simple Storage Service)** (including **S3 Glacier** archival storage classes).
