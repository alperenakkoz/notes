# AWS Single Sign-On (IAM Identity Center)

> **Info:** **AWS Single Sign-On (AWS SSO)** was renamed to **[AWS IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html)**.

IAM Identity Center lets you create or connect workforce identities **once** and centrally manage access across all accounts in your AWS Organization and supported applications.

## Identity Sources

- Identity Center directory (built-in)
- Active Directory (AWS Managed Microsoft AD or self-managed via AD Connector)
- External SAML 2.0 Identity Provider (IdP)

## Centrally Managed Access

- **Permission Sets**: Reusable collections of IAM policies (AWS managed, customer managed, inline, and permissions boundaries) defined once in IAM Identity Center and automatically provisioned as IAM roles into assigned AWS member accounts.
- **ABAC (Attribute-Based Access Control)**: Maps user attributes from your IdP (e.g., `Department`, `CostCenter`) to IAM session tags so one permission set can dynamically scope access to matching tagged AWS resources.
- **Applications**: Single-click access through the AWS access portal to AWS accounts, AWS-managed apps (e.g., Amazon Quick, Managed Grafana), and custom SAML 2.0 SaaS apps.
- **Organization vs. Account Instance**: Organization instances *(recommended)* span all accounts in **AWS Organizations**; Account instances are isolated to a single AWS account.

<figure><img src="https://d2908q01vomqb2.cloudfront.net/22d200f8670dbdb3e253a90eee5098477c95c23d/2017/12/07/AM_AWSSSOUseCases_120717a.png" alt="AWS SSO Use Cases"><figcaption></figcaption></figure>
