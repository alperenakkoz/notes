# Root User and Others

## Account, Root User & IAM User Comparison

| Feature | AWS Account | AWS Account Root User | IAM User |
| --- | --- | --- | --- |
| **Definition** | Top-level container created when signing up for AWS | Initial super-user created automatically with the account | Identity created within an account with specific permissions |
| **Permissions** | Container for resources and identities (no permissions itself) | **Unrestricted access** to all services, resources, and settings | Defined by attached IAM policies |
| **Creation** | Created at AWS sign-up | Created automatically with the account | Created by an administrator in IAM |
| **Usage** | Billing boundary and resource isolation | Account-level administration and root-only tasks | Day-to-day resource access (when federation isn't used) |
| **Modify Account Settings** | Controlled by IAM/root identities | Yes | Only if explicitly permitted by IAM policy |
| **Billing Access** | Managed via root or delegated IAM permissions | Full access | Only if IAM billing access is enabled and granted |
| **Close AWS Account** | No | Yes | No |

---

## AWS Account Root User

- Signs in with the account's email address and password.
- **Cannot be deleted.**
- **Cannot be restricted by IAM policies**—only by **Service Control Policies (SCPs)** in member accounts of an AWS Organization.

> **Warning:** Never create root access keys, always enable **MFA**, and lock away root credentials for emergency or root-only tasks.

---

## [Tasks That Require the Root User](https://docs.aws.amazon.com/IAM/latest/UserGuide/root-user-tasks.html)

- Modifying account settings (account name, email address, root password)
- Restoring IAM user permissions (e.g., recovering admin access)
- Activating IAM access to the Billing and Cost Management console
- Closing the AWS account
- Changing or canceling an AWS Support plan
- Enabling **MFA Delete** on an S3 bucket
- Editing or deleting an S3 bucket policy (or SQS queue policy) that locks out all other principals
- Configuring an AWS Organizations management account or closing member accounts outside Centralized Root Access

---

## Modern Alternatives to Root Credentials

### Centralized Root Access (AWS Organizations)

With **Centralized Root Access**, administrators in the management account (or a delegated administrator) can:

- Delete member account root credentials centrally.
- Run short-term, task-scoped privileged sessions via `sts:AssumeRoot` (up to **15 minutes**) to perform root-only recovery tasks such as unlocking S3 bucket or SQS queue policies.

### CloudFront Key Groups

> **Note:** CloudFront key pairs (which historically required the root user) are legacy. AWS recommends **CloudFront key groups** with public keys managed via IAM/API instead.
