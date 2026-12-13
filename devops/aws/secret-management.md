# Secret Management

**Secret management in AWS** involves securely storing, accessing, auditing, and rotating sensitive data such as API keys, passwords, and database credentials.

## Key AWS Services

1. **AWS Secrets Manager**: Purpose-built service for storing, retrieving, and automatically rotating secrets.
2. **AWS Systems Manager Parameter Store**: Hierarchical storage for configuration data and secrets.
3. **AWS Key Management Service (KMS)**: Creates and manages cryptographic keys used to encrypt secrets at rest.
4. **AWS Identity and Access Management (IAM)**: Provides fine-grained access control over who and what can read or manage secrets and encryption keys.

---

## 1. AWS Secrets Manager

**AWS Secrets Manager** is a fully managed service designed specifically for managing application secrets throughout their lifecycle.

* **Secure Storage**: Encrypts secrets at rest with **AWS KMS** and serves them programmatically over TLS via API.
* **Automatic Rotation**: Automatically rotates credentials (such as Amazon RDS, DocumentDB, or Redshift passwords) on a schedule using **AWS Lambda**.
* **Access Control & Auditing**: Integrates with **IAM** for fine-grained permissions and **AWS CloudTrail** for access logging.
* **Cross-Region Replication**: Replicates secrets across AWS Regions for multi-Region applications and disaster recovery.

---

## 2. AWS Systems Manager Parameter Store

**Parameter Store** provides centralized, hierarchical storage for configuration data and secrets (e.g., `/app/prod/db-url`).

* **SecureString**: Stores sensitive parameters encrypted at rest with **AWS KMS**.
* **Versioning & Policies**: Tracks parameter history and supports expiration or notification policies (on Advanced tier).
* **IAM Integration**: Enforces fine-grained access control per parameter path.
* **Cost-Effective**: Standard parameters (including `SecureString`, up to 10,000 parameters and 4 KB each) are **free**; Advanced parameters (up to 8 KB, parameter policies) and higher API throughput incur charges.

---

## 3. AWS Key Management Service (KMS)

**AWS KMS** manages the encryption keys that protect secrets in Secrets Manager and Parameter Store.

* **Encryption & Key Rotation**: Encrypts sensitive data at rest and supports automatic annual key rotation for customer managed keys.
* **Access Control & Auditing**: Uses key policies and **IAM** for access control, with all key usage logged in **AWS CloudTrail**.

---

## Secrets Manager vs. Parameter Store

| Feature | **AWS Secrets Manager** | **SSM Parameter Store** |
| --- | --- | --- |
| **Primary Use Case** | Secret storage and lifecycle management (DB credentials, API keys) | Application configuration data and secrets |
| **Automatic Rotation** | Built-in (via AWS Lambda) | Not built-in (requires custom automation, e.g., EventBridge + Lambda) |
| **Pricing** | Per-secret monthly fee + API call charges | Free for Standard tier (including `SecureString`); paid for Advanced tier and high throughput |
| **Encryption** | Always encrypted with AWS KMS | Optional AWS KMS encryption (`SecureString`) |
| **Max Size** | Up to 64 KB | 4 KB (Standard) / 8 KB (Advanced) |
| **Versioning** | Built-in staging labels (`AWSCURRENT`, `AWSPREVIOUS`) | Built-in version numbers |
| **Cross-Region Replication** | Built-in | Not built-in |
