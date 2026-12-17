# Policy Anatomy

## IAM Policy JSON Elements

| Element | Required? | Purpose & Notes |
| --- | --- | --- |
| **`Version`** | Yes | Policy language version. Always use `"2012-10-17"`. |
| **`Statement`** | Yes | One or more permission statements defining access rules. |
| **`Sid`** | Optional | Statement ID—a unique label to identify the statement. |
| **`Effect`** | Yes | `"Allow"` or `"Deny"`. An explicit `Deny` always overrides an `Allow`. |
| **`Principal`** | Resource-based & trust policies only | Specifies the AWS account, IAM user, role, federated user, or service granted or denied access. Omitted in identity-based policies (where the attached entity is implicitly the principal). |
| **`Action`** | Yes | One or more service-specific API operations (e.g., `s3:ListBucket`, `ec2:StartInstances`). |
| **`Resource`** | Identity-based policies (and most resource-based) | ARN(s) of the AWS resources the actions apply to. |
| **`Condition`** | Optional | Key-value constraints using operators such as `StringEquals`, `IpAddress`, or `DateGreaterThan` (e.g., restricting by IP, time, or MFA). |

---

## Identity-Based vs. Resource-Based Policy Structure

| Structural Aspect | Identity-Based Policy | Resource-Based Policy |
| --- | --- | --- |
| **Attached To** | IAM user, group, or role | AWS resource (e.g., S3 bucket, SQS queue, KMS key) |
| **`Principal` Element** | Omitted (implicit from attached identity) | **Required** (identifies who is granted/denied access) |
| **`Resource` Element** | **Required** (identifies target resource ARNs) | Specifies the target resource ARN(s) |

---

## Example 1: Identity-Based Policy (IAM Policy for a User)

Attached to an IAM user, group, or role to control which actions they can perform on specific EC2 and S3 resources:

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

---

## Example 2: Resource-Based Policy (S3 Bucket Policy)

Attached directly to an S3 bucket. This example allows `SpecificUser` to read from `192.168.1.0/24` and explicitly denies all other principals using a `StringNotEquals` condition on `aws:PrincipalArn`:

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
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::my-example-bucket",
        "arn:aws:s3:::my-example-bucket/*"
      ],
      "Condition": {
        "StringNotEquals": {
          "aws:PrincipalArn": "arn:aws:iam::123456789012:user/SpecificUser"
        }
      }
    }
  ]
}
```
