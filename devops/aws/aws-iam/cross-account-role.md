# Cross-Account Role

See [Cross-Account Resource Access in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies-cross-account-resource-access.html).

- **Direct resource sharing**: Use a [resource-based policy](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction_access-management.html#intro-access-resource-based-policies) when the target service supports it (e.g., S3, SQS, KMS). A resource-based policy explicitly specifies which `Principal` can access the resource.
- **Role-based access**: Use an IAM role as a proxy when accessing resources in another account that do **not** support resource-based policies (or when you prefer temporary role sessions).

Cross-account role assumption uses `sts:AssumeRole` with a trust policy in the target account:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::111122223333:role/APN-user-name"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

## Confused Deputy & Organization Conditions (SAA-C03)

- **`sts:ExternalId` (Confused Deputy Prevention)**: When granting a **third-party vendor** access to your AWS account via an IAM role, require a unique `sts:ExternalId` condition in the role's trust policy so another customer of that vendor cannot trick the vendor into assuming your role.
- **`aws:PrincipalOrgID`**: Restrict a resource-based policy or trust policy so only principals belonging to accounts inside your **AWS Organization** (e.g., `o-xxxxxxxxxx`) can access the resource.
