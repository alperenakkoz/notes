# DynamoDb

Amazon DynamoDB is a fully managed NoSQL database service designed to handle large-scale, high-performance applications. It's based on a **key-value store** model and stores data in **tables**, where each table consists of **items** and each item is a collection of **attributes**.

* **Table**: The highest level of organization in DynamoDB. A table can store multiple items.
* **Item**: Each item is a collection of attributes. Kinda like row
* **Attribute**: A single data element within an item. Kinda like column

***

#### **Read Consistency Models in DynamoDB:**

When reading data from DynamoDB, there are two consistency models available: **Eventually Consistent Reads** and **Strongly Consistent Reads**. Additionally, there’s a special case for **Global Tables**.

**1. Eventually Consistent Read:**

* **Definition**: When you perform an eventually consistent read, DynamoDB returns the most recent copy of an item, but it may not reflect the latest changes immediately.
* **Performance**: Faster and more available than strongly consistent reads, but can return slightly stale data.

**2. Strongly Consistent Read:**

* **Definition**: A strongly consistent read returns the most recent data, ensuring that the read is guaranteed to reflect all writes that occurred prior to the read.
* **Performance**: Strongly consistent reads can be slower than eventually consistent reads because they require coordination across multiple DynamoDB replicas.

**3. Global Tables Read Consistency:**

* **Definition**: **Global Tables** are a multi-region, fully replicated version of your DynamoDB table. When reading from a global table, you can choose between **eventually consistent reads** and **strongly consistent reads** depending on the region from which you're querying.

***

#### **Throughput Capacity in DynamoDB:**

DynamoDB supports two modes for managing read and write throughput: **On-Demand Mode** and **Provisioned Mode**.

**1. On-Demand Mode:**

* **Definition**: In **On-Demand Mode**, DynamoDB automatically adjusts the throughput capacity based on the application’s traffic. You don’t need to specify how much read or write capacity to provision upfront.
* **Behavior**: This mode is ideal for applications with unpredictable or variable traffic patterns.
* **Use Case**: Great for unpredictable workloads or when you don't want to manage throughput scaling manually (e.g., startup apps, spikes in traffic).
* **Key Benefit**: No capacity planning required; DynamoDB adjusts as needed.

**2. Provisioned Mode:**

* **Definition**: In **Provisioned Mode**, you specify the amount of read and write capacity units you need for your table upfront. Each read and write request consumes one or more capacity units, depending on the operation's size.
* **Behavior**: You must monitor and adjust the provisioned capacity if the application’s throughput requirements change.
* **Use Case**: Suitable for applications with consistent, predictable traffic patterns.
* **Key Benefit**: More cost-efficient when your throughput is steady and predictable, but requires active management.

***

#### **DynamoDB Accelerator (DAX)**

**DynamoDB Accelerator (DAX)** is a fully managed, in-memory caching service for DynamoDB. It provides **microsecond** read performance and is designed to accelerate the performance of read-heavy applications by caching frequently accessed items.

**Key Features:**

* **In-memory Caching**: Caches the results of read requests to reduce the number of reads made to the DynamoDB database.
* **Performance**: DAX can provide up to a **10x** read performance improvement compared to standard DynamoDB.
* **Compatibility**: It’s fully compatible with DynamoDB’s API, meaning you don’t need to modify your application code to use it.
* **Use Case**: Ideal for read-heavy workloads, such as real-time analytics, session management, and personalized recommendations.

***

#### **Backup and Recovery in DynamoDB:**

**1. On-Demand Backup:**

* **Definition**: **On-Demand Backup** allows you to create manual backups of your DynamoDB tables at any time.
* **Features**:
  * Create a snapshot of the entire table (including all items and attributes).
  * Backups are stored in **Amazon S3** and can be restored at any time.
  * Manual backups don’t impact table performance.
* **Use Case**: Useful for creating backups before making major changes, performing migrations, or at critical milestones.

**2. Point-in-Time Recovery (PITR):**

* **Definition**: **Point-in-Time Recovery (PITR)** allows you to restore your DynamoDB table to any point in time within the last **35 days**.
* **Features**:
  * Provides continuous backup of your table and allows you to restore to a specific point in time within the last 35 days.
  * Ensures that data is recoverable to a precise moment, which is particularly useful in case of accidental writes or deletions.
  * After 35 days, the ability to restore to a specific time expires.
* **Use Case**: Ideal for protection against accidental data loss or corruption (e.g., unintentional deletions, incorrect writes).

