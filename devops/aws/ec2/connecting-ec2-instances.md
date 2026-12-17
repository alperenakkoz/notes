# Connecting to EC2 Instances

See [Connect to your EC2 instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect.html).

## Connection Methods Comparison

| Connection Option | Instance OS | Inbound Rule Required | IAM Permissions | Instance Role | Software on Instance | Client Software | Key Pair |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **SSH client (Port 22)** | Linux | Yes | No | No | No | Yes | Yes |
| **PuTTY** | Linux | Yes | No | No | No | Yes | Yes |
| **RDP client (Port 3389)** | Windows | Yes | No | No | No | Yes | Yes² |
| **EC2 Instance Connect** *(short-lived SSH keys)* | Linux | Yes | Yes | No | Yes¹ | No | No |
| **EC2 Instance Connect Endpoint** | Linux, Windows | Yes | Yes | No | No | No | No³ |
| **Systems Manager Session Manager** | Linux, Windows | **No** | Yes | Yes | Yes¹ | No | **No** |
| **Systems Manager Fleet Manager** | Windows | **No** | Yes | Yes | Yes¹ | No | Yes |

1. Required agent/software is pre-installed on certain AMIs (e.g., Amazon Linux, Ubuntu) and can be installed manually on other supported OSes.
2. Key pair is only required to decrypt the randomly generated local `Administrator` password.
3. A key pair is required if connecting via SSH through the endpoint.

### Key Distinctions

- **Traditional SSH / PuTTY / RDP**: Require inbound security group ports (`22` or `3389`), local client software, and key pairs (no IAM or instance role).
- **EC2 Instance Connect**: Uses IAM permissions and temporary short-lived SSH keys for Linux (still requires inbound SSH access and the EC2 Instance Connect agent on the instance).
- **EC2 Instance Connect Endpoint**: Connects to Linux or Windows instances via IAM without requiring client software or agent software on the instance (inbound rule still required; key pair needed if connecting via SSH).
- **Systems Manager Session Manager / Fleet Manager**: Require **no inbound security group rules** (uses an IAM instance role + SSM Agent on the instance). Session Manager needs **no key pair** for Linux or Windows.

---

## [EC2 Serial Console](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-serial-console.html)

Provides direct, low-level access to an EC2 instance's serial port to troubleshoot boot, kernel, and network configuration issues—even when the instance has **no network connectivity**.

> **Note:** A serial console session persists across instance **reboots and stops**, letting you view full boot messages from the very beginning.
