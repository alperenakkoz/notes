# AWS STS ( Security Token Service )

* Temporary, limited-privilege credentials for IAM users or federated users.
* It's a global service. sts.amazonaws.com endpoint.
* Actions to get STS;
  * **AssumeRole**
  * **AssumeRoleWithSAML**
  * **AssumeRoleWithWebIdentity :** Sends OAuth 2.0 then takes JWT from provider then AssumeRoleWithWebIdentity and takes credentials.
  * GetSessionToken
  * GetCallerIdentity
  * GetAccessKeyInfo
  * DecodeAuthorizationMessage
* Will return;
  * **AccessKeyID**
  * **SecretAccessKey**
  * SessionToken
  * Expiration
