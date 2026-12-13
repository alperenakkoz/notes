# Cloud-Init

[**cloud-init**](https://cloudinit.readthedocs.io/en/latest/) is the industry-standard, multi-distribution tool for **cloud instance initialization** (configuring the OS and runtime environment on boot).

Cloud instances are initialized from a disk image combined with instance data:

- **Meta-data**: Instance attributes provided by the cloud platform (instance ID, IP, AZ, SSH keys).
- **User-data**: Custom script or `#cloud-config` directives executed when an instance first boots (supported by most Linux distributions on AWS).
- **Vendor-data**: Distribution or cloud-provider default configuration directives.
