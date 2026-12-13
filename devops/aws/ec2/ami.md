# AMI

## Amazon Linux

AWS-maintained Linux distributions (derived from Fedora/RHEL ecosystems) with direct AWS support.

- **Amazon Linux 1 (AL1)**: End of life (Dec 2023).
- **Amazon Linux 2 (AL2)**:
  - Based on CentOS 7 / RHEL 7
  - `yum` package manager + **Amazon Linux Extras** (for newer packages not in base AL2; not available on AL2023; EPEL is the generic Fedora equivalent)
  - Python 2.7, OpenSSL 1.0.2, OpenJDK, SELinux disabled by default, `gp2` default root volume, `cronie` pre-installed
- **Amazon Linux 2023 (AL2023)**:
  - Derived from Fedora
  - `dnf` package manager with thousands of curated packages
  - Python 3, OpenSSL 3, **Amazon Corretto** (Java), SELinux enabled by default, `gp3` default root volume, `cronie` not installed by default

```bash
# Amazon Linux 2 Extras example
amazon-linux-extras list
sudo amazon-linux-extras enable redis6
sudo yum install redis
```

## Amazon Machine Image (AMI)

An **AMI** is a pre-configured blueprint containing an OS, application server, and software for launching EC2 instances.

An AMI includes:

- A template for the root volume (EBS snapshot or instance store template)
- **Launch permissions** controlling which AWS accounts can launch instances from it
- A **block device mapping** specifying volumes to attach at launch

> **Info:** AMIs are **Region-specific**. Use **Launch Templates** (modern) or Launch Configurations *(legacy)* to manage AMI versions.

**Types of AMIs:**

1. **Public AMIs**: Provided by AWS or the community.
2. **Private AMIs**: Custom AMIs created and shared within your account or organization.
3. **AWS Marketplace AMIs**: Vendor-provided images, often with paid software licenses.

**Selection criteria:** Region, OS, architecture (`x86_64` / `arm64`), launch permissions, root device type (EBS vs. Instance Store), and **Elastic Network Adapter (ENA)** support (up to 100+ Gbps on Nitro instances).

## [AMI Boot Modes](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ami-boot.html)

- **Legacy BIOS**: Traditional firmware initialization; no Secure Boot.
- **UEFI**: Supports Secure Boot, faster boot, drives larger than 2 TiB, and preboot networking.
- **UEFI Preferred**: Uses UEFI if supported by the instance type, otherwise falls back to Legacy BIOS.

## Root Device Type

1. **EBS-backed**: Persistent storage independent of the instance lifecycle.
2. **Instance Store-backed**: Ephemeral local storage; does not survive stop, hibernate, or terminate. See [Instance Store Lifetime](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-store-lifetime.html).

## AMI Launch Permissions

| Launch Permission | Description |
| --- | --- |
| **Public** | Owner grants launch permissions to all AWS accounts |
| **Explicit** | Owner grants launch permissions to specific AWS accounts, organizations, or OUs |
| **Implicit *(default)*** | Owner implicitly has launch permissions for their own AMI |

> **Info:** Sharing AMIs containing **paid Marketplace software** or **encrypted EBS volumes** has additional restrictions: you **cannot** share an AMI encrypted with the default AWS-managed KMS key (`aws/ebs`). To share an encrypted AMI across accounts, encrypt the backing snapshot with a **Customer Managed KMS Key (CMK)** and grant the target account permission in both the AMI launch permissions and the KMS key policy.

## EC2 Image Builder

A managed, **free** service (pay only for underlying EC2/EBS/S3 resources) that automates building, patching, testing, and distributing golden **AMIs** and **container images** across Regions and accounts on a schedule.

## Creating, Copying, and Storing AMIs

You can create an AMI from a **running** or **stopped** EC2 instance.

### Copying Across Regions

- AMIs are Region-specific; to use an AMI in another Region, **copy** it (AWS automatically copies backing EBS snapshots).
- You can encrypt an unencrypted AMI during the copy process and configure separate launch permissions on the copy.

```bash
aws ec2 copy-image \
  --source-image-id ami-12345678 \
  --source-region us-west-1 \
  --region us-east-1 \
  --name "Copied-AMI"
```

### Storing & Restoring via S3

You can store an AMI in an **S3 bucket** and restore it later—useful for moving AMIs across [AWS partitions](https://docs.aws.amazon.com/whitepapers/latest/aws-fault-isolation-boundaries/partitions.html) (Standard, AWS China, AWS GovCloud), cheaper long-term archival, disaster recovery, lifecycle management, and compliance auditing.

## Deprecate, Disable, and Deregister

- **Deregister**: Permanently removes the AMI so no new instances can be launched from it. **Does not delete the underlying EBS snapshots.**
- **Deprecate**: Marks a date after which the AMI is hidden from standard searches (existing permissions still work until deregistered).
- **Disable**: Temporarily prevents launching new instances from the AMI; can be re-enabled later.

## Virtualization Types

| Category | Hardware Virtual Machine (HVM) | Paravirtualization (PV) *(Legacy)* |
| --- | --- | --- |
| **Virtualization** | Full hardware-assisted virtualization | Software-assisted virtualization requiring OS modifications |
| **Hardware Support** | Uses CPU virtualization extensions directly | Relies on hypervisor calls to simulate hardware |
| **Performance** | Higher; direct access to enhanced networking and GPU/NVMe hardware | Surpassed by HVM |
| **OS Support** | Runs unmodified operating systems | Requires paravirtualized kernels |
| **Boot Method** | EBS volume or instance store | EBS volume or instance store |
| **Usage** | **Recommended** and required for all modern/Nitro instance types | Legacy/previous-generation instances only |
