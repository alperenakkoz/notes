# Backup Types

Choosing a backup strategy involves balancing **backup speed**, **storage efficiency**, and **recovery time (RTO)** / **recovery point (RPO)** objectives.

Source: [AWS — The Difference Between Incremental, Differential, and Other Backups](https://aws.amazon.com/compare/the-difference-between-incremental-differential-and-other-backups/)

## Comparison

| Backup Type | Data Copied | Backup Speed | Storage Space | Restoration Speed |
| --- | --- | --- | --- | --- |
| **Active full** | Copies all data. | Slow. | Substantial. | Fast (single backup set). |
| **Incremental** | Copies only data changed since the last backup (full or incremental). | Faster than differential. | Smaller than differential. | Slower than differential; requires the last full backup plus every subsequent incremental backup. |
| **Differential** | Copies all data changed since the last full backup. | Slower than incremental, faster than active full. | Grows with each subsequent backup. | Faster than incremental; requires only the last full backup and the latest differential backup. |
| **Synthetic full** | Copies incremental changes, then consolidates them with the last full backup on the backup server to build a new full backup. | Faster than active full (only incremental data is transferred). | Similar to active full. | Similar to active full. |
| **Incremental forever** | Creates one initial full backup, followed exclusively by incremental backups managed by a backup server. | Faster than synthetic full (never runs subsequent full backups). | Uses less space than active and synthetic full. | Fast when the backup server maintains virtual full images/indexes; otherwise slower to reconstruct. |

## Best Practices

* **3-2-1-1-0 Rule**: Keep **3** copies of your data on **2** different media types, with **1** copy off-site, **1** copy immutable or air-gapped (for ransomware resilience), and **0** unverified errors after automated restore tests.
* **Test restores regularly**: A backup is only reliable if recovery procedures are verified end-to-end.

> **Tip:** For most modern workloads, **incremental forever** or **synthetic full** backups provide the best balance between low network/source impact and fast point-in-time recovery.
