# Amazon DynamoDB

**Amazon DynamoDB** is a fully managed, serverless NoSQL database service built for high-performance applications at any scale. It uses a **key-value and document** data model organized into **tables**, **items**, and **attributes**.

## Core Data Model

* **Table**: Top-level container that holds a collection of items.
* **Item**: A group of attributes uniquely identified by a primary key (similar to a row).
* **Attribute**: A fundamental data element within an item (similar to a column).

> **Warning:** **Maximum item size is `400 KB`**. For larger payloads (images, PDFs, videos), store the object in **Amazon S3** and save its S3 URL/metadata in DynamoDB.

---

## Primary Keys & Secondary Indexes

### Primary Keys

| Key Type | Structure | Uniqueness & Ordering |
| --- | --- | --- |
| **Simple Primary Key** | **Partition Key** (Hash Key) only | Must be unique per item across the table |
| **Composite Primary Key** | **Partition Key** + **Sort Key** (Range Key) | Combination must be unique; items with the same Partition Key are stored together, sorted by Sort Key |

### Secondary Indexes: LSI vs. GSI

| Feature | Local Secondary Index (LSI) | Global Secondary Index (GSI) |
| --- | --- | --- |
| **Partition Key** | Same as base table | Different from base table |
| **Sort Key** | Different from base table (required) | Optional |
| **When Created** | **Must be created at table creation** (cannot be added/deleted later) | Can be **added, modified, or deleted anytime** |
| **Limit per Table** | Up to **5** per table | Higher (separate quota) |
| **Capacity (RCU/WCU)** | Shares base table's RCU/WCU | Has its **own independent** RCU/WCU |
| **Read Consistency** | Supports **strongly consistent** and eventually consistent reads | **Eventually consistent reads only** |

---

## Read Consistency Models

| Model | Freshness | RCU Cost | Latency / Availability | Scope |
| --- | --- | --- | --- | --- |
| **Eventually Consistent** *(Default)* | May not reflect a just-completed write (typically consistent within 1 second) | **0.5x** (half of strongly consistent) | Lower latency, higher availability | Single Region & Global Tables |
| **Strongly Consistent** | Reflects all successful writes prior to the read | **2x** (twice eventually consistent) | Slightly higher latency | Within the same Region |
| **Global Tables** | Multi-Region, active-active replication; asynchronous across Regions by default (eventually consistent) | Standard per-Region RCUs | Low-latency local reads | Multi-Region (optional multi-Region strong consistency can be enabled) |

---

## Throughput Capacity Modes

| Feature | On-Demand Mode | Provisioned Mode |
| --- | --- | --- |
| **Capacity Planning** | None — automatically scales read/write throughput | Specify **RCUs** and **WCUs** upfront (optionally with **DynamoDB Auto Scaling**) |
| **Pricing Model** | Pay per read and write request | Pay for provisioned hourly capacity |
| **Best For** | Unpredictable, spiky, or unknown workloads | Steady, predictable traffic patterns (more cost-effective) |

---

## In-Memory Caching: DAX vs. ElastiCache

### DynamoDB Accelerator (DAX)

**DAX** is a fully managed, highly available, in-memory cache built specifically for DynamoDB that delivers **microsecond** read latency for read-heavy workloads.

* **Performance**: Up to **10x** faster reads compared to direct DynamoDB queries.
* **API Compatibility**: Uses the DynamoDB API through the **DAX client SDK**, requiring minimal application changes.
* **Use Cases**: Real-time analytics, session stores, and high-traffic read workloads.

> **Note:** DAX serves **eventually consistent reads**; strongly consistent reads are passed directly through to DynamoDB.

### DAX vs. Amazon ElastiCache

| Feature | DynamoDB Accelerator (DAX) | Amazon ElastiCache (Valkey / Redis OSS / Memcached) |
| --- | --- | --- |
| **Purpose** | Seamless read-through/write-through cache specifically for DynamoDB | General-purpose in-memory cache for any database or application |
| **What It Caches** | Individual DynamoDB items and query/scan results | Arbitrary key-value data, rich data structures, or pre-computed aggregations |
| **Application Changes** | Minimal (drop-in DAX client SDK) | Requires explicit caching logic (cache-aside / write-through) |
| **Best For** | Microsecond DynamoDB item lookups with minimal code change | Complex aggregations, leaderboards, pub/sub, or caching across multiple backends |

---

## Event-Driven & Advanced Features

### DynamoDB Streams

A time-ordered, **24-hour** log of item-level modifications (insert, update, delete) that triggers **AWS Lambda** or **Amazon Kinesis Data Streams** for event-driven workflows and cross-Region replication.

### Time to Live (TTL)

Automatically deletes expired items based on a **Unix epoch timestamp** attribute—consumes **zero WCUs** (free).

### DynamoDB Transactions

Supports all-or-nothing **ACID** operations (`TransactWriteItems`, `TransactGetItems`) across multiple items or tables. Consumes **2x RCUs/WCUs**.

### Export to S3

Exports table data to **Amazon S3** (JSON or Ion format) without consuming table read capacity. Requires **PITR** to be enabled.

---

## Backup & Recovery

| Feature | On-Demand Backup | Point-in-Time Recovery (PITR) |
| --- | --- | --- |
| **Backup Type** | Full manual snapshot (items, attributes, settings) | Continuous automatic backups |
| **Restore Granularity** | Exact snapshot timestamp | Any **second** within the preceding **35 days** |
| **Performance Impact** | Zero impact on table performance or availability | Zero impact on table performance or availability |
| **Best For** | Pre-deployment checkpoints, migrations, compliance archival | Protecting against accidental writes, deletions, or application bugs |
