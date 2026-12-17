# Amazon File Cache

**Amazon File Cache** (managed under the Amazon FSx console) is a fully managed, high-speed, **temporary POSIX cache** that accelerates cloud-bursting and compute-intensive workloads across dispersed datasets.

## Architecture Flow

```text
On-Premises NFS File Systems ──┐
AWS File Systems             ──┼──▶ [ Amazon File Cache (POSIX, sub-ms) ] ──▶ EC2 / ECS / EKS
Amazon S3 Buckets            ──┘                                             (AWS Batch / Thinkbox Deadline)
```

---

## Key Capabilities

* **Unified High-Speed View**: Presents data stored across **on-premises NFS file systems**, **AWS file systems**, and **Amazon S3 buckets** as a single high-throughput, sub-millisecond-latency file system.
* **Temporary Cache Semantics**: Designed as a high-speed scratch/caching layer for cloud-bursting rather than permanent primary storage.

## Supported Compute, OS & Integrations

* **Compute Access**: Mountable from **Amazon EC2**, **Amazon ECS**, and **Amazon EKS**.
* **Supported Linux Distributions**: Amazon Linux / Amazon Linux 2, RHEL, CentOS, Rocky Linux, and Ubuntu.
* **Workload Integrations**: Integrates with **AWS Batch** (via EC2 Launch Templates) and **AWS Thinkbox Deadline** for scaling creative rendering and HPC pipelines.

---

Source: [Amazon File Cache Documentation](https://docs.aws.amazon.com/fsx/latest/FileCacheGuide/what-is.html)
