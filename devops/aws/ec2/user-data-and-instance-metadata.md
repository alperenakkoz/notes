# User Data & Instance Metadata

## Quick Comparison: User Data vs. Instance Metadata

| Feature | User Data | Instance Metadata (IMDS) |
| --- | --- | --- |
| **Purpose** | Bootstrap scripts and `cloud-init` directives passed at launch | Read-only runtime attributes about the running instance |
| **Provided By** | You (at launch time) | AWS platform |
| **Endpoint** | `http://169.254.169.254/latest/user-data` | `http://169.254.169.254/latest/meta-data/` |
| **Scope of Access** | Inside the instance (and readable via EC2 API/Console) | Accessible **only from inside the instance** |

---

## User Data

Commands or [cloud-init directives](https://cloudinit.readthedocs.io/en/latest/explanation/introduction.html) passed at **instance launch** to automate bootstrap configuration (installing packages, configuring services, running startup scripts).

- **Endpoint**: `http://169.254.169.254/latest/user-data`
- **Accepted Formats**: Shell scripts (Linux), PowerShell/batch scripts (Windows), and `cloud-init` directives (`#cloud-config`, `#include`, etc.).
- **Execution**: Runs as **`root`** on **first boot only** (unless reconfigured in `cloud-init` to run on every reboot).
- **Logs & Config**:
  - Execution logs: `/var/log/cloud-init.log`, `/var/log/cloud-init-output.log`
  - Config directories: `/etc/cloud/`, `/var/lib/cloud/`

### Limits & Best Practices

- **Maximum size**: **16 KB** (raw).
- **Encoding**: Must be **Base64-encoded** when calling the API directly (the AWS Console and CLI encode it automatically).

> **Warning:** Never hardcode secrets or credentials in User Data—fetch them dynamically from **AWS Secrets Manager** or **SSM Parameter Store**.

---

## Instance Metadata Service (IMDS)

Read-only runtime information about a running EC2 instance, accessible only from **inside the instance**.

### Metadata Endpoints

| Endpoint Type | URL |
| --- | --- |
| **IPv4 Metadata** | `http://169.254.169.254/latest/meta-data/` |
| **IPv6 Metadata** | `http://[fd00:ec2::254]/latest/meta-data/` |
| **Dynamic Identity Document** | `http://169.254.169.254/latest/dynamic/instance-identity/` |

### IMDSv1 vs. IMDSv2

| Feature | IMDSv1 | IMDSv2 *(Recommended)* |
| --- | --- | --- |
| **Request Model** | Simple request/response (`GET`) | **Session-oriented** (`PUT` to fetch token, then `GET` with token header) |
| **Security (SSRF Protection)** | Vulnerable to SSRF and open reverse proxies | Protects against **SSRF** (missing/invalid token returns HTTP `401`) |
| **Hardening Options** | Can be disabled by enforcing IMDSv2 | Enforce IMDSv2, limit IP hop count (`1` for host-only, `2` for containers), or disable IMDS completely |

```text
IMDSv2 Flow:
1. PUT /latest/api/token (with TTL header) ──► Returns Session Token
2. GET /latest/meta-data/... (with Token header) ──► Returns Metadata (or HTTP 401 without token)
```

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
