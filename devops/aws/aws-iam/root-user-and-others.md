# Root user and others

* Root user uses e-mail and password to login.
* Cannot be deleted
* Cannot be limited except for SCP (service control policies)
* Never use root access keys and enable MFA

The tasks you need root account;

* Changing your account settings
* Restore IAM user permission like restore admin rights for user
* Activate IAM access to cost management and billing console
* Close your account
* Change or cancel AWS Support Plan
* Enable MFA Delete on S3 bucket
* Edit or delete s3 bucket policy that includes an invalid VPC
* To create organizations

| **Feature**                       | **AWS Account**                                                                                                               | **AWS Account User (IAM User)**                                                                                                        | **AWS Account Root User**                                                                 |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| **Definition**                    | The overall AWS account that you create when signing up for AWS.                                                              | A user created within an AWS account with specific permissions.                                                                        | The original user created during AWS account setup.                                       |
| **Permissions**                   | Contains all resources and services in AWS, but no specific permissions. It is the container for users, roles, and resources. | Permissions are defined by IAM policies. Users can be granted specific permissions (e.g., read-only, full access) based on their role. | Has **unrestricted access** to all AWS services, resources, and account settings.         |
| **Access Level**                  | N/A (Not a user, just the account itself).                                                                                    | Varies based on IAM policies attached to the user (e.g., can have limited or full access to services).                                 | **Full access** to all AWS services and account settings, including billing and security. |
| **Creation**                      | Created when you sign up for AWS.                                                                                             | Created by an administrator within the AWS account using IAM.                                                                          | Created automatically when you create the AWS account.                                    |
| **Usage**                         | AWS Account is used to manage all AWS resources and billing.                                                                  | IAM Users are used for managing individual access to AWS resources.                                                                    | The root user is primarily used for account-level management and critical tasks.          |
| **Can Modify Account Settings**   | No, permissions are controlled by IAM users or the root user.                                                                 | No, unless granted specific permissions by an IAM policy.                                                                              | Yes, can modify billing, security settings, and other account-wide configurations.        |
| **Access to Billing Information** | No direct access. Root user and IAM users with specific billing permissions can access this.                                  | No, unless granted permissions for billing access via IAM policies.                                                                    | Yes, has full access to billing, payment methods, and account closure.                    |
| **Can Close AWS Account**         | No, only the root user can close the account.                                                                                 | No, IAM users cannot close the AWS account.                                                                                            | Yes, the root user can close the AWS account.                                             |
