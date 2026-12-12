# Compute storage



| **Feature**                           | **Amazon EBS (Elastic Block Store)**                                       | **Instance Store (Ephemeral Storage)**                                  |
| ------------------------------------- | -------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| **Persistence**                       | Persistent across stop/reboot; optionally persists after termination       | Non-persistent; data lost on stop, termination, or host failure         |
| **Data Durability**                   | High (designed for 99.999% durability)                                     | None; storage is physically tied to the host                            |
| **Lifecycle Bound to Instance**       | No – volumes can outlive the instance                                      | Yes – tied to the lifetime of the instance                              |
| **Attach/Detach Support**             | Can detach and reattach to other instances in the same AZ                  | Not detachable                                                          |
| **Snapshots (Backups)**               | Supported – snapshots stored in S3                                         | Not supported                                                           |
| **Boot Volume Support**               | Common for root volume                                                     | Rare; only certain instance types (e.g., older generations) support it  |
| **Volume Size Flexibility**           | Configurable (1 GiB to 16 TiB)                                             | Fixed – size and number are determined by instance type                 |
| **Performance Characteristics**       | Varies by volume type (`gp3`, `io2`, etc.); consistent IOPS and throughput | Very high throughput and low latency (local NVMe/SATA)                  |
| **Provisioned IOPS Support**          | Yes – with `io1`, `io2` volume types                                       | No                                                                      |
| **Latency**                           | Higher – network-attached block storage                                    | Lower – local to the physical host                                      |
| **Throughput**                        | Configurable and scalable with volume type                                 | High – limited only by physical disk                                    |
| **Encryption Support**                | Fully supported with AWS KMS (at rest + in-transit)                        | Not supported by AWS – must use OS/file-level encryption                |
| **Multi-Volume Support**              | Yes – multiple EBS volumes can be attached per instance                    | Limited – fixed number based on instance type                           |
| **Availability**                      | Available on nearly all instance types                                     | Available only on select instance types (e.g., `i3`, `d2`, `z1d`, etc.) |
| **Pricing Model**                     | Charged separately (per GB, provisioned IOPS, throughput)                  | Included in instance price (no separate billing)                        |
| **Cost Efficiency**                   | Better for long-term storage and flexibility                               | Better for high-speed temporary storage needs                           |
| **Attachable Across Instances**       | Yes – can move volumes across instances (in same AZ)                       | No – tied to a single host and instance                                 |
| **AZ Bound**                          | Yes – must be in same Availability Zone as instance                        | Yes – tied to the host in one AZ                                        |
| **Usable After Instance Termination** | Yes – if `DeleteOnTermination` flag is set to false                        | No – data deleted immediately                                           |
| **Scaling/Resizing**                  | Can resize volume, change type, modify IOPS                                | Cannot resize or reconfigure                                            |
| **Root Device Name**                  | Typically `/dev/xvda` or `/dev/sda1`                                       | Similar, but depends on instance                                        |
| **Block Device Mapping Support**      | Fully configurable                                                         | Limited to instance defaults                                            |
| **Use in AMIs**                       | Snapshots used in AMI creation (root + attached volumes)                   | Cannot be included in AMIs                                              |
| **Migration Support**                 | Volumes can be migrated, copied across AZs or Regions (via snapshots)      | Cannot migrate; host-specific                                           |
| **Backup Integration**                | Integrates with AWS Backup and third-party tools                           | Not supported                                                           |
| **Best Use Cases**                    | Databases, file systems, boot volumes, persistent workloads                | Caching, temporary data, scratch space, fast ephemeral compute          |
