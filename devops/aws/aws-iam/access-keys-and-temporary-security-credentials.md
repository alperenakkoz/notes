# Access Keys and Temporary Security Credentials

> **Info:** As an [IAM best practice](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html), use temporary security credentials (such as IAM roles) instead of long-term access keys. Review the [alternatives to long-term access keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/security-creds-programmatic-access.html#security-creds-alternatives-to-long-term-access-keys) before creating them.

## Access Keys

Access keys sign programmatic requests to the AWS CLI or AWS API (directly or via an AWS SDK). Each IAM user can have up to **2 active access keys**.

An access key has two parts used together to authenticate requests:

- **Access Key ID**: e.g., `AKIAIOSFODNN7EXAMPLE`
- **Secret Access Key**: e.g., `wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY`

## [Temporary Security Credentials](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html)

Issued by **AWS Security Token Service (AWS STS)**, temporary security credentials work almost identically to long-term access keys (plus a session token), with key differences:

- **Short-term & Configurable Duration**:
  - `sts:AssumeRole` / `AssumeRoleWithSAML` / `AssumeRoleWithWebIdentity`: Default **1 hour**, configurable from **15 minutes to 12 hours** (role chaining is capped at **1 hour**).
  - `sts:GetSessionToken` / `GetFederationToken`: Default **12 hours**, configurable from **15 minutes to 36 hours**.
  - Once expired, AWS rejects all requests signed with them.
- **Dynamically generated**: Not stored with the user; requested on demand and refreshed as long as the caller still has permission.
- **Preferred Alternatives to Long-Term Access Keys**: IAM Identity Center (CLI SSO) for humans, IAM Roles / Instance Profiles for EC2/ECS/Lambda, IAM Roles Anywhere for on-premises workloads (using X.509 certs), and OIDC federation for CI/CD (e.g., GitHub Actions).

Temporary credentials are the foundation for [IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html) and [identity federation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers.html), allowing access without creating permanent IAM users.
