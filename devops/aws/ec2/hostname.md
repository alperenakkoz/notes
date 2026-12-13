# Hostname

See [Amazon EC2 Instance Hostname Types](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-naming.html).

## Changing Hostname on Linux

```bash
hostname

# Ensure cloud-init preserves hostname changes across reboots (set preserve_hostname: true)
sudo nano /etc/cloud/cloud.cfg

sudo hostnamectl set-hostname my-host.example.com
sudo reboot
```

## EC2 Private DNS Hostname Types

### IP-Based Naming (IPv4)

- **`us-east-1`**: `ip-<private-ipv4>.ec2.internal` (e.g., `ip-10-24-34-0.ec2.internal`)
- **Other Regions**: `ip-<private-ipv4>.<region>.compute.internal` (e.g., `ip-10-24-34-0.ca-central-1.compute.internal`)

### Resource-Based Naming (IPv6-only, or optional on IPv4 / dual-stack)

- **`us-east-1`**: `<instance-id>.ec2.internal` (e.g., `i-0123456789abcdef0.ec2.internal`)
- **Other Regions**: `<instance-id>.<region>.compute.internal` (e.g., `i-0123456789abcdef0.ca-central-1.compute.internal`)
