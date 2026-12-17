# Amazon ElastiCache

**Amazon ElastiCache** is a fully managed, in-memory data store and caching service designed to offload read-heavy workloads, reduce latency, and increase throughput. ElastiCache supports **Valkey**, **Redis OSS**, and **Memcached**.

## Key Features

* **Fully Managed**: Automates hardware provisioning, patching, backups, and failure recovery.
* **Scalable**: Supports horizontal and vertical scaling, as well as **ElastiCache Serverless**.
* **High Availability**: Supports Multi-AZ deployments with automatic failover (Valkey / Redis OSS).
* **Security**: Supports VPC isolation, encryption at rest, encryption in transit (TLS), and IAM/RBAC authentication.
* **Monitoring**: Integrates with **Amazon CloudWatch** for metrics such as cache hit ratio, evictions, memory, and CPU utilization.

---

## Engine Comparison: Valkey / Redis OSS vs. Memcached

| Feature | **Valkey / Redis OSS** | **Memcached** |
| --- | --- | --- |
| **Data Structures** | Rich types (strings, hashes, lists, sets, sorted sets, streams, geospatial) | Simple key-value pairs (strings) |
| **Persistence** | Yes (snapshots and append-only files) | No (data is lost on node restart) |
| **Replication & Failover** | Primary-replica replication with Multi-AZ automatic failover | No native replication or Multi-AZ failover |
| **Multithreading** | Single-threaded core (enhanced I/O threads in newer versions) | Multithreaded architecture |
| **Data Eviction** | Multiple policies including LRU and LFU | LRU (Least Recently Used) |
| **Consistency** | Strongly consistent on primary; eventually consistent on replicas | Eventually consistent |
| **Best Use Cases** | Complex data structures, session stores, leaderboards, pub/sub, real-time analytics | Simple, lightweight, high-throughput key-value caching |

---

## Valkey / Redis OSS Cluster Modes

```text
Cluster Mode Disabled (1 Shard):
  [Primary] ──▶ [Read Replica 1..5]    (scales vertically / read-heavy)

Cluster Mode Enabled (Up to 500 Shards):
  Shard 1: [Primary] ──▶ [Replica 1..5]
  Shard 2: [Primary] ──▶ [Replica 1..5]
  ...      (horizontally partitioned for high write throughput & massive memory)
```

| Feature | Cluster Mode Disabled | Cluster Mode Enabled |
| --- | --- | --- |
| **Shards (Partitions)** | Single shard | Up to **500 shards** |
| **Nodes per Shard** | 1 primary + up to **5 read replicas** | 1 primary + up to **5 read replicas** per shard |
| **Scaling Pattern** | Vertical scaling (larger node type) + read replicas | Horizontal partitioning across shards |
| **Best For** | Read-heavy workloads that fit within a single node's memory/write limit | High write throughput and massive in-memory datasets |

---

## Caching Strategies

```text
Lazy Loading (Cache-Aside):
  1. App ──▶ Check Cache
  2. On Cache Miss: App ──▶ Read DB ──▶ Write to Cache ──▶ Return Data

Write-Through:
  App ──▶ Write to DB ──▶ Immediately Write to Cache
```

| Feature | Lazy Loading (Cache-Aside) | Write-Through |
| --- | --- | --- |
| **How It Works** | App checks cache first; on a *cache miss*, reads from DB, returns data, and populates cache | App updates the cache every time it writes to the DB |
| **Pros** | Only requested data is cached (no wasted memory) | Data in cache is never stale |
| **Cons / Risks** | Cache miss penalty; data can become stale until TTL expires; hot-key expiration can trigger a **Cache Stampede / Thundering Herd** | Adds write latency; caches data that may never be read |
| **Mitigation** | Set appropriate **TTLs** and consider jitter/refresh-ahead for hot keys | Combine with **TTLs** to evict unused data |
