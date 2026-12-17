# Cloud-Init

[**cloud-init**](https://cloudinit.readthedocs.io/en/latest/) is the industry-standard, multi-distribution tool for **cloud instance initialization**—configuring the OS and runtime environment automatically on boot.

## How Initialization Works

```text
Base Disk Image (AMI) + Instance Data (Meta-data + User-data + Vendor-data)
                                    │
                                    ▼
                               cloud-init
                                    │
                                    ▼
                      Configured Cloud Instance
```

## Instance Data Sources

| Data Source | Provided By | Purpose | Examples |
| --- | --- | --- | --- |
| **Meta-data** | Cloud platform (AWS) | Read-only instance attributes exposed at runtime | Instance ID, IP addresses, Availability Zone, SSH keys |
| **User-data** | You (at launch) | Custom scripts or `#cloud-config` directives executed on first boot (supported by most Linux distributions on AWS) | Package installation, app bootstrap scripts, config files |
| **Vendor-data** | OS distribution / cloud provider | Default platform- or distro-level configuration directives | Provider repositories, default system settings |
