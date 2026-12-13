# Amazon ElastiCache

**Amazon ElastiCache** is a fully managed, in-memory data store and caching service designed to offload read-heavy workloads, reduce latency, and increase throughput. ElastiCache supports **Valkey**, **Redis OSS**, and **Memcached**.

## Key Features

* **Fully Managed**: Automates hardware provisioning, patching, backups, and failure recovery.
* **Scalable**: Supports horizontal and vertical scaling, as well as ElastiCache Serverless.
* **High Availability**: Supports Multi-AZ deployments with automatic failover (Valkey/Redis OSS).
* **Security**: Supports VPC isolation, encryption at rest, encryption in transit (TLS), and IAM/RBAC authentication.
* **Monitoring**: Integrates with **Amazon CloudWatch** for metrics such as cache hit ratio, evictions, memory, and CPU utilization.

---

## Redis OSS vs. Memcached

| Feature | **Redis OSS** (and Valkey) | **Memcached** |
| --- | --- | --- |
| **Data Structures** | Rich types (strings, hashes, lists, sets, sorted sets, streams, geospatial) | Simple key-value pairs (strings) |
| **Persistence** | Yes (snapshots and append-only files) | No (data is lost on node restart) |
| **Replication & Failover** | Primary-replica replication with Multi-AZ automatic failover | No native replication or Multi-AZ failover |
| **Multithreading** | Single-threaded core (enhanced I/O threads in newer versions) | Multithreaded architecture |
| **Data Eviction** | Multiple policies including LRU and LFU | LRU (Least Recently Used) |
| **Consistency** | Strongly consistent on primary; eventually consistent on replicas | Eventually consistent |
| **Best Use Cases** | Complex data structures, session stores, leaderboards, pub/sub, real-time analytics | Simple, lightweight, high-throughput key-value caching |
