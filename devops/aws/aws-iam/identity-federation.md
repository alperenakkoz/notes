# Identity Federation

**Identity Federation** lets users managed in an external identity provider (e.g., corporate Active Directory, Okta, or Google) authenticate and obtain **temporary AWS credentials** via AWS STS without creating permanent IAM users. Reference: [Identity Providers and Federation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers.html).

```text
User / App ──► External Identity Provider (IdP)
                     │ (signed SAML assertion or OIDC/OAuth 2.0 token)
                     ▼
               AWS STS / Cognito
                     │ (temporary security credentials)
                     ▼
               AWS Resources
```

## Federation Options Comparison

| Pattern | Category | Protocol / STS API | Scope / Use Case |
| --- | --- | --- | --- |
| **AWS IAM Identity Center** *(recommended)* | Workforce | Built-in, AD, or SAML 2.0 (via Permission Sets) | Centralized multi-account access across AWS Organizations |
| **Direct SAML 2.0 Federation** | Workforce | SAML 2.0 → `sts:AssumeRoleWithSAML` | Corporate IdP (e.g., AD FS) configured per AWS account |
| **Custom Identity Broker** | Workforce (Legacy) | Internal auth → `sts:AssumeRole` or `sts:GetFederationToken` | On-premises directories that do **not** support SAML 2.0 (e.g., legacy LDAP) |
| **Amazon Cognito Identity Pools** *(recommended)* | Mobile / Web Apps | OIDC / OAuth 2.0 / Cognito User Pool → STS | Consumer apps needing token refresh, guest access, and fine-grained IAM mappings |
| **Direct OIDC Federation** | CI/CD & Workloads | OIDC JWT → `sts:AssumeRoleWithWebIdentity` | GitHub Actions CI/CD pipelines and EKS OIDC providers |

---

## 1. Enterprise / Workforce Identity Federation

### AWS IAM Identity Center *(Recommended)*

Centrally connects workforce identities (built-in directory, Active Directory, or external SAML 2.0 IdP like Okta/Entra ID) to multiple AWS accounts in an Organization using **Permission Sets**.

### Direct SAML 2.0 Federation

Establishes a trust relationship between IAM and your corporate IdP (e.g., AD FS). Must be configured **per account** if not using IAM Identity Center.

```text
User ──► Corporate IdP ──► Signed SAML Assertion ──► sts:AssumeRoleWithSAML ──► Temporary AWS Credentials
```

### Custom Identity Broker

Used when an on-premises directory does **not** support SAML 2.0 (e.g., legacy LDAP). The broker authenticates the user internally and calls `sts:AssumeRole` or `sts:GetFederationToken` to return temporary AWS credentials.

---

## 2. Web Identity Federation (Mobile, Web Apps & CI/CD)

### Amazon Cognito Identity Pools *(Recommended for Apps)*

Users sign in via **OIDC / OAuth 2.0** providers (**Google, Facebook, Apple, Login with Amazon**) or a **Cognito User Pool**, and Cognito exchanges the token for temporary IAM role credentials—handling token refresh, unauthenticated guest access, and fine-grained IAM mappings automatically.

### Direct OIDC (`sts:AssumeRoleWithWebIdentity`)

Supported directly in IAM and commonly used for **GitHub Actions** CI/CD pipelines and **EKS** OIDC providers.

> **Tip:** For consumer mobile and web applications, AWS recommends **Amazon Cognito Identity Pools** over direct OIDC federation.
