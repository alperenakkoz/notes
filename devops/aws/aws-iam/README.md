---
description: Identity and Access Management
---

# AWS IAM

AWS Identity and Access Management (IAM) is a service that helps you securely control access to AWS resources. It enables you to create and manage **users, groups, roles, and permissions** to define who can access your resources and what actions they can perform. With IAM, you can manage both human and programmatic access to your AWS environment, ensuring that only authorized users and services have the necessary permissions to interact with your resources.

It follows the principle of **least privilege**. By defining clear access controls, IAM minimizes the risk of unauthorized access, data breaches, and operational mistakes. It also supports multi-factor authentication (MFA) and role assumption for added security, making it an essential tool for both small and large-scale AWS environments.

## IAM Identities

#### **1- IAM User**

> IAM [best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) recommend that you require human users to use federation with an identity provider to access AWS using temporary credentials instead of using IAM users with long-term credentials. We recommend that you only use IAM users for [specific use cases](https://docs.aws.amazon.com/IAM/latest/UserGuide/gs-identities-iam-users.html) not supported by federated users.

An _IAM user_ is an entity that you create in your AWS account. The IAM user represents the human user or workload who uses the IAM user to interact with AWS resources. An IAM user consists of a name and [credentials](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users.html#id_users_creds).

#### **2- IAM Group**

An IAM user group is a collection of IAM users. User groups let you specify permissions for multiple users, which can make it easier to manage the permissions for those users.&#x20;

You can attach an identity-based policy to a user group so that all of the users in the user group receive the policy's permissions. You cannot identify a user group as a `Principal` in a policy (such as a resource-based policy) because groups relate to permissions, not authentication, and principals are authenticated IAM entities.

#### **3- IAM Role**

An IAM role is similar to an IAM user, in that it is an AWS identity with permission policies that determine what the identity can and cannot do in AWS. However, instead of being uniquely associated with one person, a role is intended to be assumable by anyone who needs it. Also, a role does not have standard long-term credentials such as a password or access keys associated with it. Instead, when you assume a role, it provides you with temporary security credentials for your role session.

You can use roles to delegate access to users, applications, or services that don't normally have access to your AWS resources.&#x20;

***

[https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_iam-quotas.html#reference_iam-quotas-entities](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_iam-quotas.html#reference_iam-quotas-entities)

IAM quotas

***

#### [**IAM Access Analyzer**](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html)

**IAM Access Analyzer** helps you identify and review resources that are shared with external entities, ensuring that your AWS resources are not inadvertently exposed to unauthorized access.&#x20;

***

**AWS IAM Policy**

An **IAM Policy** is a document that defines permissions in AWS. Policies are written in **JSON** and specify what actions are allowed or denied on which resources. Policies are used to grant access to AWS resources for users, groups, roles, or services. Explicit deny > explicit allow

* **Managed Policies** are standalone IAM policies that are created and maintained either by AWS (AWS Managed Policies) or by you (Customer Managed Policies). These policies are reusable and can be attached to multiple IAM users, groups, or roles.
* **Inline Policies** are policies that are embedded directly within a specific IAM user, group, or role. They are not reusable, and they are deleted if the entity they are attached to is deleted.

#### **Identity-Based Policies**

Identity-based policies are attached to an IAM user, group, or role. These policies let you specify what that identity can do (its permissions). Identity-based policies can be [managed or inline](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-vs-inline.html).

* ```json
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

#### **Resource-Based Policies**

Resource-based policies are attached to a resource. For example, you can attach resource-based policies to Amazon S3 buckets, Amazon SQS queues, VPC endpoints, AWS Key Management Service encryption keys, and Amazon DynamoDB tables and streams. For a list of services that support resource-based policies, see [AWS services that work with IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_aws-services-that-work-with-iam.html).

With resource-based policies, you can specify who has access to the resource and what actions they can perform on it. Resource-based policies are **inline only**, not managed.

You must use the `Principal` element in [resource-based policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_identity-vs-resource.html).

[https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_principal.html](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_principal.html)

* ```json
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

#### **SCP (Service Control Policies)**

Service control policies (SCPs) are a type of organization policy that you can use to manage permissions in your organization. SCPs offer central control over the **maximum available permissions** **for the IAM users and IAM roles** in your organization.&#x20;

The [effective permissions](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html#scp-effects-on-permissions) are the logical intersection between what is allowed by the SCP and [resource control policies (RCPs)](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_rcps.html) and what is allowed by the identity-based and resource-based policies.

> SCPs don't affect users or roles in the management account. They affect only the member accounts in your organization. This also means that SCPs apply to member accounts that are designated as delegated administrators.

#### [**RCP** ](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_rcps.html)**(Resource Control Policies)**&#x20;

Use an RCP when you need to restrict IAM principals that are external to your organization accounts making requests to access resources within your organization’s member accounts. RCPs offer central control over the **maximum available permissions for resources** in your organization.

> RCPs don't affect resources in the management account. They only affect resources in the member accounts within your organization. This also means that RCPs apply to member accounts that are designated as delegated administrators.

#### **Permission Boundaries**

A **Permission Boundary** is an advanced feature in IAM that sets the maximum permissions a user or role can have, even if they are granted more permissions via other policies. Permission boundaries help restrict the permissions a user or role can inherit, regardless of other policies attached to them.

#### **Session Policies**

**Session Policies** are temporary policies that you can attach when assuming a role. They allow you to further restrict the permissions granted to the temporary credentials issued by **STS** (Security Token Service).

***

#### **Role Assuming**

**Role Assuming** is the act of taking on a **role's permissions** for a temporary period. IAM roles are typically assumed by AWS services (like EC2 or Lambda), IAM users, or users from other AWS accounts.

* **How It Works**: The user, service, or account requests to assume a role by calling the `sts:AssumeRole` API. If the request is authorized (via a **trust policy**), temporary credentials are provided that allow access to the resources defined by the role's permissions.

#### **Trust Policy**

A **Trust Policy** is a special type of policy that defines **who can assume** a particular IAM role. It is attached to the role itself and determines the **trusted entities** (e.g., users, services, or other AWS accounts) that are allowed to assume the role.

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

#### **Role Passing**

**Role Passing** is the process by which an IAM role is **passed** to a service like **EC2**, **Lambda**, or **ECS** so that the service can assume the role and access resources on behalf of the entity (e.g., a user, service, or application).

[https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html)

```json
{
    "Version":"2012-10-17",		 	 	 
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

#### **AWS Directory Service**

**AWS Directory Service** is a managed service that allows you to connect your AWS resources to a **Microsoft Active Directory** (AD) or **Simple AD** (a low-cost, self-managed directory). It provides **identity and access management** capabilities for applications running on AWS.

* **Use Case**: AWS Directory Service is often used for **Single Sign-On (SSO)**, managing users and computers, and integrating on-premises **Active Directory** with AWS.

#### **Identity Federation**

**Identity Federation** allows you to use existing identities from an **external identity provider** (such as **Active Directory**, **Okta**, **Google**, or **Facebook**) to authenticate users and grant them temporary access to AWS resources.

#### **Instance Profile**

An **Instance Profile** is a container for an IAM role that is used by an **EC2 instance** to access AWS resources. When you launch an EC2 instance, you associate an instance profile with it, allowing the instance to assume a role and gain temporary credentials to access resources like **S3** or **DynamoDB**.

#### **Amazon Cognito**

**Amazon Cognito** is a service that provides **authentication**, **authorization**, and **user management** for web and mobile apps. It allows you to add user sign-up, sign-in, and access control to your applications easily, supporting both **federated identities** and **direct user authentication**.

