# Connecting to EC2 Instances

See [Connect to your EC2 instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect.html).

| Connection Option | Instance OS | Inbound Rule Required | IAM Permissions | Instance Role | Software on Instance | Client Software | Key Pair |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **SSH client (Port 22)** | Linux | Yes | No | No | No | Yes | Yes |
| **EC2 Instance Connect** *(short-lived SSH keys)* | Linux | Yes | Yes | No | Yes¹ | No | No |
| **PuTTY** | Linux | Yes | No | No | No | Yes | Yes |
| **RDP client (Port 3389)** | Windows | Yes | No | No | No | Yes | Yes² |
| **Systems Manager Fleet Manager** | Windows | No | Yes | Yes | Yes¹ | No | Yes |
| **Systems Manager Session Manager** | Linux, Windows | No | Yes | Yes | Yes¹ | No | No |
| **EC2 Instance Connect Endpoint** | Linux, Windows | Yes | Yes | No | No | No | No³ |

1. Required agent/software is pre-installed on certain AMIs (e.g., Amazon Linux, Ubuntu) and can be installed manually on other supported OSes.
2. Key pair is only required to decrypt the randomly generated local `Administrator` password.
3. A key pair is required if connecting via SSH through the endpoint.

## [EC2 Serial Console](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-serial-console.html)

Provides direct access to an EC2 instance's serial port to troubleshoot boot, kernel, and network configuration issues—even when the instance has **no network connectivity**.

> **Info:** A serial console session persists across instance **reboots and stops**, letting you view full boot messages from the beginning.
