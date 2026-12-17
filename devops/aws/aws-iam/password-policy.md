# Password Policy

Reference: [Account Password Policy for IAM Users](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_passwords_account-policy.html)

## Default vs. Custom Password Policy

| Setting | Default AWS Password Policy | Custom Password Policy Options |
| --- | --- | --- |
| **Length** | 8 to 128 characters | Minimum length configurable from **6 to 128 characters** |
| **Complexity** | Must include at least **3 of 4** character types | Independently selectable character requirements |
| **Account/Email Restriction** | Cannot match AWS account name or email address | Enforced by AWS |
| **Password Expiration** | Never expires | Valid for **1 to 1,095 days** |
| **Reuse Prevention** | None | Block reuse of the last **1 to 24 passwords** |

---

## Supported Character Types

Used by both the default policy (at least 3 of 4 required) and custom policies (individually selectable):

- **Uppercase letters**: `A–Z`
- **Lowercase letters**: `a–z`
- **Numbers**: `0–9`
- **Non-alphanumeric characters**: ``! @ # $ % ^ & * ( ) _ + - = [ ] { } | '``
