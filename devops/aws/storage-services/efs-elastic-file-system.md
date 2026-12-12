# EFS elastic file system

**Elastic File System (EFS)** is a file storage service for EC2 instances

* Storage capacity grows (up to petabytes) and shrinks automatically based on data stored (elastic)
* **Multiple EC2 instances in the same VPC can mount a single EFS Volume** (volume must be in the same VPC)
* EC2 instances install the **NFSv4.1** client and can then mount the EFS volume
* EFS is using the **Network File System version 4 (NFSv4)** protocol
* EFS creates multiple **mount targets** in all your VPC subnets
* You are billed per space used starting at **$0.30 per GB / month**
* **It also works with other services such as; Fargate, Lambda etc.**
* **Linux-based environments**: EFS is primarily designed to work with **Linux** instances using NFS, but you can also access it from [**macOS** ](https://docs.aws.amazon.com/efs/latest/ug/mounting-fs-mount-helper-ec2-mac.html)instances.

***

#### **EFS Client**

**amazon-efs-utils** package is an **open-source collection of Amazon EFS tools**, _also known as_ the Amazon EFS client

[https://github.com/aws/efs-utils](https://github.com/aws/efs-utils)

* EFS client enables the ability to use Amazon CloudWatch to monitor an EFS file system's mount status.
* You need to install the Amazon EFS client on an Amazon EC2 instance prior to mounting an EFS file system.&#x20;

{% hint style="info" %}
includes the Amazon EFS mount helper, which makes it easier to **mount EFS file systems**
{% endhint %}

_mount helper is a program that you use when you mount a specific type of file system_

**EFS mount helper provides the following options:**

* Mounting on supported EC2 instances (Linux or MacOS)
* Mounting with IAM authorization
* Mounting with Amazon EFS access points
* Mounting with an on-premise Linux client
* Auto-mounting EFS file systems when an EC2 instance reboots
* Mounting a file system when creating a new EC2 instance

{% hint style="info" %}
Before EFS mount helper, standard Linux NFS client was recommended for mounting.
{% endhint %}

* mount helper defines a new network file system type, called **efs**
  * which is fully compatible with the standard **mount** command in Linux.
* mount helper also supports automating mounting an EFS at instance boot via **/etc/fstab** configuration
* **\_netdev** option, used to identify network file systems, when mounting your file system automatically
  * If omitted, EC2 instance might stop responding

**You can mount with the following:**

```bash
##File system DNS name
sudo mount -t efs -o tls fs-example.efs.us-west-2.amazonaws.com:/ /mnt/efs
```

```bash
##File system ID
sudo mount -t efs -o tls fs-12345678:/ /mnt/efs
```

```bash
##Mount target IP address
sudo mount -t efs -o tls,accesspoint=fsap-12345678 203.0.113.25:/ /mnt/efs
```

_EFS Management Console will provide the code via the Attach button._

**EFS mount helper will use the following mount options:**

* **nfsvers=4.1** – used when mounting on EC2 Linux instances
* **nfsvers=4.0** – used when mounting on supported EC2 Mac instances running macOS Big Sur, Monterey, and Ventura
* **rsize=1048576** – Sets the maximum number of bytes of data that the NFS client can receive for each network READ request to 1048576, the largest available, to avoid diminished performance.
* **wsize=1048576** – Sets the maximum number of bytes of data that the NFS client can send for each network WRITE request to 1048576, the largest available, to avoid diminished performance.
* **hard** – Sets the recovery behavior of the NFS client after an NFS request times out, so that NFS requests are retried indefinitely until the server replies, to ensure data integrity.
* **timeo=600** – Sets the timeout value that the NFS client uses to wait for a response before it retries an NFS request to 600 deciseconds (60 seconds) to avoid diminished performance.
* **retrans=2** – Sets to 2 the number of times the NFS client retries a request before it attempts further recovery action.
* **noresvport** – Tells the NFS client to use a new non-privileged Transmission Control Protocol (TCP) source port when a network connection is reestablished. Using the noresvport option helps to ensure that your EFS file system has uninterrupted availability after a reconnection or network recovery event.
* **mountport=2049** – only used when mounting on EC2 Mac instances running macOS Big Sur, Monterey, and Ventura.

**Amazon Linux 2 (AL2) install:**

```bash
sudo yum install -y amazon-efs-utils
```

***

#### **EFS Storage Classes:**

EFS offers two storage classes: **Standard** and **Infrequent Access (IA)**.

**1. Standard Storage Class**

**2. Infrequent Access (IA) Storage Class**

* **Use Case**: IA is designed for **long-term storage of infrequently accessed files**. This storage class is great for backup and archival purposes where access is less frequent but needs to be stored cost-effectively.
* **Performance**: Similar performance to the standard class but is optimized for cost savings over access speed.
* **Cost**: IA is **cheaper** than the Standard class, but there is a retrieval cost whenever the data is accessed.

**3. EFS One Zone Storage Class**

* In addition to the standard multi-Availability Zone storage, **EFS also offers a One Zone storage class**. This class stores data in a **single Availability Zone**.
* **Use Case**: Useful for workloads that do not require multi-AZ redundancy (e.g., development environments, or non-critical applications) and need to save on costs.

***

#### **Encryption in EFS**

**EFS supports encryption at both**:

1. **At Rest**: Data is automatically encrypted when stored on disk, using **AWS Key Management Service (KMS)**.
2. **In Transit**: Data is also encrypted in transit between EC2 instances and EFS using **TLS (Transport Layer Security)**.

**How EFS Encryption Works:**

* When you create an EFS file system, you can choose to enable encryption at rest. EFS uses **KMS-managed keys** or **customer-managed keys (CMK)** for encryption.
* When data is read or written, the encryption/decryption occurs automatically without impacting application performance.

***

#### **Backup Solutions for EFS**

AWS offers several options to back up EFS data:

**1. AWS Backup for EFS**

* **AWS Backup** is a fully managed service that centralizes and automates backup for AWS services, including **EFS**.
* **Automated Backups**
* **Cross-Region Backups**
* **Restore and Recovery**: You can restore files from backups directly to your EFS file system, or to a new EFS instance if needed.

**2. EFS-to-EFS Backup (Manual or Automated)**

* **Manual Backup**: You can create an **EFS-to-EFS** copy by mounting your EFS source and destination, and copying files between them. This method requires custom scripting or using AWS SDK/CLI tools.

**3. S3 Backup for EFS**

* This is especially useful for long-term storage or archiving of infrequently accessed data, and **S3 Glacier** can be used for cost-effective archival storage.

***

#### [**https://aws.amazon.com/efs/pricing/**](https://aws.amazon.com/efs/pricing/)
