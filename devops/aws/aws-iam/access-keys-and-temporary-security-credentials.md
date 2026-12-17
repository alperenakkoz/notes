# Access Keys and Temporary Security Credentials

> **Tip:** As an [IAM best practice](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html), use temporary security credentials (such as IAM roles) instead of long-term access keys. Review the [alternatives to long-term access keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/security-creds-programmatic-access.html#security-creds-alternatives-to-long-term-access-keys) before creating them.

## Long-Term Access Keys vs. Temporary Security Credentials

| Feature | Long-Term Access Keys | Temporary Security Credentials |
| --- | --- | --- |
| **Issuer** | Created on an IAM user | Issued dynamically by **AWS STS** |
| **Components** | Access Key ID + Secret Access Key | Access Key ID + Secret Access Key + **Session Token** |
| **Lifespan** | Permanent until manually rotated or deleted | Short-term, configurable expiration (auto-rejected on expiry) |
| **Storage** | Stored with the IAM user (up to **2 active** per user) | Not stored with the user; requested on demand and refreshed |
| **Foundation For** | Legacy programmatic access | [IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html) and [identity federation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers.html) |

---

## Access Keys

Access keys sign programmatic requests to the AWS CLI or AWS API (directly or via an AWS SDK). Each IAM user can have up to **2 active access keys**.

An access key has two parts used together to authenticate requests:

- **Access Key ID**: e.g., `AKIAIOSFODNN7EXAMPLE`
- **Secret Access Key**: e.g., `wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY`

---

## [Temporary Security Credentials](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html)

Issued by **AWS Security Token Service (AWS STS)**, temporary security credentials work almost identically to long-term access keys (plus a `SessionToken`), allowing access without creating permanent IAM users.

- **Dynamically generated**: Not stored with the user; requested on demand and refreshed as long as the caller still has permission.
- **Automatic expiration**: Once expired, AWS rejects all requests signed with them.

### Configurable Duration Limits

| STS API Action | Default Duration | Configurable Range | Notes |
| --- | --- | --- | --- |
| `sts:AssumeRole` / `AssumeRoleWithSAML` / `AssumeRoleWithWebIdentity` | **1 hour** | **15 minutes to 12 hours** | Role chaining is capped at **1 hour** |
| `sts:GetSessionToken` / `GetFederationToken` | **12 hours** | **15 minutes to 36 hours** | — |

---

## Preferred Alternatives to Long-Term Access Keys

| Workload / Use Case | Recommended Alternative |
| --- | --- |
| **Human CLI / Console Access** | **AWS IAM Identity Center** (CLI SSO) |
| **EC2, ECS, Lambda Workloads** | **IAM Roles / Instance Profiles** |
| **On-Premises Workloads** | **IAM Roles Anywhere** (using X.509 certificates) |
| **CI/CD Pipelines** (e.g., GitHub Actions) | **OIDC Federation** |
