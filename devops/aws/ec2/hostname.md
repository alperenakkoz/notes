# Hostname

See [Amazon EC2 Instance Hostname Types](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-naming.html).

## EC2 Private DNS Hostname Types

| Hostname Type | Network Support | `us-east-1` Format | Other Regions Format |
| --- | --- | --- | --- |
| **IP-Based Naming** | IPv4 | `ip-<private-ipv4>.ec2.internal` *(e.g., `ip-10-24-34-0.ec2.internal`)* | `ip-<private-ipv4>.<region>.compute.internal` *(e.g., `ip-10-24-34-0.ca-central-1.compute.internal`)* |
| **Resource-Based Naming** | IPv6-only (or optional on IPv4 / dual-stack) | `<instance-id>.ec2.internal` *(e.g., `i-0123456789abcdef0.ec2.internal`)* | `<instance-id>.<region>.compute.internal` *(e.g., `i-0123456789abcdef0.ca-central-1.compute.internal`)* |

---

## Changing Hostname on Linux

```bash
# Check current hostname
hostname

# Ensure cloud-init preserves hostname changes across reboots (set preserve_hostname: true)
sudo nano /etc/cloud/cloud.cfg

# Set the new hostname and reboot
sudo hostnamectl set-hostname my-host.example.com
sudo reboot
```

> **Note:** Without `preserve_hostname: true` in `/etc/cloud/cloud.cfg`, `cloud-init` may reset your custom hostname back to the EC2 default on reboot.
