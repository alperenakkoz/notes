# Policy anatomy

* **Version**
  * Specifies the version of the policy language to use.
  * AWS recommends using the latest version: `"2012-10-17"`.
* **Statement**
  * A policy can contain one or more statements.
  * Each statement contains permissions and access rules.
* **Sid** (Optional)
  * Statement ID, a unique identifier for the statement within the policy. To identify the statement more easily.
* **Effect**
  * Values: `"Allow"` or `"Deny"`.
  * Deny takes precedence over Allow in policy evaluation.
* **Principal** (Required in some circumstances)
  * Defines the user, account, role, or AWS STS federated user that the policy is granting or denying access to.
  * Required for resource-based policies (e.g., S3 bucket policies).
  * In IAM policies, the principal is implicitly the user, group, or role to which the policy is attached.
* **Action**
  * Specifies the list of actions that the policy allows or denies.
  * Actions are AWS service-specific API calls (e.g., `s3:ListBucket`, `ec2:StartInstances`).
  * You can include multiple actions in an array.
* **Resource** (Required in some circumstances)
  * Specifies which AWS resources the actions apply to.
  * For IAM policies, this is required to define which resources (e.g., EC2 instances, S3 buckets) are affected by the actions.
  * In resource-based policies (e.g., S3 bucket policies), this element may or may not be required depending on the resource.
* **Condition** (Optional)
  * Defines the conditions under which the policy grants permission.
  * Conditions are key-value pairs that can use operators like `StringEquals`, `IpAddress`, `DateGreaterThan`, etc.
  * Allows for more granular control over when or where the policy applies (e.g., based on time, IP address, MFA, etc.).

#### **Resource-Based Policy (S3 Bucket Policy)**

A **Resource-Based Policy** is attached directly to a resource, such as an S3 bucket, to specify who can access it and under what conditions. In this example, we’ll allow a specific IAM user to read from an S3 bucket but deny access to others.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowReadFromSpecificUser",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:user/SpecificUser"
      },
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::my-example-bucket",
        "arn:aws:s3:::my-example-bucket/*"
      ],
      "Condition": {
        "IpAddress": {
          "aws:SourceIp": "192.168.1.0/24"
        }
      }
    },
    {
      "Sid": "DenyAllOtherAccess",
      "Effect": "Deny",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::my-example-bucket",
        "arn:aws:s3:::my-example-bucket/*"
      ],
      "Principal": "*"
    }
  ]
}
```

#### **Identity-Based Policy (IAM Policy for a User)**

An **Identity-Based Policy** is attached directly to an IAM user, group, or role to control the actions they can perform on resources. Here, we’ll create an IAM policy for a user to allow access to EC2 instances and S3 buckets.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowEC2Actions",
      "Effect": "Allow",
      "Action": [
        "ec2:StartInstances",
        "ec2:StopInstances",
        "ec2:DescribeInstances"
      ],
      "Resource": "arn:aws:ec2:us-west-2:123456789012:instance/*"
    },
    {
      "Sid": "AllowS3Actions",
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::my-example-bucket",
        "arn:aws:s3:::my-example-bucket/*"
      ]
    }
  ]
}
```
