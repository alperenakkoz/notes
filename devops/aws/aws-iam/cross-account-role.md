# Cross-Account Role

Reference: [Cross-Account Resource Access in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies-cross-account-resource-access.html)

## Direct Resource Sharing vs. Cross-Account Role Assumption

| Aspect | Direct Resource Sharing (Resource-Based Policy) | Role-Based Access (`sts:AssumeRole`) |
| --- | --- | --- |
| **Mechanism** | Resource-based policy on the target resource specifies the external `Principal` | Caller assumes an IAM role in the target account via `sts:AssumeRole` |
| **Supported Services** | Services supporting resource-based policies (e.g., **S3, SQS, KMS**) | **Any** AWS service (required for EC2, RDS, EBS, etc.) |
| **Credentials Used** | Caller keeps their existing credentials | Caller switches to **temporary role session credentials** |
| **When to Use** | Simple cross-account sharing on supported services | Services without resource-based policies, or when temporary role sessions are preferred |

---

## Cross-Account Role Assumption Flow

```text
Account A (Caller) ──► sts:AssumeRole ──► Account B IAM Role (Trust Policy)
                                                  │
                                                  ▼
                                        Temporary STS Credentials
                                                  │
                                                  ▼
                                        Access Account B Resources
```

The target account defines a **trust policy** on the IAM role specifying which external principal can call `sts:AssumeRole`:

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

---

## Security Conditions for Cross-Account Access (SAA-C03)

| Condition Key | Purpose | Where Used |
| --- | --- | --- |
| **`sts:ExternalId`** | Prevents the **confused deputy** problem when granting a third-party vendor access to your account | Role trust policy |
| **`aws:PrincipalOrgID`** | Restricts access to principals belonging to accounts inside your **AWS Organization** (e.g., `o-xxxxxxxxxx`) | Resource-based policy or role trust policy |

### `sts:ExternalId` (Confused Deputy Prevention)

When granting a **third-party vendor** access to your AWS account via an IAM role, require a unique `sts:ExternalId` condition in the role's trust policy so another customer of that vendor cannot trick the vendor into assuming your role.

### `aws:PrincipalOrgID` (Organization-Wide Restriction)

Restrict a resource-based policy or trust policy so only principals belonging to accounts inside your **AWS Organization** (e.g., `o-xxxxxxxxxx`) can access the resource.
