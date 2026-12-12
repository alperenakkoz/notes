# Password policy

[https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_passwords_account-policy.html](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_passwords_account-policy.html)

If an administrator does not set a custom password policy, IAM user passwords must meet the default AWS password policy.

The default password policy enforces the following conditions:

* Minimum password length of 8 characters and a maximum length of 128 characters
* Minimum of three of the following mix of character types: uppercase, lowercase, numbers, and non-alphanumeric character (`! @ # $ % ^ & * ( ) _ + - = [ ] { } | '`)
* Not be identical to your AWS account name or email address
* Never expire password

### Custom password policy options <a href="#password-policy-details" id="password-policy-details"></a>

When you configure a custom password policy for your account, you can specify the following conditions:

* Password minimum length – You can specify a minimum of 6 characters and a maximum of 128 characters.
* Password strength – You can select any of the following checkboxes to define the strength of your IAM user passwords:
  * Require at least one uppercase letter from the Latin alphabet (A–Z)
  * Require at least one lowercase letter from the Latin alphabet (a–z)
  * Require at least one number
  * Require at least one nonalphanumeric character `! @ # $ % ^ & * ( ) _ + - = [ ] { } | '`
* Turn on password expiration – You can select and specify a minimum of 1 and a maximum of 1,095 days that IAM user passwords are valid after they are set.
* Prevent password reuse – You can prevent IAM users from reusing a specified number of previous passwords. You can specify a minimum number of 1 and a maximum number of 24 previous passwords that can't be repeated.

<br>
