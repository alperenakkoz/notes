# Root User and Others

## AWS Account Root User

- Signs in with the account's email address and password.
- Cannot be deleted.
- Cannot be restricted by IAM policies—only by **Service Control Policies (SCPs)** in member accounts of an AWS Organization.
- **Best practice**: Never create root access keys, always enable **MFA**, and lock away root credentials for emergency/root-only tasks.

## [Tasks That Require the Root User](https://docs.aws.amazon.com/IAM/latest/UserGuide/root-user-tasks.html)

- Modifying account settings (account name, email address, root password)
- Restoring IAM user permissions (e.g., recovering admin access)
- Activating IAM access to the Billing and Cost Management console
- Closing the AWS account
- Changing or canceling an AWS Support plan
- Enabling **MFA Delete** on an S3 bucket
- Editing or deleting an S3 bucket policy (or SQS queue policy) that locks out all other principals
- Configuring an AWS Organizations management account or closing member accounts outside Centralized Root Access

> **Info:** CloudFront key pairs are legacy; AWS recommends **CloudFront key groups** with public keys managed via IAM/API. With **Centralized Root Access** in AWS Organizations, administrators in the management account (or a delegated administrator) can delete member account root credentials and run short-term, task-scoped privileged sessions via `sts:AssumeRoot` (up to 15 minutes) to recover locked S3/SQS policies.

## Comparison

| Feature | AWS Account | IAM User | AWS Account Root User |
| --- | --- | --- | --- |
| **Definition** | Top-level container created when signing up for AWS | Identity created within an account with specific permissions | Initial super-user created automatically with the account |
| **Permissions** | Container for resources and identities (no permissions itself) | Defined by attached IAM policies | **Unrestricted access** to all services, resources, and settings |
| **Creation** | Created at AWS sign-up | Created by an administrator in IAM | Created automatically with the account |
| **Usage** | Billing boundary and resource isolation | Day-to-day resource access (when federation isn't used) | Account-level administration and root-only tasks |
| **Modify Account Settings** | Controlled by IAM/root identities | Only if explicitly permitted by IAM policy | Yes |
| **Billing Access** | Managed via root or delegated IAM permissions | Only if IAM billing access is enabled and granted | Full access |
| **Close AWS Account** | No | No | Yes |
