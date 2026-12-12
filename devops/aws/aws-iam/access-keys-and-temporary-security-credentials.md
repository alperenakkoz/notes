# Access Keys and Temporary Security Credentials

> As a [best practice](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html), use temporary security credentials (such as IAM roles) instead of creating long-term credentials like access keys. Before creating access keys, review the [alternatives to long-term access keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/security-creds-programmatic-access.html#security-creds-alternatives-to-long-term-access-keys).

You can use access keys to sign programmatic requests to the AWS CLI or AWS API (directly or using the AWS SDK). You're allowed 2 access keys per user.

Access keys consist of two parts: an access key ID (for example, `AKIAIOSFODNN7EXAMPLE`) and a secret access key (for example, `wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY`). You must use both the access key ID and secret access key together to authenticate your requests.

***

[https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html)

You can use the AWS Security Token Service (AWS STS) to create and provide trusted users with temporary security credentials that can control access to your AWS resources. **Temporary security credentials work almost identically to long-term access key credentials**, with the following differences:

* Temporary security credentials are _**short-term**_, as the name implies. They can be configured to last for anywhere from a few minutes to several hours. After the credentials expire, AWS no longer recognizes them or allows any kind of access from API requests made with them.
* Temporary security credentials are **not stored with the user but are generated dynamically** and provided to the user when requested. When (or even before) the temporary security credentials expire, the user can request new credentials, as long as the user requesting them still has permissions to do so.

You can provide access to your AWS resources to users without having to define an AWS identity for them. Temporary credentials are the basis for [roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html) and [identity federation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers.html).

<br>
