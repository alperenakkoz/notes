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

---

## Caching Strategies & Cluster Modes (SAA-C03)

* **Lazy Loading (Cache-Aside)**: App checks cache first; on a *cache miss*, reads from DB, returns data, and writes to cache. Only requested data is cached, but data can become stale until TTL expires (and hot-key expiration can trigger a **Cache Stampede / Thundering Herd**).
* **Write-Through**: App updates the cache every time it writes to the DB. Data is never stale, but adds write latency and caches data that may never be read (mitigate with **TTLs**).
* **Valkey / Redis OSS Cluster Modes**:
  * **Cluster Mode Disabled**: Single shard (1 primary + up to 5 read replicas); scales vertically or for read-heavy workloads.
  * **Cluster Mode Enabled**: Partitions data horizontally across **up to 500 shards** (each with 1 primary + up to 5 replicas) for high write throughput and massive memory capacity.
