# Amazon RDS

**Amazon Relational Database Service (RDS)** is a managed service for running open-source and proprietary relational databases in AWS. It automates hardware provisioning, database setup, patching, backups, high availability, and scaling.

## Core Capabilities

* Multiple managed relational database engines (open-source, proprietary, and cloud-native)
* Automated backups with Point-in-Time Recovery (PITR) and manual snapshots
* Multi-AZ deployments for high availability and Read Replicas for read scaling
* Customizable DB parameter groups and Blue/Green deployments
* Connection pooling via **RDS Proxy** and query diagnostics via **Performance Insights**
* Multiple authentication methods (password, IAM, Kerberos) and encryption at rest/in transit

---

## Supported Database Engines

| Engine | Category | Licensing | Default Port | Key Characteristics |
| --- | --- | --- | --- | --- |
| **MySQL** | Open-source | Open-source | `3306` | Popular SQL database owned by Oracle; supports replication and partitioning |
| **MariaDB** | Open-source | Open-source | `3306` | Community-developed fork of MySQL maintaining high drop-in compatibility |
| **PostgreSQL** | Open-source | Open-source | `5432` | Feature-rich SQL database supporting advanced data types (`JSONB`, XML, arrays) and extensions |
| **Oracle** | Proprietary | BYOL or License Included | `1521` | Enterprise SQL database |
| **Microsoft SQL Server** | Proprietary | License Included / BYOL | `1433` | Enterprise Microsoft SQL database with tight Microsoft ecosystem integration |
| **IBM Db2** | Proprietary | BYOL | — | Enterprise SQL database designed for high-performance workloads |
| **Amazon Aurora** | Cloud-native | AWS-managed | `3306` / `5432` | AWS-built, MySQL- and PostgreSQL-compatible engine with distributed storage striped into 10 GB segments replicated 6 ways across 3 AZs |

---

## DB Instances, Classes & Storage

### DB Instances

A **DB instance** is an isolated database environment that can host one or more user-created databases.

* **Default Soft Quota**: **40** RDS DB instances per AWS account (up to **10** each for License-Included SQL Server and Oracle; up to **40** for MySQL, MariaDB, PostgreSQL, BYOL Oracle, and BYOL Db2).
* **DNS Endpoint**: Formed from your user-defined **DB identifier** (e.g., `my-rds-instance`) and an AWS-generated unique identifier:

```text
my-rds-instance.mnopqrstuvw.us-west-1.rds.amazonaws.com
```

* **Stopping an RDS Instance**: You can temporarily stop a DB instance for dev/test cost savings (storage is still billed). AWS **automatically restarts it after 7 days**.

### DB Instance Classes

Instance classes start with `db.` and define vCPU, memory, and network capacity:

| Family | Example Classes | Best For |
| --- | --- | --- |
| **General-purpose** | `db.m5`, `db.m6i`, `db.m6g`, `db.m7g` | Balanced compute, memory, and networking |
| **Memory-optimized** | `db.r5`, `db.r6i`, `db.r6g`, `db.r7g`, `db.x2g`, `db.x2i`, `db.z1d` | Memory-intensive database workloads |
| **Burstable-performance** | `db.t3`, `db.t4g` | Dev/test or low-to-moderate baseline traffic with occasional bursts |
| **Optimized Reads (NVMe)** | `db.r6gd`, `db.r6id`, `db.m6gd`, `db.m6id` | Complex analytical/temporary-table queries using local NVMe SSD instance store |

### DB Instance Storage

RDS uses **Amazon EBS** volumes for database and log storage:

| Storage Type | Volume Options | Use Case |
| --- | --- | --- |
| **General Purpose SSD** | `gp2`, `gp3` | Cost-effective storage for most relational workloads |
| **Provisioned IOPS SSD** | `io1`, `io2 Block Express` | Sustained high IOPS and low latency for I/O-intensive production databases |
| **Magnetic (HDD)** | `standard` | Legacy only; not recommended for new workloads |

* **Maximum Storage**: Up to **64 TiB** for most engines (**16 TiB** for SQL Server).
* **Scaling Storage**: Storage can be scaled **up** manually or via **Storage Autoscaling**, but **cannot be reduced** directly—shrinking requires creating a smaller instance and migrating data.

### DB Parameter Groups

A **DB parameter group** is a container of engine-specific configuration values applied to one or more DB instances (each engine has its own distinct parameters).

```bash
aws rds modify-db-parameter-group \
  --db-parameter-group-name mydbparametergroup \
  --parameters "ParameterName=max_connections,ParameterValue=250,ApplyMethod=immediate" \
               "ParameterName=max_allowed_packet,ParameterValue=1024,ApplyMethod=immediate"
```

### Amazon RDS Custom

**Amazon RDS Custom** is a managed database service for **Oracle** and **Microsoft SQL Server** that grants OS-level and database-level host access for legacy or third-party applications requiring custom patches, agents, or automation.

<figure><img src="../../../.gitbook/assets/2021-RDS-Custom-for-SQL-Server-1-Overview.png" alt=""><figcaption></figcaption></figure>

---

## High Availability & Read Scaling

RDS separates **high availability** (Multi-AZ) from **read scaling** (Read Replicas). Choosing the right option depends on whether you need synchronous durability/failover, readable standbys, or asynchronous read offload.

```text
Multi-AZ DB Instance (HA):
  App ──▶ Primary (AZ 1) ──[Sync Replication]──▶ Standby (AZ 2, non-readable)

Multi-AZ DB Cluster (HA + Reads):
  App (Writes) ──▶ Writer (AZ 1) ──[Sync Replication]──▶ Reader 1 (AZ 2)
  App (Reads)  ──────────────────▶ Reader Endpoint ────▶ Reader 2 (AZ 3)

Read Replicas (Read Scaling / Cross-Region DR):
  App (Writes) ──▶ Primary ──[Async Replication]──▶ Read Replica(s) (Same AZ / Cross-AZ / Cross-Region)
  App (Reads)  ───────────────────────────────────▶ Read Replica Endpoint(s)
```

### Multi-AZ Deployments

**Multi-AZ** provides high availability and durability by synchronously replicating data to one or two standby instances in other Availability Zones.

* **Multi-AZ DB Instance**: One primary instance + one **non-readable** standby in a second AZ.
* **Multi-AZ DB Cluster**: One writer instance + **two readable** standby instances across three AZs (supported for **MySQL** and **PostgreSQL**).
* **Automatic Failover**: If the primary fails or an AZ goes down, RDS automatically promotes a standby and updates the DNS endpoint.
* If `--apply-immediately` is not specified in the CLI, enabling Multi-AZ occurs during the next maintenance window.

### Read Replicas

**Read Replicas** offload read-heavy traffic from the primary database to reduce read contention and improve performance.

> **Note:** Automated backups must be enabled on the source DB instance to create Read Replicas.

* Uses **asynchronous replication** from the primary instance.
* Supports **up to 15 read replicas** for MySQL, MariaDB, PostgreSQL, and Aurora (up to **5** for Oracle and SQL Server).
* Each Read Replica has its own DNS endpoint and can use a different storage type than the source.
* Can be deployed in the same AZ, Cross-AZ, Cross-Region, or as Multi-AZ replicas.
* Can be **manually promoted** to a standalone writable database (which breaks replication). There is **no automatic failover** from a primary to a Read Replica.

#### Read Replica Properties by Engine

| Property | MySQL & MariaDB | Oracle | PostgreSQL | SQL Server |
| --- | --- | --- | --- | --- |
| **Replication Method** | Logical | Physical | Physical | Physical |
| **Writable?** | Yes (can be enabled) | No | No | No |
| **Backups Supported?** | Auto & manual | Auto & manual | Auto & manual | No |
| **Parallel Replication?** | Yes | Yes | No | Yes |

### Multi-AZ DB Instance vs. Multi-AZ DB Cluster vs. Read Replicas

| Feature | Multi-AZ DB Instance | Multi-AZ DB Cluster | Read Replicas |
| --- | --- | --- | --- |
| **Primary Goal** | High availability & durability | High availability + readable standbys | Read scalability & Cross-Region DR |
| **Replication** | Synchronous | Synchronous | Asynchronous |
| **Topology** | 1 primary + 1 standby (2 AZs) | 1 writer + 2 readers (3 AZs) | Up to 15 replicas (5 for Oracle/SQL Server) |
| **Readable Standby/Replica?** | No | Yes | Yes |
| **Supported Engines** | All RDS engines | MySQL, PostgreSQL | MySQL, MariaDB, PostgreSQL, Oracle, SQL Server, Aurora |
| **Scope** | Multi-AZ within 1 Region | Multi-AZ within 1 Region | Same AZ, Cross-AZ, or Cross-Region |
| **Backups** | Taken from standby | Automated backups supported | Not enabled by default |
| **Failover / Promotion** | Automatic failover | Automatic failover | Manual promotion to standalone DB |
| **Engine Upgrades** | Upgraded alongside primary | Upgraded alongside cluster | Can be upgraded independently |

---

## Amazon Aurora Highlights (SAA-C03)

**Amazon Aurora** is AWS's cloud-native relational database (MySQL- and PostgreSQL-compatible) with decoupled compute and distributed storage.

* **Distributed Storage Architecture**: Automatically scales from **10 GB to 128 TiB** in 10 GB increments, replicated **6 ways across 3 Availability Zones** (survives loss of **2 copies** without affecting writes and **3 copies** without affecting reads).
* **Aurora Replicas & Endpoints**: Supports up to **15 read replicas** (with **Aurora Auto Scaling**), plus built-in endpoints:
  * **Writer Endpoint**: Always points to the current primary writer instance.
  * **Reader Endpoint**: Automatically load-balances read connections across available Aurora Replicas.
  * **Custom Endpoints**: Routes traffic to a specific subset of instances (e.g., dedicated analytical replicas).
* **Aurora Serverless v2**: Scales compute capacity (**ACUs**) instantaneously in fine-grained increments to match workload demand, and supports **scaling down to 0 ACUs** (auto-pause/resume) on supported Aurora MySQL (`3.08+`) and Aurora PostgreSQL (`13.15+`, `14.12+`, `15.7+`, `16.3+`) versions.
* **Aurora Global Database**: Cross-Region replication with typical **< 1 second** RPO lag and **< 1 minute** RTO promotion for disaster recovery and low-latency local reads across up to **5 secondary Regions** (or **10 secondary Regions** in newer configurations).
* **Aurora Write Forwarding**: Allows applications in secondary Regions (or connected to read replicas) to send write queries to a local reader endpoint, which transparently forwards them to the primary writer instance.
* **Aurora Parallel Query** *(Aurora MySQL)*: Pushes analytical query processing down directly to the distributed Aurora storage layer for faster queries without degrading transactional workloads.

### Aurora Fast Cloning vs. Aurora Backtrack

| Feature | Fast Cloning | Backtrack *(Aurora MySQL only)* |
| --- | --- | --- |
| **Purpose** | Create a separate staging/test cluster quickly | Undo accidental data changes (e.g., `DROP TABLE`) in place |
| **How It Works** | Copy-on-write clone without duplicating storage initially | Rewinds the existing database to a prior point in time |
| **Creates a New Cluster?** | Yes (in minutes) | No (in-place rewind, no snapshot restore needed) |

---

## Performance & Operations

### Amazon RDS Proxy

**Amazon RDS Proxy** is a fully managed, highly available connection pooler (similar in concept to PgBouncer for PostgreSQL) that pools and shares database connections. It prevents short-lived serverless workloads like **AWS Lambda** from exhausting database connections and reduces failover time.

<figure><img src="../../../.gitbook/assets/DBBLOG-1317-image001-1000x630.png" alt=""><figcaption></figcaption></figure>

### Optimized Reads vs. Optimized Writes

| Feature | RDS Optimized Reads | RDS Optimized Writes |
| --- | --- | --- |
| **Performance Gain** | **Up to 2x** faster complex queries | **Up to 2x** higher write transaction throughput |
| **Mechanism** | Places temporary tables (sorts, hash aggregations, joins, CTEs) on local NVMe SSD instance store instead of EBS | Eliminates the doublewrite buffer using atomic writes on the AWS Nitro System |
| **Availability** | Depends on specific DB engine versions and NVMe instance classes | Supported MySQL/MariaDB engine versions and instance classes |

### Performance Insights

Monitors database load and helps identify SQL bottlenecks and wait events. Provides **7 days** of rolling performance history for free, with paid retention up to **2 years**.

### Blue/Green Deployments

**Amazon RDS Blue/Green Deployments** create a fully managed, synchronized staging environment (*green*) from your production database (*blue*), allowing you to safely test engine upgrades, schema changes, or parameter updates and switch over with minimal downtime.

```bash
aws rds create-blue-green-deployment \
  --blue-green-deployment-name my-blue-green-deployment \
  --source arn:aws:rds:us-east-2:123456789012:db:mydb1 \
  --target-engine-version 8.0.35 \
  --target-db-parameter-group-name mydbparametergroup \
  --target-db-instance-class db.m5.8xlarge \
  --upgrade-target-storage-config
```

> **Note:** Each database engine has specific prerequisites before creating a Blue/Green deployment.

### RDS Extended Support

**Amazon RDS Extended Support** lets you continue running a major engine version past its RDS end-of-standard-support date for an additional fee.

* Provides up to **3 years** of additional time to upgrade.
* Supplies patches for Critical and High CVEs (per NVD CVSS ratings).
* After Extended Support ends, AWS automatically upgrades the DB instance to a supported major version.

---

## Backups & Recovery

### Automated Backups vs. Manual Snapshots

| Feature | Automated Backups | Manual Snapshots |
| --- | --- | --- |
| **Trigger** | Automatic (enabled by default) | User-initiated |
| **Retention** | **0 to 35 days** (`0` disables automated backups) | Persists indefinitely until explicitly deleted (even after DB deletion) |
| **Point-in-Time Recovery (PITR)** | Yes — to any second (within up to 5 minutes of latest restorable time) via daily full snapshot + continuous transaction logs to S3 | No (restores to exact snapshot timestamp) |
| **I/O Impact** | Storage I/O may briefly suspend on Single-AZ (taken from standby in Multi-AZ) | Same as automated backups |
| **Sharing / Copying** | Local to the Region (copy to make manual snapshot for cross-Region/sharing) | Can be copied across Regions, shared with other AWS accounts, or exported to S3 |
| **Cost** | **Free** up to 100% of total provisioned DB storage in the Region | Incurs ongoing storage charges |

> **Note:** A DB instance must be in the `available` state to take a backup.

### Restoring a Backup

Restoring either an automated backup or a manual snapshot **creates a brand-new RDS instance**. Factor this provisioning time into your Recovery Time Objective (RTO).

---

## Networking & Connectivity

### DB Subnet Groups

A **DB subnet group** is a collection of subnets (typically private) in a VPC designated for your RDS instances.

* Must include subnets in **at least two Availability Zones** in the Region.
* RDS selects a subnet from the group when launching the instance.
* For a DB instance to be publicly accessible, all subnets in its DB subnet group must have a route to an Internet Gateway.

### Public vs. Private Connectivity

#### Public Accessibility

Enabling **Public Access** assigns a public IP address to the DB instance so its DNS endpoint resolves to the public IP from outside the VPC (and to the private IP from inside the VPC). When disabled, the instance is accessible only from within the VPC.

```bash
aws rds create-db-instance \
  --db-instance-identifier mypublicdbinstance \
  --db-instance-class db.t3.micro \
  --engine mysql \
  --allocated-storage 20 \
  --master-username adminuser \
  --master-user-password securepassword123 \
  --publicly-accessible \
  --backup-retention-period 7 \
  --engine-version 8.0.35
```

**Public Connection Options:**
1. Database GUI client (e.g., TablePlus, DBeaver, DataGrip).
2. AWS CloudShell with a CLI client or SDK.
3. Local CLI client (`psql`, `mysql`).
4. Application code via a database driver (e.g., JDBC).

#### Private Connection Options

* Connect via an EC2 instance or bastion host in the same VPC (using SSH or **SSM Session Manager** port forwarding).
* Use **AWS Client VPN** or Site-to-Site VPN to access the VPC.
* Use **AWS Direct Connect** from on-premises networks.
* Use **AWS CloudShell** configured with a **VPC environment** (standard non-VPC CloudShell cannot reach private subnets).

### RDS Security Groups

Both public and private connections require an **inbound rule** on the RDS Security Group permitting traffic on the database engine port. Connection timeouts or hangs are most commonly caused by missing Security Group or NACL rules.

> **Warning:** Enabling **Public Access** does not override **Security Group** rules—you must still allow inbound traffic on the database port.

### Connection String Formats & Default Ports

| Engine | Default Port | Connection String Format |
| --- | --- | --- |
| **MySQL** | `3306` | `mysql://[hostname]:[port]/[databaseName]?[properties]` |
| **MariaDB** | `3306` | `mariadb://[hostname]:[port]/[databaseName]?[properties]` |
| **PostgreSQL** | `5432` | `postgresql://[username]:[password]@[hostname]:[port]/[databaseName]?[properties]` |
| **Oracle** | `1521` | `jdbc:oracle:thin:@//[hostname]:[port]/[serviceName]` |
| **SQL Server** | `1433` | `sqlserver://[hostname]:[port];databaseName=[databaseName];user=[user];password=[password]` |
| **Aurora MySQL / PostgreSQL** | `3306` / `5432` | Same as MySQL / PostgreSQL |

---

## Security, Authentication & Auditing

### Encryption

* **Encryption at Rest**: Supported on all RDS engines via **AWS KMS**. Encrypts underlying storage, automated backups, snapshots, and read replicas.
  * **Can only be enabled at instance creation**. To encrypt an existing unencrypted instance: take a snapshot → copy it with encryption enabled → restore a new DB instance.
* **Encryption in Transit**: Supported via **SSL/TLS** when connecting to the database endpoint (can be enforced via engine parameters such as `rds.force_ssl` or `require_secure_transport`).

### Authentication Methods Overview

| Method | Supported Engines | Credential Type | Best For |
| --- | --- | --- | --- |
| **Password (Master / DB Users)** | All | Static DB password | Standard app/user access (pair with Secrets Manager) |
| **RDS IAM Authentication** | MySQL, MariaDB, PostgreSQL | Short-lived SigV4 token (**15 min**) | Passwordless access for AWS services/EC2/Lambda |
| **Kerberos Authentication** | SQL Server, PostgreSQL, MySQL, Oracle | Active Directory tickets (SSO) | Centralized enterprise AD authentication |
| **Secrets Manager Integration** | All | Auto-rotated master password (default **7 days**) | Automated credential lifecycle & rotation |

#### Master User Account

The initial administrative account created when provisioning a DB instance. Avoid using it for daily application traffic—create dedicated least-privilege database users instead.

```bash
aws rds create-db-instance \
  --db-instance-identifier mydbinstance \
  --allocated-storage 20 \
  --db-instance-class db.t3.micro \
  --engine mysql \
  --master-username mymasteruser \
  --master-user-password mysecurepassword
```

Reset the master password:

```bash
aws rds modify-db-instance \
  --db-instance-identifier your-instance-identifier \
  --master-user-password 'new_password' \
  --apply-immediately
```

#### RDS IAM Authentication

Allows authenticating to **MySQL**, **MariaDB**, and **PostgreSQL** using a short-lived **IAM authentication token** (generated via AWS SigV4, valid for **15 minutes**) instead of a static password. Standard password authentication can remain active alongside IAM auth.

Resource ARN format for the IAM policy:

```text
arn:aws:rds-db:region:account-id:dbuser:DbiResourceId/db-user-name
```

Generate an auth token via AWS CLI:

```bash
aws rds generate-db-auth-token \
  --hostname mydb.123456789012.us-east-1.rds.amazonaws.com \
  --port 3306 \
  --region us-east-1 \
  --username db_user
```

Enable IAM authentication on an existing instance:

```bash
aws rds modify-db-instance \
  --db-instance-identifier mydbinstance \
  --apply-immediately \
  --enable-iam-database-authentication
```

#### Kerberos Authentication

Integrates RDS with **AWS Directory Service for Microsoft Active Directory** or an **on-premises Active Directory** for single sign-on and centralized user authentication.

* Supported engines: **Microsoft SQL Server**, **PostgreSQL**, **MySQL**, and **Oracle**.
* SQL Server and PostgreSQL support one-way and two-way forest trusts; Oracle also supports external trusts.

#### Secrets Manager Integration

Amazon RDS can manage and automatically rotate the master user password directly in **AWS Secrets Manager** (default rotation every **7 days**). When the DB instance is deleted, the managed secret is also deleted.

```bash
aws rds modify-db-instance \
  --db-instance-identifier mydbinstance \
  --apply-immediately \
  --manage-master-user-password
```

### Database Activity Streams

Streams database activity in near real time to an automatically created **Amazon Kinesis Data Stream** for auditing and security monitoring.

```bash
aws rds start-activity-stream \
  --mode async \
  --kms-key-id my-kms-key-arn \
  --resource-arn my-instance-arn \
  --engine-native-audit-fields-included \
  --apply-immediately
```

> **Note:** The RDS Activity Streams feature itself has no additional RDS charge, though standard **Amazon Kinesis** and **AWS KMS** charges apply.
