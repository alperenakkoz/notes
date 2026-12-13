# EC2

**Amazon Elastic Compute Cloud (EC2)** provides resizable virtual servers (**instances**) in the cloud, letting you run applications without managing physical hardware. Many higher-level AWS services run on EC2 underneath.

## Instance Profile

- A **container for an IAM role** passed to an EC2 instance so applications on the instance obtain temporary credentials instead of long-lived access keys.
- Holds **at most one IAM role**.
- Can be attached, replaced, or disassociated on a **running** instance without rebooting (applications simply refresh credentials from IMDS).
- When you create an EC2 IAM role in the IAM Console, AWS automatically creates an instance profile with the same name (instance profiles are managed separately only via CLI/API).

```bash
aws iam create-instance-profile --instance-profile-name my-profile
aws iam add-role-to-instance-profile --instance-profile-name my-profile --role-name my-role
aws iam list-instance-profiles
aws iam get-instance-profile --instance-profile-name my-profile
aws ec2 associate-iam-instance-profile --instance-id i-1234567890abcdef0 --iam-instance-profile Name=my-profile
```

## EC2 Instance Lifecycle

**Actions:**

- **Launch** / **Start** / **Stop** / **Terminate**
- **Reboot**: Soft OS-level reboot (instance stays on the same host and keeps its IPs).
- **Retire**: Scheduled by AWS due to underlying hardware degradation or end of life; instance must be stopped/started or migrated.
- **Recover**: Automatically migrates the instance to healthy hardware on system status check failure while keeping its ID, IPs, and configuration.

**States:** `pending` → `running` → `stopping` → `stopped` → `shutting-down` → `terminated`

```bash
# 1. Prevent accidental termination or stop via API
aws ec2 modify-instance-attribute \
  --instance-id i-1234567890abcdef0 \
  --disable-api-termination

aws ec2 modify-instance-attribute \
  --instance-id i-1234567890abcdef0 \
  --disable-api-stop

# To re-enable stopping:
# aws ec2 modify-instance-attribute \
#   --instance-id i-1234567890abcdef0 \
#   --no-disable-api-stop

# 2. Set OS-initiated shutdown behavior (default: stop | terminate)
aws ec2 modify-instance-attribute \
  --instance-id i-1234567890abcdef0 \
  --instance-initiated-shutdown-behavior terminate

# 3. Configure EC2 Auto Recovery (default is enabled; options: default | disabled)
aws ec2 modify-instance-maintenance-options \
  --instance-id i-1234567890abcdef0 \
  --auto-recovery disabled
```

<figure><img src="../../../.gitbook/assets/image (1).png" alt="EC2 instance lifecycle"><figcaption></figcaption></figure>

See also: [`aws ec2 get-console-screenshot`](https://docs.aws.amazon.com/cli/latest/reference/ec2/get-console-screenshot.html) for troubleshooting unreachable instances.

## Logs

- The EC2 Console displays the instance's **system console log** (boot/kernel output).
- Install the **CloudWatch Unified Agent** to ship OS and application logs to CloudWatch Logs.

Common bootstrap log paths:

```text
/var/log/cfn-init.log
/var/log/cloud-init.log
/var/log/cloud-init-output.log
```

## EC2 Hibernation & High-Performance Networking (SAA-C03)

- **EC2 Hibernation**: Preserves in-memory **RAM state** by writing it to the **EBS root volume** before stopping, enabling much faster boot times for apps with long warm-up/initialization periods.
  - Requirements: EBS root volume must be **encrypted** and large enough to hold RAM; supported instance RAM <= **150 GB**; cannot hibernate for more than **60 days**; not supported for bare metal or instance store-backed instances.
- **Enhanced Networking (ENA)**: Elastic Network Adapter delivers higher bandwidth (up to 100+ Gbps), higher packets-per-second (PPS), and consistently lower inter-instance latency on Nitro instances.
- **Elastic Fabric Adapter (EFA)**: Network interface for **Linux** EC2 instances providing **OS-bypass** hardware access for tightly coupled **HPC** (MPI) and distributed **Machine Learning** workloads requiring ultra-low latency (typically paired with a Cluster Placement Group).
