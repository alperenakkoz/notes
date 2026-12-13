# AWS STS (Security Token Service)

**AWS Security Token Service (STS)** issues temporary, limited-privilege credentials for IAM users or federated users. See the [AWS STS API Reference](https://docs.aws.amazon.com/STS/latest/APIReference/welcome.html).

- **Endpoints**: Global legacy endpoint (`sts.amazonaws.com`) and **regional endpoints** (e.g., `sts.us-east-1.amazonaws.com`). AWS recommends using regional endpoints for lower latency and higher availability.

## Common Actions

**Credential-issuing actions:**

- `AssumeRole` — Returns temporary credentials for an IAM role (same or cross-account).
- `AssumeRoleWithSAML` — Exchanges a SAML 2.0 assertion for temporary role credentials.
- `AssumeRoleWithWebIdentity` — Exchanges an OAuth 2.0 / OIDC JWT token from a web identity provider for temporary role credentials.
- `GetSessionToken` — Returns temporary credentials for an IAM user (commonly used with MFA).
- `GetFederationToken` — Returns temporary credentials for a federated user.

**Utility actions:**

- `GetCallerIdentity` — Returns details about the IAM user or role making the call.
- `GetAccessKeyInfo` — Returns the AWS account ID for a given access key ID.
- `DecodeAuthorizationMessage` — Decodes an encoded authorization failure message.

## Returned Temporary Credentials

Credential-issuing calls return:

- `AccessKeyId`
- `SecretAccessKey`
- `SessionToken`
- `Expiration`
