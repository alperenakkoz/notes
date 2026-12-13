# Amazon DynamoDB

**Amazon DynamoDB** is a fully managed, serverless NoSQL database service built for high-performance applications at any scale. It uses a **key-value and document** data model organized into **tables**, **items**, and **attributes**.

* **Table**: Top-level container that holds a collection of items.
* **Item**: A group of attributes uniquely identified by a primary key (similar to a row). **Maximum item size is `400 KB`**—for larger payloads (images, PDFs, videos), store the object in **Amazon S3** and save its S3 URL/metadata in DynamoDB.
* **Attribute**: A fundamental data element within an item (similar to a column).

---

## Read Consistency Models

### 1. Eventually Consistent Reads (Default)

* Returns data that might not reflect the results of a recently completed write (typically consistent within a second).
* Consumes half the Read Capacity Units (RCUs) of a strongly consistent read and offers lower latency and higher availability.

### 2. Strongly Consistent Reads

* Returns a result that reflects all writes that received a successful response prior to the read.
* Consumes twice as many RCUs as eventually consistent reads and may have slightly higher latency.

### 3. Global Tables Read Consistency

* **Global Tables** provide multi-Region, active-active replication of DynamoDB tables.
* By default, cross-Region replication is asynchronous, so reads in another Region are **eventually consistent** (strongly consistent reads apply within the same Region, or across Regions only when optional multi-Region strong consistency is enabled).

---

## Throughput Capacity Modes

### 1. On-Demand Mode

* Automatically scales read and write throughput to handle unpredictable or spiky workloads without capacity planning.
* Pay per read and write request.

### 2. Provisioned Mode

* You specify the required Read Capacity Units (RCUs) and Write Capacity Units (WCUs) upfront (optionally paired with **DynamoDB Auto Scaling**).
* More cost-effective for steady, predictable traffic patterns.

---

## DynamoDB Accelerator (DAX)

**DAX** is a fully managed, highly available, in-memory cache for DynamoDB that delivers **microsecond** read latency for read-heavy workloads.

* **Performance**: Up to **10x** faster reads compared to direct DynamoDB queries.
* **API Compatibility**: Uses the DynamoDB API through the **DAX client SDK**, requiring minimal application changes.
* **Note**: DAX serves eventually consistent reads; strongly consistent reads are passed directly through to DynamoDB.
* **Use Cases**: Real-time analytics, session stores, and high-traffic read workloads.

---

## Backup and Recovery

### 1. On-Demand Backup

* Creates full manual snapshots of a table (items, attributes, and settings) with zero impact on table performance or availability.
* Useful before major deployments, migrations, or compliance checkpoints.

### 2. Point-in-Time Recovery (PITR)

* Provides continuous backups of your table data, allowing you to restore to any **second** within the preceding **35 days**.
* Protects against accidental writes, deletions, or application bugs.

---

## Keys, Indexes & Event Features (SAA-C03)

* **Primary Keys**:
  * **Simple Primary Key**: Partition Key (Hash Key) only—must be unique per item.
  * **Composite Primary Key**: Partition Key + Sort Key (Range Key)—items with the same Partition Key are stored together, sorted by Sort Key.
* **Secondary Indexes**:
  * **Local Secondary Index (LSI)**: Same Partition Key as base table, different Sort Key. **Must be created at table creation** (up to 5 per table); shares table RCU/WCU; supports strongly consistent reads.
  * **Global Secondary Index (GSI)**: Different Partition Key (and optional Sort Key). Can be **added or modified anytime**; has its own RCU/WCU; **eventually consistent reads only**.
* **DynamoDB Streams**: Time-ordered, 24-hour log of item-level modifications (insert, update, delete) that triggers **AWS Lambda** or **Kinesis Data Streams** for event-driven workflows and cross-Region replication.
* **Time to Live (TTL)**: Automatically deletes expired items based on a Unix epoch timestamp attribute—consumes **zero WCUs** (free).
* **DynamoDB Transactions**: Supports all-or-nothing **ACID** operations (`TransactWriteItems`, `TransactGetItems`) across multiple items/tables (consumes 2x RCUs/WCUs).
* **Export to S3**: Exports table data to Amazon S3 (JSON or Ion) without consuming table read capacity (requires PITR enabled).
