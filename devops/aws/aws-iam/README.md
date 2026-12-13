---
description: Identity and Access Management
---

# AWS IAM

**AWS Identity and Access Management (IAM)** securely controls access to AWS resources by managing **users, groups, roles, and policies**. It follows the principle of **least privilege**, supports **multi-factor authentication (MFA)**, and enables temporary role assumption for both human and programmatic access.

See [IAM Entity Quotas](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_iam-quotas.html#reference_iam-quotas-entities) for service limits.

## IAM Identities

### 1. IAM User

> **Info:** [IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) recommend using identity federation with temporary credentials for human users instead of IAM users with long-term credentials. Only use IAM users for [specific use cases](https://docs.aws.amazon.com/IAM/latest/UserGuide/gs-identities-iam-users.html) not supported by federation.

An **IAM user** is an entity created in an AWS account representing a human user or workload, consisting of a name and [credentials](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users.html#id_users_creds).

### 2. IAM User Group

A collection of IAM users that simplifies permission management by attaching identity-based policies to the group.

- A group **cannot** be specified as a `Principal` in a resource-based policy because groups are for permissions, not authentication.

### 3. IAM Role

An identity with permission policies that is **assumable** by trusted users, applications, or AWS services. Roles do not have long-term credentials (passwords or access keys); assuming a role issues **temporary security credentials** via AWS STS.

## [IAM Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html)

Identifies and helps review resources shared with external entities so you can detect unintended public or cross-account access.

## IAM Policies

An **IAM Policy** is a **JSON** document defining what actions are allowed or denied on which resources. **Explicit deny always overrides explicit allow.**

- **Managed Policies**: Standalone, reusable policies maintained by AWS (**AWS Managed**) or by you (**Customer Managed**).
- **Inline Policies**: Embedded directly into a single user, group, or role; deleted when that entity is deleted.

### Identity-Based Policies

Attached to an IAM user, group, or role to define what that identity can do. Can be [managed or inline](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-vs-inline.html).

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::example-bucket/*"
    }
  ]
}
```

### Resource-Based Policies

Attached directly to a resource (e.g., S3 buckets, SQS queues, VPC endpoints, KMS keys, DynamoDB tables). Always **inline** and must include a [`Principal`](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_principal.html) element. See [AWS services that work with IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_aws-services-that-work-with-iam.html).

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:user/example-user"
      },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::example-bucket/*"
    }
  ]
}
```

### Service Control Policies (SCPs)

Organization-level guardrails that define the **maximum available permissions for IAM users and roles** in member accounts. [Effective permissions](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html#scp-effects-on-permissions) are the intersection of SCPs, RCPs, and identity/resource-based policies.

> **Info:** SCPs do **not** affect the management account—only member accounts (including delegated administrator accounts).

### [Resource Control Policies (RCPs)](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_rcps.html)

Organization-level policies that define the **maximum available permissions for resources** in member accounts (useful for restricting external principals).

> **Info:** Like SCPs, RCPs apply only to member accounts, not the management account.

### Permissions Boundaries

An advanced IAM feature that sets the **maximum permissions** an IAM user or role can have, regardless of other identity-based policies attached to them.

### Session Policies

Temporary policies passed when assuming a role via **AWS STS** to further narrow the permissions of that specific session.

## Role Assumption & Passing

### Role Assumption

Taking on a role's permissions temporarily by calling `sts:AssumeRole`. If authorized by the role's **trust policy**, STS returns temporary credentials.

### Trust Policy

A resource-based policy attached to an IAM role that defines **who (trusted entities)** can assume the role.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

### [Role Passing (`iam:PassRole`)](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html)

Allows a user or principal to pass an IAM role to an AWS service (such as EC2, Lambda, or ECS) so the service can assume it.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "iam:GetRole",
        "iam:PassRole"
      ],
      "Resource": "arn:aws:iam::111122223333:role/EC2-roles-for-XYZ-*"
    }
  ]
}
```

## Related Services & Concepts

- **AWS Directory Service**: Managed directory options for connecting AWS resources to **Microsoft Active Directory** (AWS Managed Microsoft AD, AD Connector) or **Simple AD** (a low-cost, managed Samba-compatible directory). Commonly used for SSO and AD integration.
- **Identity Federation**: Uses external identity providers (e.g., Active Directory, Okta, Google) to authenticate users and issue temporary AWS credentials.
- **Instance Profile**: A container for an IAM role attached to an **EC2 instance**, enabling it to assume the role and obtain temporary credentials.
- **Amazon Cognito**: Managed authentication, authorization, and user management for web and mobile apps, supporting both direct sign-up/sign-in and federated identities.
