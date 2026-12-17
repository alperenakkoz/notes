---
description: Identity and Access Management
---

# AWS IAM

**AWS Identity and Access Management (IAM)** securely controls access to AWS resources by managing **users, groups, roles, and policies**. It follows the principle of **least privilege**, supports **multi-factor authentication (MFA)**, and enables temporary role assumption for both human and programmatic access. IAM is a **global** service (no Region selection).

## Default IAM Quotas

Reference: [IAM Entity Quotas](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_iam-quotas.html#reference_iam-quotas-entities)

| Entity / Limit | Default Quota | Notes |
| --- | --- | --- |
| **IAM Users** | 5,000 per account | — |
| **IAM Groups** | 300 per account | Groups cannot be nested |
| **IAM Roles** | 1,000 per account | Adjustable |
| **Managed Policies per Entity** | 10 per user, group, or role | — |
| **Groups per User** | 10 | — |
| **Active Access Keys per User** | 2 | — |

---

## IAM Identities

| Identity | Credentials | Can Be a `Principal`? | Primary Purpose |
| --- | --- | --- | --- |
| **IAM User** | Long-term (password, access keys) | Yes | Individual human user or workload when federation is not supported |
| **IAM User Group** | None | **No** | Permission container to attach policies to multiple IAM users at once |
| **IAM Role** | Temporary only (via AWS STS) | Yes | Assumable identity for trusted users, applications, or AWS services |

### 1. IAM User

> **Tip:** [IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) recommend using identity federation with temporary credentials for human users instead of IAM users with long-term credentials. Only use IAM users for [specific use cases](https://docs.aws.amazon.com/IAM/latest/UserGuide/gs-identities-iam-users.html) not supported by federation.

An **IAM user** is an entity created in an AWS account representing a human user or workload, consisting of a name and [credentials](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users.html#id_users_creds).

### 2. IAM User Group

A collection of IAM users that simplifies permission management by attaching identity-based policies to the group.

- Groups **cannot** be nested (a group can contain only users, not other groups).
- A group **cannot** be specified as a `Principal` in a resource-based policy because groups are for permissions, not authentication.

### 3. IAM Role

An identity with permission policies that is **assumable** by trusted users, applications, or AWS services. Roles do not have long-term credentials (passwords or access keys); assuming a role issues **temporary security credentials** via AWS STS.

---

## IAM Policies

An **IAM Policy** is a **JSON** document defining what actions are allowed or denied on which resources. **Explicit deny always overrides explicit allow.**

### Managed vs. Inline Policies

Reference: [Managed Policies and Inline Policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-vs-inline.html)

| Policy Attachment | Managed By | Reusability | Lifecycle |
| --- | --- | --- | --- |
| **AWS Managed Policy** | AWS | Standalone, reusable across entities | Maintained and updated by AWS |
| **Customer Managed Policy** | You | Standalone, reusable across entities | Maintained by you independently of attached entities |
| **Inline Policy** | You | Embedded in a single user, group, or role | Deleted automatically when that entity is deleted |

### Policy Types Comparison

| Policy Type | Attached To | Grants Permissions? | Scope / Effect | Key Notes |
| --- | --- | --- | --- | --- |
| **Identity-Based** | IAM user, group, or role | **Yes** | Defines what the identity can do | Managed or inline; omits `Principal` |
| **Resource-Based** | AWS resource (e.g., S3, SQS, KMS) | **Yes** | Defines who can access the resource | Always inline; requires `Principal` |
| **Service Control Policy (SCP)** | Organization root, OU, or member account | **No** (guardrail only) | Maximum permissions for IAM users/roles | Applies to member accounts only (not management account) |
| **Resource Control Policy (RCP)** | Organization root, OU, or member account | **No** (guardrail only) | Maximum permissions for resources | Useful for restricting external principals; member accounts only |
| **Permissions Boundary** | IAM user or role | **No** (ceiling only) | Maximum permissions an identity can have | Intersects with identity-based policies |
| **Session Policy** | STS session at role assumption | **No** (narrows session) | Further narrows permissions for that specific session | Passed programmatically via AWS STS |

### Identity-Based Policies

Attached to an IAM user, group, or role to define what that identity can do. Can be managed or inline.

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

Attached directly to a resource. Always **inline** and must include a [`Principal`](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_principal.html) element.

- **Key Services Supporting Resource-Based Policies**: **S3** (bucket policies), **SQS**, **SNS**, **KMS** (key policies—required), **Lambda**, **API Gateway**, **ECR**, **Secrets Manager**, **VPC Endpoints**, **DynamoDB**, **EventBridge**, and **IAM Role Trust Policies**.
- **Services Without Resource-Based Policies**: **EC2 instances**, **RDS DB instances**, and **EBS volumes** (use IAM Roles + cross-account `sts:AssumeRole` instead). See [AWS services that work with IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_aws-services-that-work-with-iam.html).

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

### Organization Guardrails: SCPs & RCPs

- **Service Control Policies (SCPs)**: Organization-level guardrails that define the **maximum available permissions for IAM users and roles** in member accounts. [Effective permissions](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html#scp-effects-on-permissions) are the intersection of SCPs, RCPs, and identity/resource-based policies.
- **[Resource Control Policies (RCPs)](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_rcps.html)**: Organization-level policies that define the **maximum available permissions for resources** in member accounts (useful for restricting external principals).

> **Note:** Neither SCPs nor RCPs affect the **management account**—they apply only to member accounts (including delegated administrator accounts).

### Permissions Boundaries & Session Policies

- **Permissions Boundaries**: An advanced IAM feature that sets the **maximum permissions** an IAM user or role can have, regardless of other identity-based policies attached to them.
- **Session Policies**: Temporary policies passed when assuming a role via **AWS STS** to further narrow the permissions of that specific session.

### IAM Policy Evaluation Logic (SAA-C03)

Every AWS request starts with an **Implicit Deny** and is evaluated in this order:

```text
Request (starts with Implicit Deny)
  │
  ▼
1. Explicit Deny in ANY policy? ──── Yes ──► DENY (always wins)
  │ No
  ▼
2. Allowed by Org Guardrails (SCPs & RCPs)? ── No ──► DENY (member accounts only)
  │ Yes (intersection)
  ▼
3. Allowed by Identity-Based & Resource-Based Policies?
   • Same account:  Union        (Identity Allow OR Resource Allow)
   • Cross-account: Intersection (Identity Allow AND Resource Allow)
  │ Yes
  ▼
4. Allowed by Permissions Boundary & Session Policy (if present)?
  │ Yes (intersection)
  ▼
ALLOW
```

1. **Explicit Deny** *(any policy)*: An explicit `Deny` in an SCP, RCP, resource-based policy, identity-based policy, permissions boundary, or session policy **always wins**.
2. **Organizations Guardrails (SCPs & RCPs)**: Must allow the action (evaluated by **intersection**; applies only to member accounts).
3. **Resource-Based & Identity-Based Policies**:
   - **Same account**: Combined via **union**—an explicit `Allow` in *either* the identity-based policy or the resource-based policy grants access (unless blocked by a boundary/session policy).
   - **Cross-account**: Requires an explicit `Allow` in **both** the caller's identity-based policy and the target's resource-based policy.
4. **Permissions Boundaries & Session Policies**: Restrict effective permissions via **intersection** (they set a maximum ceiling and never grant permissions on their own).

---

## Role Assumption & Passing

| Concept | API / Policy | Direction / Purpose |
| --- | --- | --- |
| **Role Assumption** | `sts:AssumeRole` | Principal takes on a role's permissions temporarily and receives STS credentials |
| **Trust Policy** | Resource-based policy on the role | Defines **who (trusted entities)** is allowed to assume the role |
| **Role Passing** | `iam:PassRole` | Grants a user/principal permission to assign a role to an AWS service (EC2, Lambda, ECS) |

### Trust Policy & Role Assumption

Calling `sts:AssumeRole` checks the target role's **trust policy**. If authorized, STS returns temporary credentials.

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

---

## [IAM Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html)

- **External Access Findings**: Uses automated reasoning to detect resources (S3 buckets, KMS keys, IAM roles, SQS queues, Lambda functions, Secrets Manager secrets) shared outside your account or AWS Organization (zone of trust).
- **Unused Access Analysis**: Identifies unused IAM roles, unused access keys, and overly permissive policies.
- **Policy Generation**: Generates least-privilege IAM policies automatically based on actual **AWS CloudTrail** activity.

---

## Related Services & Concepts

### AWS Directory Service

Managed directory options for Microsoft Active Directory integration:

| Directory Option | Architecture | On-Premises AD Trust | Best For |
| --- | --- | --- | --- |
| **AWS Managed Microsoft AD** | Full managed AD in AWS | Supports **one-way and two-way forest trusts** | MFA, SSO, RDS/FSx/WorkSpaces integration, and user management in AWS |
| **AD Connector** | Directory gateway/proxy (no cloud user storage or caching) | Forwards authentication directly to on-premises AD | Connecting AWS services to existing on-premises AD without syncing users |
| **Simple AD** | Low-cost, standalone Samba-compatible directory | **Not supported** | Small, standalone workloads that do not need on-premises AD trusts |

### Other Related Concepts

- **Instance Profile**: A container for an IAM role attached to an **EC2 instance**, enabling it to assume the role and obtain temporary credentials.
- **Identity Federation**: Uses external identity providers (e.g., Active Directory, Okta, Google) to authenticate users and issue temporary AWS credentials.
- **Amazon Cognito**: Managed authentication, authorization, and user management for web and mobile apps, supporting both direct sign-up/sign-in and federated identities.
