# Analytics & Data Processing Services

Overview of AWS streaming, data lake, ETL, querying, data warehousing, search, and business intelligence services in scope for the AWS Solutions Architect – Associate (SAA-C03) exam.

---

## End-to-End Analytics Architecture Flow

```text
[Streaming Sources]   Kinesis Data Streams / Data Firehose / MSK / Kinesis Video Streams
         |
         v
[Data Lake & Gov.]    Amazon S3  <--  AWS Lake Formation  <--  AWS Data Exchange
         |
         v
[Catalog & ETL]       AWS Glue (Crawlers, Data Catalog, Spark/Python ETL)  |  Amazon EMR
         |
         v
[Query & Serving]     Amazon Athena (SQL on S3)  |  Amazon Redshift (OLAP)  |  Amazon OpenSearch
         |
         v
[BI & Visualization]  Amazon Quick (formerly Amazon QuickSight)
```

---

## 1. Real-Time Streaming Services

### Streaming Services Comparison

| Service | Delivery Latency | Scaling & Management | Storage / Replay | Primary Use Case |
| --- | --- | --- | --- | --- |
| **Amazon Kinesis Data Streams** | Real-time (~70 ms with Enhanced Fan-Out) | Provisioned shards or On-Demand | **24 hours** default (up to **365 days**) | Custom real-time stream processing, multiple consumers, replayable streams |
| **Amazon Data Firehose** *(formerly Kinesis Data Firehose)* | **Near real-time** (min 60s or 1 MB buffer) | Fully serverless (no shards to manage) | No storage / no replay | Direct delivery & inline ETL from streams to S3, Redshift, OpenSearch, etc. |
| **Amazon Kinesis Video Streams** | Real-time media | Fully managed | Durable media storage | Live **video & audio** ingestion for playback and ML (Rekognition Video, SageMaker AI) |
| **Amazon MSK** | Real-time | Provisioned clusters or MSK Serverless | Kafka topic retention | Workloads already built on **Apache Kafka** APIs and connectors |

### Amazon Kinesis Data Streams

Real-time, durable ingestion and processing of streaming data (IoT telemetry, clickstreams, logs) at scale.

* **Capacity Modes**:
  * **Provisioned Mode**: Scales manually by **shards** — each shard supports **1 MB/s** or **1,000 records/s** write, and **2 MB/s** shared read.
  * **On-Demand Mode**: Scales capacity automatically without managing shard counts.
* **Retention**: Default **24 hours**, configurable up to **365 days**, enabling multiple consumers to replay historical stream data.
* **Consumers**: AWS Lambda, Kinesis Data Analytics / Managed Service for Apache Flink, EC2/ECS applications (using KCL), or Amazon Data Firehose.

#### Standard Consumers vs. Enhanced Fan-Out

| Feature | Standard (Shared) Consumers | Enhanced Fan-Out |
| --- | --- | --- |
| **Read Throughput** | **2 MB/s per shard shared** across all consumers | Dedicated **2 MB/s per shard per consumer** |
| **Delivery Protocol** | Pull (HTTP polling) | Push over **HTTP/2** |
| **Latency** | Higher (~200 ms) | Low (**~70 ms**) |

### Amazon Data Firehose *(formerly Kinesis Data Firehose)*

Fully managed, serverless **ETL and delivery** service that loads streaming data in **near real time** (minimum **60 seconds** or **1 MB** buffer) directly into destinations—with **no shards or storage to manage**.

* **Destinations**: **Amazon S3**, **Amazon Redshift**, **Amazon OpenSearch Service**, **Snowflake**, **Splunk**, Datadog, and custom HTTP endpoints.
* **Transformations**: Supports inline **AWS Lambda** data transformation and automatic format conversion (**JSON -> Apache Parquet / ORC**) before writing to S3.

### Amazon Kinesis Video Streams

Fully managed service to securely stream live **video and audio** from connected cameras and devices to AWS for storage, playback, real-time analytics, and ML processing (e.g., **Amazon Rekognition Video** and **Amazon SageMaker AI**). *(In-scope Media Service on SAA-C03.)*

### Amazon MSK (Managed Streaming for Apache Kafka)

Fully managed **Apache Kafka** clusters (**Provisioned** and **MSK Serverless**) for streaming workloads already built on Kafka APIs and connectors.

---

## 2. Data Lake Governance & Third-Party Data

| Service | Category | Key Exam Characteristics |
| --- | --- | --- |
| **AWS Lake Formation** | Data Lake Governance | Builds, secures, and governs centralized S3 data lakes with **fine-grained (table, column, and row-level) permissions** across Athena, Glue, and Redshift. |
| **AWS Data Exchange** | Third-Party Data Marketplace | Find, subscribe to, and ingest third-party datasets directly into Amazon S3, Amazon Redshift, or AWS Lake Formation. |

---

## 3. ETL, Querying, Data Warehousing, Search & BI

### Service Comparison

| Service | Category | Infrastructure | Key Exam Characteristics |
| --- | --- | --- | --- |
| **AWS Glue** | ETL & Data Catalog | Serverless | Discovers schemas via **Glue Crawlers**, maintains a central **Glue Data Catalog** (shared by Athena, EMR, and Redshift Spectrum), and runs Spark/Python **ETL jobs**. *(Replaces legacy **AWS Data Pipeline**, which is in maintenance mode.)* |
| **Amazon Athena** | Interactive SQL | Serverless | Queries data **directly in Amazon S3** using SQL (Trino/Presto); pay **per TB of data scanned**. Optimize cost and speed by storing data in **Apache Parquet / ORC**, compressing files, and **partitioning** prefixes. |
| **Amazon EMR** | Big Data Clusters | Managed EC2 (On-Demand/Spot), EKS, or EMR Serverless | Runs **Apache Spark**, **Hadoop**, **Hive**, **Presto**, and **Hudi** for large-scale distributed big-data processing. |
| **Amazon Redshift** | Cloud Data Warehouse (OLAP) | Provisioned (RA3) or Redshift Serverless | Petabyte-scale **columnar** SQL warehouse for complex analytics/BI. Supports **RA3** nodes (separates compute from managed S3 storage), **Concurrency Scaling**, **Redshift Spectrum** (queries S3 directly without loading), and **Enhanced VPC Routing** (forces `COPY`/`UNLOAD` traffic to S3 through your VPC instead of the public internet). |
| **Amazon OpenSearch Service** | Search & Log Analytics | Managed clusters / Serverless | Managed OpenSearch/Elasticsearch for **full-text search**, application monitoring, and real-time log analytics dashboards (**OpenSearch Dashboards**). |
| **Amazon Quick** *(formerly Amazon QuickSight)* | BI & Visualization | Serverless | Cloud-native business intelligence dashboards powered by the **SPICE** in-memory engine with **per-session pricing** for embedded analytics. |

### Key Exam Distinctions

* **Athena vs. Redshift**: Choose **Athena** for serverless, ad-hoc SQL queries directly on S3 data without loading it. Choose **Redshift** for recurring, complex petabyte-scale OLAP/BI workloads requiring a dedicated columnar data warehouse (and use **Redshift Spectrum** to join warehouse tables with S3 data).
* **AWS Glue vs. Amazon EMR**: Choose **AWS Glue** for serverless ETL and schema discovery without managing clusters. Choose **Amazon EMR** when you need fine-grained control over Hadoop/Spark/Hive/Hudi clusters or want to lower costs with EC2 Spot Instances.
* **Kinesis Data Streams vs. Data Firehose**: Choose **Kinesis Data Streams** for true real-time processing, custom consumers, and replayable retention. Choose **Data Firehose** for zero-admin, near-real-time delivery straight into S3, Redshift, or OpenSearch.
