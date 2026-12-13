# Backup Types

Source: [AWS — The Difference Between Incremental, Differential, and Other Backups](https://aws.amazon.com/compare/the-difference-between-incremental-differential-and-other-backups/)

| Backup Type | Data Copied | Backup Speed | Storage Space | Restoration Speed |
| --- | --- | --- | --- | --- |
| **Active full** | Copies all data. | Slow. | Substantial. | Fast (single backup set). |
| **Incremental** | Copies only data changed since the last backup (full or incremental). | Faster than differential. | Smaller than differential. | Slower than differential; requires the last full backup plus every subsequent incremental backup. |
| **Differential** | Copies all data changed since the last full backup. | Slower than incremental, faster than active full. | Grows with each subsequent backup. | Faster than incremental; requires only the last full backup and the latest differential backup. |
| **Synthetic full** | Copies incremental changes, then consolidates them with the last full backup on the backup server to build a new full backup. | Faster than active full (only incremental data is transferred). | Similar to active full. | Similar to active full. |
| **Incremental forever** | Creates one initial full backup, followed exclusively by incremental backups managed by a backup server. | Faster than synthetic full (never runs subsequent full backups). | Uses less space than active and synthetic full. | Fast when the backup server maintains virtual full images/indexes; otherwise slower to reconstruct. |
