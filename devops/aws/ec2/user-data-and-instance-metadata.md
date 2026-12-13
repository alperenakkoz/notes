# User Data & Instance Metadata

## User Data

Commands or [cloud-init directives](https://cloudinit.readthedocs.io/en/latest/explanation/introduction.html) passed at **instance launch** to automate bootstrap configuration (installing packages, configuring services, running startup scripts).

- **Endpoint**: `http://169.254.169.254/latest/user-data`
- **Accepted Formats**: Shell scripts (Linux), PowerShell/batch scripts (Windows), and `cloud-init` directives (`#cloud-config`, `#include`, etc.).
- **Execution**: Runs as **`root`** on **first boot only** (unless reconfigured in `cloud-init` to run on every reboot).
- **Logs & Config**:
  - Execution logs: `/var/log/cloud-init.log`, `/var/log/cloud-init-output.log`
  - Config directories: `/etc/cloud/`, `/var/lib/cloud/`
- **Limitations & Best Practices**:
  - Maximum size: **16 KB** (raw)
  - Avoid hardcoding secrets—use **AWS Secrets Manager** or **SSM Parameter Store**
  - Must be **Base64-encoded** when calling the API directly (the AWS Console and CLI encode it automatically)

## Instance Metadata

Read-only runtime information about a running EC2 instance, accessible only from **inside the instance**.

- **Endpoints**:
  - IPv4: `http://169.254.169.254/latest/meta-data/`
  - IPv6: `http://[fd00:ec2::254]/latest/meta-data/`
  - Dynamic identity document: `http://169.254.169.254/latest/dynamic/instance-identity/`

### IMDSv1 vs. IMDSv2

- **IMDSv1**: Simple request/response (`GET` with `curl`).
- **IMDSv2** *(recommended)*: Session-oriented and more secure (protects against SSRF). Requires first requesting a session token via `PUT`, then passing it in `GET` requests (missing token returns HTTP `401`).
- You can enforce IMDSv2, limit the IP hop count (e.g., `1` for host-only, `2` for containers), or disable the metadata endpoint completely.

```bash
# IMDSv2 example
TOKEN=$(curl -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
curl -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/instance-id
```

### Common Metadata Categories

| Category | Example |
| --- | --- |
| `instance-id` | `i-0123456789abcdef0` |
| `ami-id` | `ami-0abcd1234efgh5678` |
| `instance-type` | `t3.micro` |
| `placement/availability-zone` | `us-east-1a` |
| `public-ipv4` | `3.84.XXX.XXX` |
| `local-ipv4` | `172.31.XX.XX` |
| `iam/security-credentials/` | Temporary IAM role credentials |
| `security-groups` | `web-sg`, `db-sg` |
