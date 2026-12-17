# Compute Storage

EC2 supports two primary block storage options: **Amazon EBS** (network-attached, persistent block storage) and **Instance Store** (physically attached, ephemeral local storage).

## Persistence, Durability & Lifecycle

| Feature | Amazon EBS (Elastic Block Store) | Instance Store (Ephemeral Storage) |
| --- | --- | --- |
| **Persistence** | Persists across stop/reboot; optionally persists after termination | Non-persistent; data **lost** on stop, hibernation, termination, or host failure |
| **Data Durability** | High (**99.8%–99.9%** for `gp3`/`gp2`; **99.999%** for `io2`) | None; physically tied to the underlying host |
| **Lifecycle Bound to Instance** | **No** — volumes can outlive the instance | **Yes** — tied to the instance's lifecycle |
| **Survives Termination** | **Yes**, if `DeleteOnTermination` is set to `false` | **No** — data is wiped immediately |
| **Attach / Detach** | Can detach and reattach to another instance in the **same AZ** | Not detachable |
| **AZ Bound** | **Yes** — must be in the same AZ as the instance | **Yes** — physically bound to the host in one AZ |

## Performance, Sizing & Availability

| Feature | Amazon EBS (Elastic Block Store) | Instance Store (Ephemeral Storage) |
| --- | --- | --- |
| **Volume Size** | Configurable: **1 GiB–16 TiB** (`gp3`, `gp2`, `io1`, `st1`, `sc1`); up to **64 TiB** (`io2` Block Express) | Fixed size and count per instance type |
| **Performance** | Configurable IOPS and throughput based on volume type | Very high throughput and ultra-low latency (local NVMe/SSD/HDD) |
| **Provisioned IOPS** | **Yes** (`io1`, `io2`, `gp3`) | **No** |
| **Latency** | Higher (network-attached block storage) | Lower (physically attached to host) |
| **Scaling / Resizing** | **Elastic Volumes**: resize, change type, or modify IOPS online | Cannot resize or reconfigure |
| **Multi-Volume Support** | **Yes** — multiple volumes per instance | Fixed number based on instance type |
| **Availability** | Available on nearly all instance types | Only on select instance types (e.g., `i3`, `i4i`, `d2`, `c5d`, `m5d`) |
| **Boot Volume Support** | Standard choice for root volumes | Supported only on select instance types |
| **Root Device Name** | Typically `/dev/xvda`, `/dev/sda1`, or `/dev/nvme0n1` | Varies by instance type |

## Backups, Security, Migration & Pricing

| Feature | Amazon EBS (Elastic Block Store) | Instance Store (Ephemeral Storage) |
| --- | --- | --- |
| **Snapshots (Backups)** | Supported (stored in Amazon S3) | Not supported |
| **Backup Integration** | Integrates with **AWS Backup** and third-party tools | Not supported |
| **Use in AMIs** | EBS snapshots used for EBS-backed AMIs | Used for instance store-backed AMIs (bundled in S3; uncommon) |
| **Migration** | Copy across AZs or Regions via snapshots | Cannot migrate; host-specific |
| **Encryption** | AWS KMS encryption at rest and in transit | Nitro NVMe volumes are automatically encrypted at rest with ephemeral hardware keys; older non-NVMe requires OS-level encryption |
| **Pricing** | Billed separately (per GB-month, provisioned IOPS, throughput) | Included in the instance price |
| **Best Use Cases** | Databases, boot volumes, persistent file systems | Caches, buffers, scratch space, temporary high-IOPS workloads |

> **Warning:** Never store irreplaceable data on an **Instance Store** volume without external replication—data is permanently lost upon stop, hibernation, termination, or underlying host failure.
