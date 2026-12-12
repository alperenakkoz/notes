# Database Types

#### 1. **Relational Databases (RDBMS)**

**Relational databases** store data in structured tables with rows and columns. These databases use SQL (Structured Query Language) for querying and maintaining data. They are ideal for applications that require complex queries, transactions, and data integrity.

**AWS Examples:**

* **Amazon RDS (Relational Database Service)**: A fully managed relational database service that supports several popular RDBMS engines like MySQL, PostgreSQL, MariaDB, Oracle, and SQL Server.
* **Amazon Aurora**: A high-performance, MySQL- and PostgreSQL-compatible relational database engine. It offers superior performance and availability compared to standard RDS databases.

***

#### 2. **Key-Value Stores**

A **Key-Value database** is a simple, schema-less, and fast NoSQL database that stores data as key-value pairs. This is ideal for applications where data is accessed via a unique key and doesn't require complex relationships or querying.

**AWS Examples:**

* **Amazon DynamoDB**: A fully managed, serverless key-value and document database designed for high performance at any scale. It supports automatic scaling and is ideal for real-time applications.

***

#### 3. **In-Memory Databases**

**In-memory databases** store data in RAM instead of disk storage, allowing for extremely fast read and write operations. These are typically used for caching, session management, and high-performance real-time applications.

**AWS Examples:**

* **Amazon ElastiCache for Redis**: A managed service for Redis, which is an in-memory data store and cache. Redis is known for supporting more complex data structures like lists, sets, and hashes, in addition to simple key-value pairs.
* **Amazon ElastiCache for Memcached**: A simpler in-memory caching solution. Memcached is useful for applications requiring fast and lightweight caching, such as storing temporary session data.
* [MemoryDB](https://docs.aws.amazon.com/memorydb/latest/devguide/what-is-memorydb.html): Amazon MemoryDB is a durable, in-memory database service that delivers ultra-fast performance. It is purpose-built for modern applications with microservices architectures.

***

#### 4. **Document Databases**

A **Document database** is a type of NoSQL database that stores data in flexible, semi-structured formats like JSON or BSON. It is designed to store and retrieve complex data structures, making it ideal for content management systems, user profiles, and catalogs.

**AWS Examples:**

* **Amazon DocumentDB**: A fully managed, MongoDB-compatible document database service that stores data in JSON-like documents. It is ideal for use cases requiring flexible, semi-structured data.

***

#### 5. **Wide-Column Stores**

**Wide-column databases** store data in tables, but unlike relational databases, columns are not fixed, and each row can have a different number of columns. This flexibility makes them ideal for applications with massive amounts of sparse data or that need to handle large-scale writes efficiently.

**AWS Examples:**

* **Amazon Keyspaces**: A fully managed Apache Cassandra-compatible wide-column database service. It is ideal for use cases like time-series data, IoT data, and real-time analytics.

***

#### 6. **Graph Databases**

A **Graph database** is designed to store and query data about relationships. In graph databases, data is represented as nodes (entities) and edges (relationships), making them ideal for use cases like social networks, recommendation engines, fraud detection, and network analysis.

**AWS Examples:**

* **Amazon Neptune**

***

#### 7. **Time-Series Databases**

A **Time-Series Database** (TSDB) is optimized for storing, querying, and analyzing data that is collected over time. It stores data with a timestamp and is used to track changes in systems or metrics over time. Time-series databases are commonly used in applications like IoT data, monitoring, logging, and metrics collection.

**AWS Examples:**

* **Amazon Timestream**

***

#### 8. **Ledger Databases**

A **Ledger Database** is designed to store a complete, immutable history of all transactions. It ensures that the data cannot be changed after being written, which is useful for applications that require an audit trail, such as financial transactions or supply chain management.

**AWS Examples:**

* **Amazon QLDB (Quantum Ledger Database)**
