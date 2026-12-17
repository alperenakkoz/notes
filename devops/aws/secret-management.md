# Secret Management

**Secret management in AWS** involves securely storing, accessing, auditing, and rotating sensitive data such as API keys, passwords, and database credentials.

```text
Application / User ──(IAM Policy)──► Secrets Manager / Parameter Store
                                            │
                                            ▼ (Encrypts / Decrypts at rest)
                                         AWS KMS
```

## Core Services Overview

| Service | Role in Secret Management |
| --- | --- |
| **AWS Secrets Manager** | Purpose-built service for storing, retrieving, and automatically rotating application secrets |
| **AWS Systems Manager Parameter Store** | Hierarchical storage for application configuration data and secrets |
| **AWS Key Management Service (KMS)** | Creates and manages cryptographic keys used to encrypt secrets and data at rest |
| **AWS IAM** | Provides fine-grained access control over who and what can read or manage secrets and encryption keys |

---

## 1. AWS Secrets Manager

**AWS Secrets Manager** is a fully managed service designed specifically for managing application secrets throughout their lifecycle.

- **Secure Storage**: Encrypts secrets at rest with **AWS KMS** and serves them programmatically over TLS via API.
- **Automatic Rotation**: Automatically rotates credentials (such as Amazon RDS, DocumentDB, or Redshift passwords) on a schedule using **AWS Lambda**.
- **Access Control & Auditing**: Integrates with **IAM** for fine-grained permissions and **AWS CloudTrail** for access logging.
- **Cross-Region Replication**: Replicates secrets across AWS Regions for multi-Region applications and disaster recovery.

---

## 2. AWS Systems Manager Parameter Store

**Parameter Store** provides centralized, hierarchical storage for configuration data and secrets (e.g., `/app/prod/db-url`).

- **Encrypted Secrets (`SecureString`)**: Stores sensitive parameters encrypted at rest with **AWS KMS**.
- **Versioning & Policies**: Tracks parameter history and supports expiration or notification policies (on the Advanced tier).
- **IAM Integration**: Enforces fine-grained access control per parameter path.

### Standard vs. Advanced Tier

| Feature | Standard Tier | Advanced Tier |
| --- | --- | --- |
| **Pricing** | **Free** (including `SecureString`) | Paid per parameter + higher API throughput charges |
| **Max Parameter Size** | **4 KB** | **8 KB** |
| **Parameter Limit** | Up to **10,000** parameters | Higher limits |
| **Parameter Policies** (expiration / notification) | Not supported | Supported |

---

## 3. Secrets Manager vs. Parameter Store

| Feature | **AWS Secrets Manager** | **SSM Parameter Store** |
| --- | --- | --- |
| **Primary Use Case** | Secret storage and lifecycle management (DB credentials, API keys) | Application configuration data and secrets |
| **Automatic Rotation** | **Built-in** (via AWS Lambda) | Not built-in (requires custom automation, e.g., EventBridge + Lambda) |
| **Pricing** | Per-secret monthly fee + API call charges | Free for Standard tier (including `SecureString`); paid for Advanced tier and high throughput |
| **Encryption** | Always encrypted with AWS KMS | Optional AWS KMS encryption (`SecureString`) |
| **Max Size** | Up to **64 KB** | **4 KB** (Standard) / **8 KB** (Advanced) |
| **Versioning** | Built-in staging labels (`AWSCURRENT`, `AWSPREVIOUS`) | Built-in version numbers |
| **Cross-Region Replication** | **Built-in** | Not built-in |

---

## 4. AWS Key Management Service (KMS)

**AWS KMS** manages the cryptographic keys that protect secrets in Secrets Manager, Parameter Store, and encrypted AWS storage/databases.

### KMS Key Types

| Key Type | Ownership & Visibility | Cost | Rotation | Policy Control |
| --- | --- | --- | --- | --- |
| **AWS Owned Keys** | Managed by AWS across accounts (cannot be viewed or audited by you) | Free | Managed by AWS | None |
| **AWS Managed Keys** (`aws/<service>`) | Automatically created for your account | Free to create | Automatic every year | Read-only (cannot be modified) |
| **Customer Managed Keys (CMK)** | Owned and managed by you | **\$1/month** per key | Automatic (default **365 days**; customizable **90–2,560 days**) | Full control over key policies, IAM access, rotation, and multi-Region keys |

### Envelope Encryption

KMS encrypts payloads directly up to **4 KB**. For larger data (e.g., files, EBS volumes, RDS databases), KMS uses **envelope encryption**:

```text
1. App calls kms:GenerateDataKey ──► Returns: [Plaintext DEK] + [Encrypted DEK]
2. App encrypts data locally using [Plaintext DEK] ──► [Ciphertext Data]
3. App stores [Ciphertext Data] alongside [Encrypted DEK]
4. App immediately discards [Plaintext DEK] from memory
```

### Access Control & Auditing

- **Key Policies**: Required resource-based policy attached to every KMS key.
- **IAM Policies**: Used alongside key policies to control access within an account.
- **KMS Grants**: Programmatic, temporary delegation of key permissions used by AWS services (such as EBS and RDS).
- **Auditing**: All key usage is logged in **AWS CloudTrail**.

### Multi-Region Keys & Key Deletion

- **Multi-Region Keys**: Replicated KMS keys with the same key ID and key material across Regions so data encrypted in one Region can be decrypted in another without cross-Region KMS API calls (useful for **DynamoDB Global Tables** and **Aurora Global Databases**).
- **Scheduled Key Deletion**: Customer managed keys **cannot be deleted immediately**—you must schedule deletion with a mandatory **7 to 30-day** waiting period (default **30 days**) to prevent accidental, irreversible loss of encrypted data.
