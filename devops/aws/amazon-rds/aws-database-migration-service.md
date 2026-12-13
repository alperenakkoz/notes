# AWS Database Migration Service (DMS)

**AWS Database Migration Service (DMS)** is a managed service for migrating relational databases, data warehouses, NoSQL databases, and other data stores to AWS quickly, securely, and with minimal downtime.

## Key Capabilities

* **Homogeneous Migrations**: Migrates between the same database engines (e.g., Oracle to Oracle, MySQL to Amazon RDS for MySQL).
* **Heterogeneous Migrations**: Migrates between different database engines (e.g., Oracle to Amazon Aurora PostgreSQL, SQL Server to MySQL). Requires **AWS Schema Conversion Tool (SCT)** or DMS Schema Conversion to convert database schemas and code first.
* **Minimal Downtime (CDC)**: Supports continuous data replication (*Change Data Capture*) so the source database remains operational during migration until cutover.

## Core Components

* **Replication Instance (or DMS Serverless)**: Managed EC2 instance (supports **Multi-AZ** for high availability during long migrations) or serverless compute that runs the migration task and moves data between endpoints.
* **Source & Target Endpoints**: Connection configurations for the source and destination databases (supports relational DBs plus targets like **Amazon S3**, **DynamoDB**, **Redshift**, **DocumentDB**, **Kinesis**, and **OpenSearch**; at least one endpoint must be on AWS).
* **Replication Tasks**: Define what data to migrate and the migration type:
  * **Full Load**: Migrates existing data once.
  * **Full Load + CDC**: Migrates existing data and continuously replicates ongoing changes (near-zero downtime cutover).
  * **CDC Only**: Replicates only ongoing changes from a specified point in time.

## Exam Rules: DMS vs. AWS SCT

* **Homogeneous migration** (e.g., MySQL → RDS MySQL, Oracle → RDS Oracle): **AWS SCT is NOT needed** (native engine tools or DMS alone suffice).
* **Heterogeneous migration** (e.g., Oracle → Aurora PostgreSQL, SQL Server → MySQL): Use **AWS Schema Conversion Tool (SCT)** (or DMS Schema Conversion) first to convert schemas, views, and stored procedures, then use **AWS DMS** to migrate and replicate the data.

Source: [AWS Database Migration Service Documentation](https://docs.aws.amazon.com/dms/latest/userguide/Welcome.html)
