# AMI

#### Amazon Linux

Based off CentOS and Fedora which in turn is based off RHEL.

* AL1 end of life Dec 2023
* AL2 :&#x20;
  * CentOS7.&#x20;
  * Limited packages.&#x20;
  * YUM.&#x20;
  * Python2.7
  * SELinux disabled by default
  * OpenSSL 1.0.2
  * gp2 volumes by default
  * Cronie by default to have crontab
  * OpenJDK
* AL2023:&#x20;
  * Thousands of packages.&#x20;
  * CentOS9
  * DNF.&#x20;
  * Python 3
  * SELinux enabled by default
  * OpenSSL 3
  * gp3 volumes by default
  * Cronie not installed by default
  * Amazon Corretto : Java runtime



Some services needs this OS and AWS often has direct support for it. Better tech support.

YUM is the package manager in older versions. 2023 is **DNF**

**Amazon Linux Extras** is a feature of AL2 that provides a way for users to install additional software packages that are not included in the default AL2 distribution. Not available for AL2023. It's only for AL2 . **Extra Package for Enterprise Linux (EPEL)**  more generic from Fedora.

```bash
amazon-linux-extras list
sudo amazon-linux-extras redis6
sudo yum install redis
```

#### Amazon Machine Image (AMI)

An **AMI (Amazon Machine Image)** is a pre-configured template that contains an operating system, application server, and software applications for your EC2 instance. It's essentially a blueprint for launching EC2 instances.

You can turn your EC2 instances into AMIs so you can create copies of your servers.

It holds the following info;

* A template for the root volume for instance (EBS Snapshot or Instance Store template)
* Launch Permissions that control which AWS account can use the AMI to launch instances
* A block device mapping that specific the volumes to attach to the instance when it's launched.

> AMIs are Region Specific.
>
> You can use them to incremental changes.

AMIs are used with **Launch Configurations** or **Launch Templates(newer)** to manage AMI versions.

**Types of AMIs:**

1. **Public AMIs**: Pre-configured and publicly available to use. AWS and the community provide these.
2. **Private AMIs**: Custom AMIs created and shared only within your AWS account or organization.
3. **Marketplace AMIs**: Pre-configured and tested AMIs provided by third-party vendors. Often with paid licenses.

Can be selected based on;

* Region
* OS
* Architecture
* Launch permissions
* Root device volume : EBS or Instance store
* Elastic Network Adapter (ENA) : enabled means up to 100 GBps. All Nitro uses this.

#### [AMI Boot Modes](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ami-boot.html)

* Legacy BIOS : like your own computer. No secure boot. It initializes hardware during the boot-up process.
* UEFI Preferred
* Unified Extensible Firmware Interface (**UEFI**)
  * Supports secure boot
  * Faster startup
  * Support drives larger than 2 TB
  * Preboot with GUI and some network capabilities

#### **Root Device Type**

1. EBS-backed Instances : The storage is independent of the instance
2. Instance Store-backed Instances : It won't survive stop, hibernate, terminate

[https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-store-lifetime.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-store-lifetime.html)

#### **AMI Launch Permissions**

You can control **who is allowed to launch instances** from a particular AMI using **launch permissions**.

<table><thead><tr><th width="173">Launch permission</th><th>Description</th></tr></thead><tbody><tr><td>public</td><td>The owner grants launch permissions to all AWS accounts.</td></tr><tr><td>explicit</td><td>The owner grants launch permissions to specific AWS accounts, organizations, or organizational units (OUs).</td></tr><tr><td>implicit (<strong>default</strong>)</td><td>The owner has implicit launch permissions for an AMI.</td></tr></tbody></table>

> ⚠️ Note: Sharing an AMI that includes **paid software or encrypted volumes** has restrictions.

### **AMI Creating, Copying and Storing & Restoring**

You can create an AMI from an existing EC2 instance **either running** or **stopped.**

#### **AMI Regions and Copying Across Regions**

* AMIs are **region-specific**. You cannot use an AMI from one region in another directly. **Only way is copy**
* You can encrypt a non-encrypted AMI during copy.
* To use the same AMI in another region, you must **copy the AMI**:
  * AWS will automatically copy the associated EBS snapshots to the destination region.
  * This is useful for global deployments or backups.

&#x20;**Copy AMI CLI Example**:

```bash
aws ec2 copy-image \
  --source-image-id ami-12345678 \
  --source-region us-west-1 \
  --region us-east-1 \
  --name "Copied-AMI"
```

You can also **modify the launch permissions** of the copied AMI separately from the original.

#### Storing & restoring

You can store an AMI in a S3 bucket and restore it. You may want to use this to copy another [partition ](https://docs.aws.amazon.com/whitepapers/latest/aws-fault-isolation-boundaries/partitions.html)(AWS China, AWS GovCloud (US), AWS)

Why to use this over copy?

* Cheaper long-term storage
* Disaster Recovery
* Lifecycle Management of AMIs
* Auditing and Compliance

### Deprecate, Disable and Deregister

**Deregister** is when you're done using an AMI and you don't want to allow any new instances to be launched with the AMI. **Does not delete snapshots**

**Deprecating** an AMI allows you to mark a date when it will not be allowed to use.

**Disabling** an AMI prevents the AMI from being used. It can be reenabled at later point.

### Virtualization types

<table data-header-hidden><thead><tr><th width="131"></th><th></th><th></th></tr></thead><tbody><tr><td>Category</td><td><strong>Hardware Virtual Machine (HVM)</strong></td><td><strong>Paravirtualization (PV)</strong></td></tr><tr><td><strong>Virtualization</strong></td><td>Full virtualization with hardware assistance.</td><td>Software-assisted virtualization requiring OS modification.</td></tr><tr><td><strong>Hardware Assisted</strong></td><td>Uses hardware-assist technology from the host system’s CPU.</td><td>Relies on a hypervisor to simulate hardware.</td></tr><tr><td><strong>Performance</strong></td><td>Potentially higher, especially for applications needing direct access to hardware.</td><td>Initially had better performance for some workloads due to lower overhead, but has been surpassed by HVM advancements.</td></tr><tr><td><strong>OS Support</strong></td><td>Broader, can run unmodified operating systems. Any OS that can run on physical hardware can run on HVM.</td><td>Limited to OSes modified for paravirtualization. Cannot run unmodified OSes.</td></tr><tr><td><strong>Boot Method</strong></td><td>Can boot from an EBS volume or an instance store.</td><td>Can only boot from an instance store.</td></tr><tr><td><strong>Usage</strong></td><td>Recommended for modern operating systems and applications requiring specific hardware features.</td><td>Historically used for certain workloads and older instance types; less common for new deployments.</td></tr></tbody></table>
