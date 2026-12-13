# Identity Federation

**Identity Federation** lets users managed in an external identity provider (e.g., corporate Active Directory, Okta, or Google) authenticate and obtain **temporary AWS credentials** via AWS STS without creating permanent IAM users. Reference: [Identity Providers and Federation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers.html).

## 1. Enterprise / Workforce Identity Federation

- **AWS IAM Identity Center *(recommended)***: Centrally connects workforce identities (built-in directory, Active Directory, or external SAML 2.0 IdP like Okta/Entra ID) to multiple AWS accounts in an Organization using **Permission Sets**.
- **Direct SAML 2.0 Federation**: Establish a trust between IAM and your corporate IdP (e.g., AD FS). Flow: user logs into corporate IdP → receives a signed **SAML assertion** → calls `sts:AssumeRoleWithSAML` → receives temporary AWS credentials (needed per account if not using IAM Identity Center).
- **Custom Identity Broker**: Used when an on-premises directory does **not** support SAML 2.0 (e.g., legacy LDAP). The broker authenticates the user internally and calls `sts:AssumeRole` or `sts:GetFederationToken` to return temporary AWS credentials.

## 2. Web Identity Federation (Mobile & Web Apps)

- **Amazon Cognito Identity Pools *(recommended for apps)***: Users sign in via **OIDC / OAuth 2.0** providers (**Google, Facebook, Apple, Login with Amazon**) or a **Cognito User Pool**, and Cognito exchanges the token for temporary IAM role credentials—handling token refresh, unauthenticated guest access, and fine-grained IAM mappings automatically.
- **Direct OIDC (`sts:AssumeRoleWithWebIdentity`)**: Supported directly in IAM (commonly used for **GitHub Actions** CI/CD pipelines and **EKS** OIDC providers), though AWS recommends Cognito for consumer mobile/web apps.
