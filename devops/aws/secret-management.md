# Secret management

**Secret management in AWS** refers to securely storing, accessing, and managing sensitive information, such as API keys, passwords, database credentials, and other secrets required by applications. AWS provides several services to help with this, and understanding how they work can help you implement strong security practices in your cloud infrastructure.

#### **Key AWS Services for Secret Management**

1. **AWS Secrets Manager**
2. **AWS Systems Manager Parameter Store**
3. **AWS Identity and Access Management (IAM)**
4. **AWS Key Management Service (KMS)**

***

#### **1. AWS Secrets Manager**

**AWS Secrets Manager** is a fully managed service designed specifically for managing secrets. It allows you to store, retrieve, and rotate secrets securely.

**Key Features of AWS Secrets Manager:**

* **Secure Storage**: Secrets are encrypted at rest using **AWS KMS** (Key Management Service) and can be retrieved programmatically via the Secrets Manager API.
* **Automatic Secrets Rotation**: Secrets Manager can automatically rotate credentials (e.g., database passwords) according to a schedule, using **Lambda functions**.
* **Access Control**: Secrets Manager integrates with **IAM** for fine-grained access control, ensuring that only authorized users or services can access the secrets.
* **Audit and Monitoring**: Secrets access can be logged via **AWS CloudTrail**, enabling monitoring and auditing of who accessed what secrets and when.
* **Cross-Region Replication**: You can replicate secrets to different regions to support global applications.

***

#### **2. AWS Systems Manager Parameter Store**

**AWS Systems Manager Parameter Store** provides a central location to store configuration data and secrets, such as passwords, database connection strings, or license keys. It’s similar to Secrets Manager but is more focused on parameter storage.

**Key Features of Parameter Store:**

* **Secure String**: Parameters can be stored as **SecureString**, which are encrypted using **AWS KMS**.
* **Versioning**: Supports versioning of parameters, so you can track changes over time.
* **Integration with IAM**: Fine-grained access control via **IAM policies** ensures that only authorized entities can access the secrets.
* **Cost-Effective**: It's free for basic usage, and there's a low cost for more advanced features.

***

#### **3. AWS Key Management Service (KMS)**

**AWS KMS** is used for creating and managing encryption keys, which is crucial for securing secrets stored in **Secrets Manager** and **Parameter Store**. You can use KMS to encrypt and decrypt secrets at rest and control access to the encryption keys.

**Key Features of KMS:**

* **Key Rotation**: KMS can automatically rotate keys for you (a key best practice for secret management).
* **Encryption**: KMS encrypts sensitive data, such as the secrets in Secrets Manager and Parameter Store.
* **Access Control**: Fine-grained access control using **IAM policies** to determine who can use encryption keys.
* **Audit**: **AWS CloudTrail** provides audit logs for all key usage, helping you track who accessed and used encryption keys.

***

| Feature                  | **AWS Secrets Manager**                         | **AWS Systems Manager Parameter Store**                 |
| ------------------------ | ----------------------------------------------- | ------------------------------------------------------- |
| **Primary Use Case**     | Secret storage (API keys, DB credentials, etc.) | Configuration storage (settings, passwords, etc.)       |
| **Automatic Rotation**   | Yes (can rotate secrets like DB credentials)    | No (manual rotation needed, but you can use Lambda)     |
| **Pricing**              | Higher cost (for storing and rotating secrets)  | Free for standard parameters, low cost for SecureString |
| **Encryption**           | Encryption using KMS                            | Encryption using KMS (for SecureString)                 |
| **Versioning**           | Built-in versioning of secrets                  | Versioning supported for parameters                     |
| **Integration with EC2** | Yes, works with IAM roles for EC2 and Lambda    | Yes, also integrates with EC2 and other AWS services    |
