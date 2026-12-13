# Password Policy

See [Account Password Policy for IAM Users](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_passwords_account-policy.html).

## Default AWS Password Policy

If an administrator does not configure a custom policy, IAM user passwords must meet the AWS default:

- **Length**: 8 to 128 characters
- **Complexity**: At least 3 of the following character types—uppercase, lowercase, numbers, and non-alphanumeric characters (``! @ # $ % ^ & * ( ) _ + - = [ ] { } | '``)
- **Restrictions**: Cannot match your AWS account name or email address
- **Expiration**: Passwords never expire by default

## Custom Password Policy Options

When configuring a custom password policy for your account, you can set:

- **Minimum length**: 6 to 128 characters
- **Character requirements** (selectable):
  - At least one uppercase letter (`A–Z`)
  - At least one lowercase letter (`a–z`)
  - At least one number (`0–9`)
  - At least one non-alphanumeric character (``! @ # $ % ^ & * ( ) _ + - = [ ] { } | '``)
- **Password expiration**: Valid for 1 to 1,095 days
- **Prevent password reuse**: Block reuse of the last 1 to 24 passwords
