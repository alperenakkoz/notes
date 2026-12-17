# AWS STS (Security Token Service)

**AWS Security Token Service (STS)** issues temporary, limited-privilege credentials for IAM users or federated users. Reference: [AWS STS API Reference](https://docs.aws.amazon.com/STS/latest/APIReference/welcome.html).

## Endpoints

| Endpoint Type | Example | Recommendation |
| --- | --- | --- |
| **Regional Endpoints** | `sts.us-east-1.amazonaws.com` | **Recommended** — lower latency and higher availability |
| **Global Legacy Endpoint** | `sts.amazonaws.com` | Legacy fallback |

---

## Common STS API Actions

### Credential-Issuing Actions

| Action | Primary Use Case | Input / Caller |
| --- | --- | --- |
| `AssumeRole` | Returns temporary credentials for an IAM role (same-account or cross-account) | IAM user, role, or AWS service |
| `AssumeRoleWithSAML` | Exchanges a **SAML 2.0 assertion** for temporary role credentials | Enterprise SAML 2.0 IdP user |
| `AssumeRoleWithWebIdentity` | Exchanges an **OAuth 2.0 / OIDC JWT token** for temporary role credentials | Web identity provider / CI/CD / EKS |
| `GetSessionToken` | Returns temporary credentials for an IAM user (commonly used with **MFA**) | IAM user or root user |
| `GetFederationToken` | Returns temporary credentials for a federated user | Custom identity broker / IAM user |

### Utility Actions

| Action | Purpose |
| --- | --- |
| `GetCallerIdentity` | Returns details about the IAM user or role making the call |
| `GetAccessKeyInfo` | Returns the AWS account ID for a given access key ID |
| `DecodeAuthorizationMessage` | Decodes an encoded authorization failure message |

---

## Returned Temporary Credentials

Every credential-issuing STS call returns four fields:

- `AccessKeyId`
- `SecretAccessKey`
- `SessionToken`
- `Expiration`
