# AMI

## What Is an Amazon Machine Image (AMI)?

An **Amazon Machine Image (AMI)** is a pre-configured blueprint containing an OS, application server, and software for launching EC2 instances.

Every AMI includes:

- **Root volume template**: An EBS snapshot or instance store template.
- **Launch permissions**: Controls which AWS accounts can launch instances from the AMI.
- **Block device mapping**: Specifies volumes to attach to the instance at launch.

> **Note:** AMIs are **Region-specific**. Use **Launch Templates** (modern) or Launch Configurations *(legacy)* to manage AMI versions.

**Selection criteria when choosing an AMI:** Region, OS, architecture (`x86_64` / `arm64`), launch permissions, root device type (EBS vs. Instance Store), and **Elastic Network Adapter (ENA)** support (up to 100+ Gbps on Nitro instances).

---

## AMI Sources

| AMI Type | Provider | Common Use Case |
| --- | --- | --- |
| **Public AMIs** | AWS or the community | Standard OS base images (Amazon Linux, Ubuntu, Windows) |
| **Private AMIs** | Your AWS account or organization | Custom golden images with pre-installed apps and hardening |
| **AWS Marketplace AMIs** | Third-party vendors | Commercial/pre-packaged software (often with paid software licenses) |

---

## Root Device Types

| Root Device Type | Persistence | Lifecycle |
| --- | --- | --- |
| **EBS-backed** | Persistent storage independent of the instance lifecycle | Survives stop, hibernate, and optionally terminate |
| **Instance Store-backed** | Ephemeral local storage | Does **not** survive stop, hibernate, or terminate. See [Instance Store Lifetime](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-store-lifetime.html) |

---

## Virtualization Types

| Category | Hardware Virtual Machine (HVM) | Paravirtualization (PV) *(Legacy)* |
| --- | --- | --- |
| **Virtualization** | Full hardware-assisted virtualization | Software-assisted virtualization requiring OS modifications |
| **Hardware Support** | Uses CPU virtualization extensions directly | Relies on hypervisor calls to simulate hardware |
| **Performance** | Higher; direct access to enhanced networking and GPU/NVMe hardware | Surpassed by HVM |
| **OS Support** | Runs unmodified operating systems | Requires paravirtualized kernels |
| **Boot Method** | EBS volume or instance store | EBS volume or instance store |
| **Usage** | **Recommended** and required for all modern/Nitro instance types | Legacy/previous-generation instances only |

---

## [AMI Boot Modes](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ami-boot.html)

| Boot Mode | Capabilities |
| --- | --- |
| **Legacy BIOS** | Traditional firmware initialization; no Secure Boot |
| **UEFI** | Supports **Secure Boot**, faster boot, drives larger than **2 TiB**, and preboot networking |
| **UEFI Preferred** | Uses UEFI if supported by the instance type; otherwise falls back to Legacy BIOS |

---

## AMI Launch Permissions & Cross-Account Sharing

| Launch Permission | Scope |
| --- | --- |
| **Implicit *(default)*** | Owner implicitly has launch permissions for their own AMI |
| **Explicit** | Owner grants launch permissions to specific AWS accounts, organizations, or OUs |
| **Public** | Owner grants launch permissions to all AWS accounts |

> **Warning:** Sharing AMIs containing **paid Marketplace software** or **encrypted EBS volumes** has additional restrictions:
> - You **cannot** share an AMI encrypted with the default AWS-managed KMS key (`aws/ebs`).
> - To share an encrypted AMI across accounts, encrypt the backing snapshot with a **Customer Managed KMS Key (CMK)** and grant the target account permission in **both** the AMI launch permissions and the KMS key policy.

---

## AMI Lifecycle Operations

### Creating & Copying Across Regions

- You can create an AMI from a **running** or **stopped** EC2 instance.
- Because AMIs are Region-specific, use **Copy AMI** to replicate an AMI to another Region (AWS automatically copies backing EBS snapshots).
- During copy, you can **encrypt an unencrypted AMI** and configure separate launch permissions on the copy.

```bash
aws ec2 copy-image \
  --source-image-id ami-12345678 \
  --source-region us-west-1 \
  --region us-east-1 \
  --name "Copied-AMI"
```

### Storing & Restoring via S3

You can store an AMI in an **Amazon S3 bucket** and restore it later—useful for:

- Moving AMIs across [AWS partitions](https://docs.aws.amazon.com/whitepapers/latest/aws-fault-isolation-boundaries/partitions.html) (Standard, AWS China, AWS GovCloud)
- Lower-cost long-term archival and lifecycle management
- Disaster recovery and compliance auditing

### Deprecate vs. Disable vs. Deregister

| Action | Reversible? | Effect on Launching New Instances | Effect on Backing EBS Snapshots |
| --- | --- | --- | --- |
| **Deprecate** | Yes | Hidden from standard searches after deprecation date; existing permissions still work | Unchanged |
| **Disable** | Yes | Temporarily prevents launching new instances; can be re-enabled later | Unchanged |
| **Deregister** | **No** (permanent) | Permanently removes the AMI; no new instances can be launched | **Does NOT delete underlying EBS snapshots** |

---

## EC2 Image Builder

**EC2 Image Builder** is a managed, **free** service (you pay only for underlying EC2/EBS/S3 resources) that automates building, patching, testing, and distributing golden **AMIs** and **container images** across Regions and accounts on a schedule.

---

## Amazon Linux Distributions

AWS-maintained Linux distributions (derived from Fedora/RHEL ecosystems) with direct AWS support.

| Attribute | Amazon Linux 1 (AL1) | Amazon Linux 2 (AL2) | Amazon Linux 2023 (AL2023) |
| --- | --- | --- | --- |
| **Status / Base** | End of life (Dec 2023) | Based on CentOS 7 / RHEL 7 | Derived from Fedora |
| **Package Manager** | `yum` | `yum` + **Amazon Linux Extras** *(not on AL2023; EPEL is the generic Fedora equivalent)* | `dnf` (thousands of curated packages) |
| **Python / OpenSSL** | Legacy | Python 2.7, OpenSSL 1.0.2 | Python 3, OpenSSL 3 |
| **Java** | — | OpenJDK | **Amazon Corretto** |
| **SELinux** | — | Disabled by default | Enabled by default |
| **Default Root Volume** | — | `gp2` | `gp3` |
| **`cronie`** | — | Pre-installed | Not installed by default |

```bash
# Amazon Linux 2 Extras example
amazon-linux-extras list
sudo amazon-linux-extras enable redis6
sudo yum install redis
```
