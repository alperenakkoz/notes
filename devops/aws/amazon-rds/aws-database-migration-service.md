# AWS Database Migration Service (DMS)

**AWS Database Migration Service (DMS)** is a managed service for migrating relational databases, data warehouses, NoSQL databases, and other data stores to AWS quickly, securely, and with minimal downtime.

## Architecture Flow

```text
Homogeneous (Same Engine):
  Source DB ──▶ [Source Endpoint] ──▶ DMS Replication Instance / Serverless ──▶ [Target Endpoint] ──▶ Target DB

Heterogeneous (Different Engines):
  Step 1: AWS SCT / DMS Schema Conversion ──▶ Converts schemas, views & stored procedures
  Step 2: Source DB ──▶ DMS Replication Instance / Serverless (Full Load + CDC) ──▶ Target DB
```

---

## Migration Types: Homogeneous vs. Heterogeneous

| Feature | Homogeneous Migration | Heterogeneous Migration |
| --- | --- | --- |
| **Source → Target** | Same database engine (e.g., Oracle → RDS Oracle, MySQL → RDS MySQL) | Different database engines (e.g., Oracle → Aurora PostgreSQL, SQL Server → MySQL) |
| **Schema Conversion Needed?** | **No** — AWS SCT is not needed (native engine tools or DMS alone suffice) | **Yes** — requires **AWS Schema Conversion Tool (SCT)** or **DMS Schema Conversion** first |
| **Data Movement** | AWS DMS (or native tools) | AWS DMS (after schema/views/stored procedures are converted) |

> **Tip:** On AWS exams, remember the two-step rule for heterogeneous migrations: **Step 1 = AWS SCT (or DMS Schema Conversion)** to convert schema/code, **Step 2 = AWS DMS** to migrate and replicate data.

---

## Core Components

### Replication Instance vs. DMS Serverless

* **Replication Instance**: Managed EC2 instance that runs the migration task and moves data between endpoints. Supports **Multi-AZ** for high availability during long-running migrations.
* **DMS Serverless**: Automatically provisions, scales, and manages replication capacity without manually sizing replication instances.

### Source & Target Endpoints

Connection configurations for the source and destination data stores.

* Supports relational databases plus targets such as **Amazon S3**, **Amazon DynamoDB**, **Amazon Redshift**, **Amazon DocumentDB**, **Amazon Kinesis**, and **Amazon OpenSearch Service**.
* **Requirement**: At least one endpoint (source or target) must be on AWS.

### Replication Tasks (Migration Modes)

Define what data to migrate and how changes are synchronized:

| Migration Mode | Behavior | Best For |
| --- | --- | --- |
| **Full Load** | Migrates existing data once | One-time bulk migration where downtime is acceptable |
| **Full Load + CDC** | Migrates existing data and continuously replicates ongoing changes (*Change Data Capture*) | **Near-zero downtime** cutover while the source DB stays operational |
| **CDC Only** | Replicates only ongoing changes from a specified point in time | Continuous replication when initial data was already loaded separately |

---

Source: [AWS Database Migration Service Documentation](https://docs.aws.amazon.com/dms/latest/userguide/Welcome.html)
