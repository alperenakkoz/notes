# s3 simple storage service

Manages data as objects as opposed to other storage architectures.&#x20;

**Objects**:&#x20;

* Objects consist of:
  * **Data**: The content you’re storing in S3. 0 byte to 5 TB
  * **Metadata**: Information associated with the object, such as content type, size, and custom user-defined metadata.
  * **Key**: The unique identifier for an object within a bucket. The key is the **full path** (including any directories).
  * **Version Id** when versioning is enabled.
* **Object Lifecycle**: You can define lifecycle policies to automatically transition objects between storage classes (like from **S3 Standard** to **Glacier**) or delete objects after a specified period.
* **Versioning**: You can enable versioning in a bucket, which allows multiple versions of the same object to be stored. This is useful for recovering from accidental deletions or overwrites.

**Buckets**: Containers for storing objects in S3. Buckets are created in a specific AWS region and provide a namespace for object storage.

* A **bucket** is a logical container for storing data in Amazon S3. Each bucket can store an unlimited number of objects.
* Buckets are **region-specific** and must be created within a particular AWS region. Once a bucket is created, it is global in scope, meaning it can be accessed from anywhere.
* Buckets are given unique names across all AWS accounts. The name must adhere to a global DNS naming convention and must be globally unique across all AWS accounts.
* Each **object** stored in S3 is identified by a **unique key** (essentially the file name) within a bucket. The key can be structured hierarchically using slashes (`/`) to mimic folder structures, but it’s still stored as a flat object.

***

#### **S3 Bucket Details**

* **Global Namespace**: Buckets in S3 are globally unique. The name of a bucket must be unique across all AWS accounts.
* **Region-Specific**: Buckets are created within a specific AWS region, but objects stored in them can be accessed globally.
* **Bucket Policies**: You can define policies on buckets to control access, including specifying who can access the objects and under what conditions.
* **Versioning**: You can enable versioning on a bucket to keep multiple versions of the same object, allowing you to recover from accidental deletions or overwrites.
* **Lifecycle Policies**: Buckets can be configured with lifecycle policies to automate the transition of objects between storage classes (e.g., from **Standard** to **Glacier**) or delete them after a specified time.
* **Logging and Monitoring**: S3 supports logging and monitoring using **AWS CloudTrail** and **AWS CloudWatch** for tracking access requests and usage patterns.

***

#### **Amazon S3 Objects**

* **Size Limit**:
  * **Maximum size per object**: **5 TB**.
  * For objects greater than **5 GB**, you must use the **multipart upload** feature, which allows you to upload large objects in smaller parts.
* **Metadata**:
  * Each object in S3 can have two types of metadata:
    * **System-defined Metadata**: These are automatically set by the S3 system. Some examples:
      * `x-amz-meta-*`: Custom metadata set by the user.
      * `Content-Type`: Specifies the type of content (e.g., `text/plain`, `image/jpeg`).
      * `Content-Length`: Specifies the size of the object.
      * `Last-Modified`: The date and time the object was last modified.
    * **User-defined Metadata**: These are custom key-value pairs that you can assign to objects. They can be used to store additional information about the object, such as tags or custom identifiers.
      * User-defined metadata is stored as key-value pairs and can be retrieved when the object is fetched.
      * User metadata is stored in the HTTP headers prefixed with `x-amz-meta-`.

***

#### **Key Characteristics of Amazon S3**

1. **Availability**:
   * S3 is designed for **99.99% availability** over a given year. This high availability is achieved by storing data redundantly across at least **3 Availability Zones** within a region.
2. **Scalability**:
   * S3 is **virtually unlimited** in terms of storage. You can store any amount of data, and S3 will automatically scale to meet your needs without requiring manual intervention.
3. **Security**:
   * **Encryption**: Data can be encrypted **at rest** and **in transit**.
     * You can use **Server-Side Encryption (SSE)** with options like **SSE-S3**, **SSE-KMS**, and **SSE-C**.
     * **SSL/TLS** is used for data in transit.
   * **Access Control**: S3 provides several ways to manage access to your buckets and objects:
     * **Bucket Policies**: Fine-grained access control using **IAM policies**.
     * **ACLs (Access Control Lists)**: Access control lists can be applied to grant specific permissions to individual objects or buckets.
     * **AWS Identity and Access Management (IAM)**: Control user access via IAM roles and policies.

***

#### **General Purpose Buckets vs. Directory Buckets in Amazon S3**

**1. General Purpose Buckets:**

* **Definition**: A **general-purpose bucket** in Amazon S3 is a typical bucket where objects are stored without any specialized configuration or use case-specific settings. It's the default type of bucket that most AWS customers use to store objects.

**2. Directory Buckets (Using “/” in Bucket Keys):**

* **Definition**: While Amazon S3 buckets are flat storage systems (i.e., they don't have actual directories or folders), the use of **“/” (slashes)** in the object keys creates a **pseudo-directory structure**. This structure makes it easier to organize and manage objects, even though S3 does not natively support directories.

***

#### **S3 Object Lock (S3 Object Locking)**

**S3 Object Lock** is a feature that helps prevent **object version deletion or modification** for a specified retention period. This can be used for regulatory compliance, backup protection, and data immutability needs.

**Key Features of S3 Object Locking:**

1. **Retention Modes**:
   * **Governance Mode**: Allows users with special permissions (e.g., **bucket owner** or users with specific IAM permissions) to overwrite or delete the object versions before the retention period ends. This is useful for compliance but allows flexibility for administrative actions.
   * **Compliance Mode**: Prevents anyone (including the bucket owner) from deleting or overwriting an object version until the retention period has expired. This mode is **immutable** and ensures that the object cannot be tampered with for the duration of the retention period.
2. **Retention Period**:
   * You can specify a **retention period** during which the object cannot be deleted or modified.
   * Retention periods can range from a **minimum of 1 day** to several years, depending on your use case.
   * The retention period applies to individual object versions in the bucket.
3. **Legal Hold**:
   * **Legal Hold** is another mechanism that prevents an object from being overwritten or deleted, regardless of the retention period. It can be applied in addition to or instead of a retention period.
   * A **Legal Hold** can be applied to an object at any time, and it can only be removed by the user who set it or an authorized user with the right permissions.

***

#### **S3 Glacier Vault Lock**

**S3 Glacier Vault Lock** is a feature of Amazon S3 Glacier that helps to enforce **compliance controls** by enabling **immutable data storage** for **archival data**.

**Key Features of Glacier Vault Lock:**

1. **Immutability**:
   * Vault Lock provides an **immutable** storage solution for archived data, ensuring that no one (not even the bucket owner) can modify, delete, or overwrite the data in the vault for the duration of the retention period.
   * Once the Vault Lock policy is **locked**, it cannot be modified, ensuring that archived data is **tamper-proof**.
2. **Policy Enforcement**:
   * A **Vault Lock policy** defines rules for data retention and access control. Once the policy is set and the Vault Lock is activated, the settings cannot be changed, and the data within the vault is protected.
   * Policies are set using a **JSON-based policy**. You can specify retention periods, which can range from **1 day to several years**.
3. **Retention Period**:
   * Similar to **S3 Object Lock**, the retention period in **Glacier Vault Lock** ensures that data cannot be deleted or modified until the specified time has passed.
   * Vault Lock retention periods can be configured on a **per-vault** basis and are often used for long-term data retention.
4. **Locking the Policy**:
   * You can test the **Vault Lock policy** by applying it in **testing mode** before locking it permanently.
   * Once a policy is locked, it cannot be altered or deleted, making it ideal for **compliance** and **regulatory** requirements.
5. **Compliance Use Cases**:
   * **Regulatory Data Retention**: For financial, legal, or healthcare industries that need to retain data for long periods to comply with government or industry regulations.
   * **Archiving Critical Data**: Use Glacier Vault Lock to securely archive critical data, ensuring that it cannot be tampered with or deleted by unauthorized users.
