# Analytics & Data Processing Services

Overview of AWS analytics, streaming, ETL, and data warehousing services in scope for the AWS Solutions Architect – Associate (SAA-C03) exam.

---

## Real-Time Streaming

### Amazon Kinesis Data Streams

Real-time, durable ingestion and processing of streaming data (IoT telemetry, clickstreams, logs) at scale.

* **Shards & Capacity**: Provisioned mode scales by **shards** (each shard supports **1 MB/s** or **1,000 records/s** write, and **2 MB/s** shared read); **On-Demand** mode scales capacity automatically.
* **Enhanced Fan-Out**: Gives each registered consumer a dedicated **2 MB/s per shard** read throughput pushed over **HTTP/2** (~70 ms latency) instead of sharing the standard 2 MB/s pull quota across all consumers.
* **Retention**: Default **24 hours** (configurable up to **365 days**) enabling multiple consumers to replay data.
* **Consumers**: AWS Lambda, Kinesis Data Analytics / Managed Service for Apache Flink, EC2/ECS applications (KCL), or Amazon Data Firehose.

### Amazon Data Firehose *(formerly Kinesis Data Firehose)*

Fully managed, serverless **ETL/delivery** service that loads streaming data in **near real time** (minimum 60s or 1 MB buffer) directly to destinations—with **no shards or storage to manage**.

* **Destinations**: **Amazon S3**, **Amazon Redshift**, **Amazon OpenSearch Service**, **Snowflake**, **Splunk**, Datadog, and custom HTTP endpoints.
* Supports inline **AWS Lambda** data transformation and automatic format conversion (JSON -> Parquet/ORC) before writing to S3.

### Amazon Kinesis Video Streams

Fully managed service to securely stream live **video and audio** from connected cameras and devices to AWS for storage, playback, real-time analytics, and ML processing (e.g., **Amazon Rekognition Video** and **Amazon SageMaker AI**). *(In-scope Media Service on SAA-C03.)*

### Amazon MSK (Managed Streaming for Apache Kafka)

Fully managed **Apache Kafka** clusters (Provisioned and MSK Serverless) for workloads already built on Kafka APIs and connectors.

---

## Querying, ETL & Data Warehousing

| Service | Category | Key Exam Characteristics |
| --- | --- | --- |
| **Amazon Athena** | Serverless Interactive SQL | Queries data **directly in Amazon S3** using SQL (Trino/Presto); pay **per TB of data scanned**. Optimize cost and speed by storing data in **Apache Parquet / ORC**, compressing files, and **partitioning** prefixes. |
| **AWS Glue** | Serverless ETL & Data Catalog | Discovers schemas via **Glue Crawlers**, maintains a central **Glue Data Catalog** (shared by Athena, EMR, Redshift Spectrum), and runs Spark/Python **ETL jobs**. *(Replaces legacy **AWS Data Pipeline**, which is in maintenance mode.)* |
| **Amazon Redshift** | Cloud Data Warehouse (OLAP) | Petabyte-scale **columnar** SQL warehouse for complex analytics/BI. Supports **Redshift Serverless**, **RA3** nodes (separate compute from managed S3 storage), **Concurrency Scaling**, **Redshift Spectrum** (queries S3 directly without loading), and **Enhanced VPC Routing** (forces `COPY`/`UNLOAD` traffic to S3 through your VPC instead of the public internet). |
| **Amazon EMR** | Managed Big Data Clusters | Runs **Apache Spark**, **Hadoop**, **Hive**, **Presto**, and **Hudi** on EC2 (On-Demand/Spot) or EKS/Serverless for large-scale distributed processing. |
| **Amazon OpenSearch Service** | Search & Log Analytics | Managed OpenSearch/Elasticsearch for full-text search, application monitoring, and real-time log analytics dashboards (OpenSearch Dashboards). |
| **Amazon Quick** *(formerly Amazon QuickSight)* | Serverless BI & Visualization | Fast, cloud-native business intelligence dashboards with **SPICE** in-memory engine and per-session pricing for embedding analytics. |
| **AWS Lake Formation** | Data Lake Governance | Builds, secures, and governs centralized S3 data lakes with fine-grained (table/column/row-level) permissions across Athena, Glue, and Redshift. |
| **AWS Data Exchange** | Third-Party Data Marketplace | Find, subscribe to, and ingest third-party datasets directly into S3, Redshift, or Lake Formation. |
