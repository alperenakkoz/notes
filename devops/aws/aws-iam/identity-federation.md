# Identity Federation

**Identity Federation** lets users managed in an external identity provider (e.g., corporate Active Directory or Google) authenticate and obtain temporary AWS credentials without creating IAM users. See [Identity Providers and Federation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers.html).

AWS supports two main types of identity federation:

## 1. Enterprise Identity Federation

- **SAML 2.0** (e.g., Microsoft Active Directory / AD FS, Okta)
- **Custom Identity Broker** (authenticates users against an internal directory and calls AWS STS)

## 2. Web Identity Federation

- **OpenID Connect (OIDC) 1.0** (built on top of OAuth 2.0)
- Public providers such as **Login with Amazon**, **Facebook**, and **Google** (typically integrated via **Amazon Cognito**)
