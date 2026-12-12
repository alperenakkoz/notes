# EBS elastic block storage

Amazon **EBS** provides scalable, high-performance block-level storage that can be used with **Amazon EC2 instances**. EBS volumes act like hard drives, but in a virtualized environment. They are persistent storage, meaning they remain available and can retain data even after an EC2 instance is stopped or terminated.

EBS volumes are **network-attached**, which means data is transferred between EC2 instances and EBS over the network, but they can still provide high performance for various workloads such as databases, file systems, and applications.

***

**What is IOPS?**\
IOPS stands for Input/Output Per Second. It is the speed at which **non-contiguous reads and writes** can be performed on a storage medium. High I/O = lots of small, fast reads and writes

**What is Throughput?**\
The data transfer rate to and from the storage medium in megabytes per second.

**What is Bandwidth?**\
Bandwidth is the measurement of the total possible speed of data movement along the network

**Think of Bandwidth = Pipe and Throughput = Water**

***

**Elastic Block Store (EBS)** is a highly available and durable solution for attaching persistent block storage volumes to an **EC2 instance**.

Volumes are automatically replicated within their Availability Zone (AZ) to protect from component failure.

**The types of volumes you can deploy:**

* **General Purpose SSD (gp2)** — for general usage without specific requirements
* **General Purpose SSD (gp3)** — up to 20% lower cost per GB than gp2
* **Provisioned IOPS SSD (io1)** — when you require really fast input & output
* **Provisioned IOPS SSD (io2)** — more durable than io1
* **io2 Block Express** — higher throughput and IOPS and support larger storage capacity
* **Cold HDD (sc1)** — Lowest cost HDD volume for infrequently access workloads
* **Throughput Optimized HDD (st1)** — magnetic drive optimized for quick throughput
* **Magnetic (standard)** — previous generation HDD

{% hint style="info" %}
All io2 volumes created after November 21 2023 are io2 Block Express volumes. You can convert previous io2 to io2 block express.
{% endhint %}

***

<table><thead><tr><th width="106">Feature</th><th width="219">gp2</th><th width="85">gp3</th><th width="160">io1</th><th>io2 Block Express</th></tr></thead><tbody><tr><td><strong>Volume Type</strong></td><td>General Purpose SSD</td><td>General Purpose SSD</td><td>Provisioned IOPS SSD</td><td>Provisioned IOPS SSD</td></tr><tr><td><strong>Use Case</strong></td><td><p>Most general workloads</p><p>• Transactional workloads</p><p>• Virtual desktops</p><p>• Medium-sized, single-instance databases</p><p>• Low-latency interactive applications</p><p>• Boot volumes</p><p>• Development and test environments</p></td><td>Same as gp2</td><td><p>• Workloads that require sustained IOPS performance</p><p>more than 16,000 IOPS</p><p>• I/O-intensive database workloads</p></td><td><p>• Sub-millisecond latency</p><p>• Sustained IOPS performance</p><p>• More than 64,000 IOPS or 1,000 MiB/s throughput</p></td></tr><tr><td><strong>Durability</strong></td><td>99.8% – 99.9%</td><td>99.8% – 99.9%</td><td>99.8% – 99.9%</td><td>99.999%</td></tr><tr><td><strong>Volume Size</strong></td><td>1 GiB – 16 TiB</td><td>1 GiB – 16 TiB</td><td>4 GiB – 16 TiB</td><td>4 GiB – 64 TiB</td></tr><tr><td><strong>Max IOPS</strong></td><td>16,000 (16 KiB I/O)</td><td>16,000 (16 KiB I/O)</td><td>64,000 (16 KiB I/O)</td><td>256,000 (16 KiB I/O)</td></tr><tr><td><strong>Max Throughput</strong></td><td>250 MiB/s</td><td>1,000 MiB/s</td><td>1,000 MiB/s</td><td>4,000 MiB/s</td></tr><tr><td><strong>EBS Multi-attach</strong></td><td>Not Supported</td><td>Not Supported</td><td>Supported</td><td>Supported</td></tr><tr><td><strong>NVMe Reservations</strong></td><td>Not Supported</td><td>Not Supported</td><td>Not Supported</td><td>Supported</td></tr><tr><td><strong>Boot Volume</strong></td><td>Supported</td><td>Supported</td><td>Supported</td><td>Supported</td></tr></tbody></table>

***

<table><thead><tr><th>Feature</th><th width="158">Throughput Optimized HDD</th><th>Cold HDD</th><th>Magnetic</th></tr></thead><tbody><tr><td><strong>Volume Type</strong></td><td>st1</td><td>sc1</td><td>standard</td></tr><tr><td><strong>Use Case</strong></td><td>• Big Data<br>• Data warehouses<br>• Log processing</td><td>• Throughput-oriented storage for data that is infrequently accessed <br>• Lowest storage cost is important</td><td>Workloads where data is infrequently accessed</td></tr><tr><td><strong>Durability</strong></td><td>99.8% – 99.9%</td><td>99.8% – 99.9%</td><td>N/A</td></tr><tr><td><strong>Volume Size</strong></td><td>125 GiB – 16 TiB</td><td>125 GiB – 16 TiB</td><td>1 GiB – 1 TiB</td></tr><tr><td><strong>Max IOPS</strong></td><td>500 (1 MiB I/O)</td><td>250 (1 MiB I/O)</td><td>40–200</td></tr><tr><td><strong>Max Throughput</strong></td><td>500 MiB/s</td><td>250 MiB/s</td><td>40–90 MiB/s</td></tr><tr><td><strong>EBS Multi-attach</strong></td><td>Not Supported</td><td>Not Supported</td><td>N/A</td></tr><tr><td><strong>Boot Volume</strong></td><td>Not Supported</td><td>Not Supported</td><td>Supported</td></tr></tbody></table>

***

#### **EBS Snapshots**

EBS Snapshots are backups of EBS volumes that are stored in **Amazon S3**. Snapshots are stored in Amazon S3, but they are **not directly accessible** via S3. They are managed by EBS and can be used to create new EBS volumes or EC2 instances. They are **incremental**, meaning that only the changes since the last snapshot are saved, which makes them highly efficient and cost-effective.

**Create an AMI from Snapshots**:

* **Amazon Machine Image (AMI)** can be created from an EBS snapshot. The AMI can then be used to launch new EC2 instances with the same configuration (including data) as the original instance.

**Snapshot Use Cases**:

* **Disaster recovery**: Take snapshots as backups and restore them if necessary.
* **Scaling**: Create snapshots to duplicate volumes or create identical EC2 instances in other regions or Availability Zones.
* **Migration**: Snapshots can be copied across regions or AZs to support disaster recovery or scaling.

**Advanced Snapshot Features:**

1. **Pre-Warming**:
   * **Pre-warming** an EBS snapshot means initializing the data blocks in the snapshot to a consistent state. This is useful to ensure that the snapshot is not only consistent but also immediately usable, especially when restoring.
2. **Snapshot Copying (Cross Region and AZ)**:
   * **Copy Snapshots Across Regions or Availability Zones**: EBS snapshots can be copied from one AWS region to another or between Availability Zones within the same region. This is useful for disaster recovery or replicating data to new regions.
     * This operation is supported directly through the AWS Management Console, CLI, and SDKs.
3. **Automated Snapshot Management (Amazon Data Lifecycle Manager)**:
   * **Amazon Data Lifecycle Manager (DLM)** allows you to automate the creation, retention, and deletion of EBS snapshots. This ensures that you maintain backups without having to manually manage them.
   * **Key Features**:
     * Schedule snapshots to be taken automatically at predefined intervals.
     * Define retention policies to automatically delete snapshots after a certain period.
     * Can be used to automate backup workflows for compliance or operational reasons.

***

[Here ](../ec2/compute-storage.md)is the comparison between instance store and ebs

***

#### **EBS Multi-Attach**

**EBS Multi-Attach** is a feature of Amazon EBS that allows you to attach a single EBS volume to **multiple EC2 instances** simultaneously within the same Availability Zone. This can be beneficial for applications that require shared access to a volume, such as clustered applications, databases, or file systems.

***

#### **EBS Encryption**

**EBS Encryption** allows you to encrypt your EBS volumes and snapshots, protecting your data both at rest and in transit. It uses **AWS Key Management Service (KMS)** to manage encryption keys. Encryption in EBS is transparent and automatic, meaning you don't need to modify your applications to benefit from encryption.

1. **Transparent Encryption**:
   * **EBS encryption** automatically encrypts data before it is written to disk and decrypts it when read. The encryption process is handled entirely by AWS, so there is no performance overhead on the application.
   * This encryption occurs at the **volume level**, which means the **data**, **snapshots**, **AMI**, and any **data transferred** between EC2 and EBS are encrypted.
2. **Supported for All EBS Volume Types**:
   * It applies to both **new and existing volumes** (although enabling encryption on an existing volume requires creating a copy).
3. **Encryption Keys Management**:
   * You can use the default AWS-managed keys for encryption, or you can create your own **customer-managed keys (CMKs)** for greater control over key rotation and access policies.
   * **Customer-managed keys** allow you to manage policies like who can use the keys and rotate them on a schedule.
4. **Automatic Snapshots Encryption**:
   * Any snapshot taken from an encrypted EBS volume is **automatically encrypted**.
   * When you create a new volume from an encrypted snapshot, the new volume is also encrypted by default.
5. **Encryption in Transit**:
   * EBS encryption uses **SSL/TLS** to encrypt data in transit between EC2 and EBS.
6. **Data Access Controls**:
   * You can use **IAM policies** and **KMS key policies** to control access to encrypted volumes and snapshots.
   * These policies ensure that only authorized users and services can decrypt the data.

***

#### **EBS Metrics (CloudWatch Metrics)**

Amazon EBS integrates with **Amazon CloudWatch** to provide detailed monitoring of your EBS volumes, including metrics for performance, health, and resource utilization. These metrics help you track and manage the health and performance of your EBS volumes, ensuring optimal performance for your workloads.

**Key EBS CloudWatch Metrics:**

1. **VolumeReadOps and VolumeWriteOps**:
   * **VolumeReadOps**: The number of read operations per second performed on the volume.
   * **VolumeWriteOps**: The number of write operations per second.
   * **Use Case**: Monitoring I/O operations to detect high or low workload patterns and adjust the volume performance accordingly.
2. **VolumeReadBytes and VolumeWriteBytes**:
   * **VolumeReadBytes**: The number of bytes read from the volume per second.
   * **VolumeWriteBytes**: The number of bytes written to the volume per second.
   * **Use Case**: To monitor the throughput of your volume and ensure it's aligned with the required performance.
3. **VolumeQueueLength**:
   * **VolumeQueueLength**: The number of read and write operations waiting to be processed by the volume.
   * **Use Case**: High queue lengths can indicate that the volume is underperforming and may require additional IOPS or throughput.
4. **VolumeIdleTime**:
   * **VolumeIdleTime**: The amount of time that the volume is idle (no I/O operations).
   * **Use Case**: Useful for identifying underutilized volumes, which could be downsized to save costs.
5. **VolumeThroughputPercentage**:
   * **VolumeThroughputPercentage**: The percentage of the provisioned throughput being used.
   * **Use Case**: This is important for throughput-based volume types like **st1** and **sc1**, helping you determine if your throughput is meeting the application needs.
6. **BurstBalance (gp2 and gp3)**:
   * **BurstBalance**: For **gp2** and **gp3** volumes, this metric indicates the remaining burst credit balance. It is important for workloads that require occasional bursts of performance.
   * **Use Case**: Helps ensure that burstable volumes maintain their burst capacity during periods of high demand.
7. **VolumeLatency (Read and Write Latency)**:
   * **VolumeReadLatency**: The time taken per read operation.
   * **VolumeWriteLatency**: The time taken per write operation.
   * **Use Case**: High latencies can be a sign of performance degradation and may require an upgrade to a higher-performance volume type like **io2**.
8. **VolumeHealth**:
   * **VolumeHealth**: This metric provides the health status of your volume. It can indicate whether the volume is in a healthy state or experiencing issues.
   * **Use Case**: Useful for detecting and addressing issues related to volume failure or degradation.
