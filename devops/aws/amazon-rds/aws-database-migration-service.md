# AWS Database Migration Service (DMS)

**AWS Database Migration Service (DMS)** is a managed service for migrating relational databases, data warehouses, NoSQL databases, and other data stores to AWS quickly, securely, and with minimal downtime.

## Key Capabilities

* **Homogeneous Migrations**: Migrates between the same database engines (e.g., Oracle to Oracle, MySQL to Amazon RDS for MySQL).
* **Heterogeneous Migrations**: Migrates between different database engines (e.g., Oracle to Amazon Aurora PostgreSQL, SQL Server to MySQL). Requires **AWS Schema Conversion Tool (SCT)** or DMS Schema Conversion to convert database schemas and code first.
* **Minimal Downtime (CDC)**: Supports continuous data replication (*Change Data Capture*) so the source database remains operational during migration until cutover.

## Core Components

* **Replication Instance (or DMS Serverless)**: Compute resource that runs the migration task and moves data between endpoints.
* **Source & Target Endpoints**: Connection configurations for the source and destination databases.
* **Replication Tasks**: Define what data to migrate and the migration type:
  * **Full Load**: Migrates existing data once.
  * **Full Load + CDC**: Migrates existing data and continuously replicates ongoing changes.
  * **CDC Only**: Replicates only ongoing changes from a specified point in time.

Source: [AWS Database Migration Service Documentation](https://docs.aws.amazon.com/dms/latest/userguide/Welcome.html)
