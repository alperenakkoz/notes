# Database Types

## 1. Relational Databases (RDBMS)

Store structured data in tables with rows and columns, using SQL for querying and transactions. Ideal for applications requiring complex joins, ACID transactions, and strict schema integrity.

* **Amazon RDS**: Fully managed relational database service supporting MySQL, PostgreSQL, MariaDB, Oracle, Microsoft SQL Server, and IBM Db2.
* **Amazon Aurora**: Cloud-native, MySQL- and PostgreSQL-compatible relational database offering high performance, automatic storage scaling, and multi-AZ fault tolerance.

---

## 2. Key-Value Databases

Schema-less NoSQL databases that store data as key-value pairs for fast, single-digit millisecond lookups at massive scale.

* **Amazon DynamoDB**: Fully managed, serverless key-value and document database with automatic scaling and global replication.

---

## 3. In-Memory Databases

Store data primarily in RAM for microsecond-to-millisecond latency. Ideal for caching, session management, leaderboards, and real-time analytics.

* **Amazon ElastiCache (Valkey, Redis OSS, Memcached)**: Managed in-memory caching service. Valkey and Redis OSS support rich data structures and replication; Memcached offers simple, multithreaded key-value caching.
* **[Amazon MemoryDB](https://docs.aws.amazon.com/memorydb/latest/devguide/what-is-memorydb.html)**: Durable, Redis- and Valkey-compatible in-memory database with a Multi-AZ transactional log for microservices needing both durability and microsecond reads.

---

## 4. Document Databases

Store semi-structured data in flexible JSON/BSON-like documents. Well suited for content management, catalogs, and user profiles.

* **Amazon DocumentDB**: Fully managed, MongoDB-compatible document database service.

---

## 5. Wide-Column Stores

Store data in tables where rows can have varying numbers of columns. Designed for massive write throughput and sparse datasets such as IoT telemetry and time-ordered events.

* **Amazon Keyspaces**: Fully managed, serverless Apache Cassandra-compatible wide-column database.

---

## 6. Graph Databases

Represent data as nodes (entities) and edges (relationships) to efficiently traverse complex connections—ideal for social networks, recommendation engines, and fraud detection.

* **Amazon Neptune**: Fully managed graph database supporting property graphs (Gremlin, openCypher) and RDF (SPARQL).

---

## 7. Time-Series Databases

Optimized for ingesting, storing, and querying timestamped data over time, such as IoT sensor readings, DevOps metrics, and application telemetry.

* **Amazon Timestream**: Managed time-series database service for IoT and operational analytics (InfluxDB and LiveAnalytics engines).

---

## 8. Ledger Databases

Maintain an immutable, cryptographically verifiable history of all data changes for audit trails, financial records, and supply chains.

* **Amazon QLDB (Quantum Ledger Database)**: Managed ledger database service (*note: reached end of support in July 2025; AWS recommends Amazon Aurora PostgreSQL with audit extensions for new workloads*).
