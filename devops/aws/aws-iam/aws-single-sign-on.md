# AWS Single Sign-On (IAM Identity Center)

> **Note:** **AWS Single Sign-On (AWS SSO)** was renamed to **[AWS IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html)**.

IAM Identity Center lets you create or connect workforce identities **once** and centrally manage access across all accounts in your AWS Organization and supported applications.

## Organization Instance vs. Account Instance

| Instance Type | Scope | Recommendation |
| --- | --- | --- |
| **Organization Instance** | Spans all accounts in **AWS Organizations** | **Recommended** for multi-account environments |
| **Account Instance** | Isolated to a single AWS account | Only when single-account isolation is needed |

---

## Identity Sources

- **Identity Center Directory**: Built-in user and group store.
- **Active Directory**: Connects to **AWS Managed Microsoft AD** or a self-managed AD via **AD Connector**.
- **External SAML 2.0 Identity Provider (IdP)**: Connects corporate IdPs (e.g., Okta, Microsoft Entra ID).

---

## Core Capabilities

### Permission Sets

Reusable collections of IAM policies (AWS managed, customer managed, inline, and permissions boundaries) defined once in IAM Identity Center and automatically provisioned as IAM roles into assigned AWS member accounts.

### Attribute-Based Access Control (ABAC)

Maps user attributes from your IdP (e.g., `Department`, `CostCenter`) to IAM session tags so one permission set can dynamically scope access to matching tagged AWS resources.

### Applications & AWS Access Portal

Single-click access through the AWS access portal to AWS accounts, AWS-managed apps (e.g., Amazon Quick, Managed Grafana), and custom SAML 2.0 SaaS apps.

<figure><img src="https://d2908q01vomqb2.cloudfront.net/22d200f8670dbdb3e253a90eee5098477c95c23d/2017/12/07/AM_AWSSSOUseCases_120717a.png" alt="AWS SSO Use Cases"><figcaption></figcaption></figure>
