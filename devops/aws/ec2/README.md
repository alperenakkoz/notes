# EC2

**Amazon Elastic Compute Cloud (EC2)** provides resizable virtual servers (**instances**) in the cloud, letting you run applications without managing physical hardware. Many higher-level AWS services run on EC2 underneath.

---

## EC2 Instance Lifecycle

### Lifecycle State Transitions

```text
launch ─► pending ─► running ──► stopping ──► stopped
                        │                         │
                        ├──► rebooting (stays running on same host)
                        │                         │
                        └──► shutting-down ──► terminated ◄──┘
```

<figure><img src="../../../.gitbook/assets/image (1).png" alt="EC2 instance lifecycle"><figcaption></figcaption></figure>

### Lifecycle Actions Comparison

| Action | Trigger | Effect on Host / State |
| --- | --- | --- |
| **Launch** | User / ASG | Provisions a new instance (`pending` → `running`). |
| **Start** | User | Starts a `stopped` EBS-backed instance (may move to a new underlying host). |
| **Stop** | User / OS | Shuts down an EBS-backed instance (`stopping` → `stopped`). |
| **Reboot** | User / OS | Soft OS-level reboot; instance stays on the **same physical host** and **keeps its IPs**. |
| **Terminate** | User / ASG | Permanently deletes the instance (`shutting-down` → `terminated`). |
| **Retire** | AWS (scheduled) | Scheduled due to underlying hardware degradation or end of life; instance must be stopped/started or migrated. |
| **Recover** | AWS (automatic) | Automatically migrates the instance to healthy hardware on **system status check** failure while keeping its **instance ID, IPs, and configuration**. |

### Lifecycle Protection & Maintenance CLI Examples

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

> **Tip:** Use [`aws ec2 get-console-screenshot`](https://docs.aws.amazon.com/cli/latest/reference/ec2/get-console-screenshot.html) to capture a screenshot of an unreachable instance's console when troubleshooting boot or OS failures.

---

## EC2 Hibernation

**EC2 Hibernation** preserves an instance's in-memory **RAM state** by writing it to the **EBS root volume** before stopping. When restarted, RAM is reloaded directly from disk—providing much faster boot times for applications with long warm-up or initialization periods.

### Requirements & Limitations

- **Encrypted EBS root volume**: Required and must be large enough to store the full contents of RAM (plus the OS).
- **RAM limit**: Supported instance RAM must be **≤ 150 GB**.
- **Maximum hibernation duration**: Cannot remain hibernated for more than **60 days**.
- **Unsupported instance types**: Not supported for **bare metal** or **instance store-backed** instances.

---

## Instance Profile

An **Instance Profile** is a **container for an IAM role** passed to an EC2 instance so applications on the instance obtain temporary credentials instead of long-lived access keys.

- Holds **at most one IAM role**.
- Can be **attached, replaced, or disassociated on a running instance** without rebooting (applications automatically refresh credentials from IMDS).

> **Note:** When you create an EC2 IAM role in the **IAM Console**, AWS automatically creates an instance profile with the same name. You only manage instance profiles separately when using the **AWS CLI or API**.

```bash
aws iam create-instance-profile --instance-profile-name my-profile
aws iam add-role-to-instance-profile --instance-profile-name my-profile --role-name my-role
aws iam list-instance-profiles
aws iam get-instance-profile --instance-profile-name my-profile
aws ec2 associate-iam-instance-profile --instance-id i-1234567890abcdef0 --iam-instance-profile Name=my-profile
```

---

## High-Performance Networking: ENA vs. EFA

| Feature | Enhanced Networking (ENA) | Elastic Fabric Adapter (EFA) |
| --- | --- | --- |
| **Full Name** | Elastic Network Adapter | Elastic Fabric Adapter |
| **OS Support** | Linux and Windows | **Linux** only |
| **Key Mechanism** | High-throughput Nitro networking | **OS-bypass** hardware access (skips OS kernel networking stack) |
| **Performance** | Up to **100+ Gbps**, higher PPS, consistently lower inter-instance latency | Ultra-low latency, high-throughput inter-node communication |
| **Best Use Cases** | General high-throughput network workloads on Nitro instances | Tightly coupled **HPC** (MPI) and distributed **Machine Learning** workloads (typically paired with a **Cluster Placement Group**) |

---

## Logs

- **EC2 System Console Log**: Displays boot and kernel output directly in the EC2 Console.
- **CloudWatch Unified Agent**: Install on the instance to ship OS and application logs to **Amazon CloudWatch Logs**.

Common bootstrap log paths:

```text
/var/log/cfn-init.log
/var/log/cloud-init.log
/var/log/cloud-init-output.log
```
