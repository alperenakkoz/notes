# Amazon RDS

Relation Database Service is a managed service for multiple open-source and proprietary relational databases.

**Features:**

* Supports different kinds of DB engines
* Automatic and manual backups
* Multi-AZ
* Read Replicas
* Performance Insights
* Customize DB parameters
* RDS Proxy for a connection pooler
* Various methods of authentication
* Blue/green deployments
* And more...

#### Databases

**MySQL**

* The most popular open-source SQL database that was purchased and is now owned by Oracle.
* Offers replication and partitioning features for scalability and availability.

**MariaDB**

* Oracle bought MySQL, MariaDB made a fork (copy) of MySQL under a different open-source license.
* Continues to maintain high compatibility with MySQL, ensuring a drop-in replacement capability.

**Postgres (PSQL)**

* Most popular open-source SQL database among devs. Has rich features over MySQL but at added complexity.
* Supports advanced data types and functions, such as JSON, XML, and key-value pairs for app development.

**Oracle**

* Oracle’s proprietary SQL database. Well used by Enterprise companies. You have to buy a license to use it.
* Features a complex architecture that supports large-scale databases and multi-tiered applications.

**Microsoft SQL Server**

* Microsoft’s proprietary SQL database. You have to buy a license to use it.
* Integrates seamlessly with other Microsoft products and services, including Azure cloud services.

**IBM DB2**

* IBM’s proprietary SQL database. You have to buy a license to use it.
* Known for its high performance and scalability in large enterprise environments.

**Aurora**

* Fully managed database service that's compatible with MySQL and PostgreSQL.
* Automatically divides your database volume into 10GB segments spread across many disks, enhancing performance and reliability.

#### RDS Encryption

* You can turn on **encryption-at-rest** for all RDS engines.
* You may not be able to turn encryption on for older versions of some engines.
* It will also encrypt the automated backups, snapshots, and read replicas.
* Encryption is handled using the AWS Key Management Service (KMS)
* You can only turn encryption on during creation
  * You can take snapshots and launch new instances with encryption turned on

**Encryption-in-Transit** is provided by default via the database's DNS Endpoint. So, access with DNS endpoint to database.

***

#### RDS Backup

**RDS databases can be backed up in a few ways:**

**Automated Backups**

* Choose a Retention Period between 0 and 35 days
  * 0 days would mean automatic backups are turned off.
  * You can use Point-in-time recovery (PITR) to restore at any 5-minute interval within your retention period.
* Stores transaction logs throughout the day
* **Automated backups are enabled by default**
* All data is stored inside S3
* You define your backup window
* Storage I/O may be suspended during backup
* There is **no additional charge** for automated backups

**Manual Snapshots**

* Taken manually by the user
* Backups persist even if you delete the original RDS instance
* Copied: You can copy snapshots across regions
* Share: You can share snapshots to other AWS accounts
* Export: Manual snapshot can be exported to S3
* There are **additional storage charges** for manual snapshots

**To backup a database your database has to be in the "available" state**

***

#### Restoring Backup

Restoring a backup for automated and manual c**reate a new RDS instance** and restores the data to that instance. It's not fast because it creates a new db, consider that for Recovery Time Objectives (RTOs).

***

#### Subnet Groups

DB subnet group is a **collection of subnets** (usually private subnets) that you create in a VPC and that you then designate for your DB instances.

* Each DB subnet group should have subnets in at least two Availability Zones in a given AWS Region.
* RDS will choose a subnet from your subnet group to deploy your RDS Instance.
* Subnets in a DB subnet group are either public or private.
* For a DB instance to be publicly accessible, all of the subnets in its DB subnet group must be public.

***

#### Multi AZ

Multi-AZ is when you have **one or two standby RDS clusters or instances in another Availability Zone** which fail over in the case an AZ becomes unavailable.

* **Multi-AZ Instance Deployment** is Multi-AZ for **RDS Instances**
* **Multi-AZ Cluster Deployments** is Multi-AZ for **Aurora Clusters**

Multi-AZ create an exact copy of your database and data in another AZ and AWS automatically synchronizes changes in the database over to the standby instance.

**Automatic Failover protection**: If one AZ goes down, failover will occur, and the standby instance will be promoted to primary.

If you don't apply immediately in CLI the multi-AZ will only be provision during next maintenance window

***

#### Read Replicas

**Read-Replicas** allows you to run multiple read-only copies of your database.

The improve **read contention** which in-turn improves performance and latency:

* Read contention is when multiple processes or instances competing for access to the same index or data block at the same time.

{% hint style="info" %}
You **must have automatic backups enabled** to use Read Replicas.
{% endhint %}

**Asynchronous replication** occurs between the primary RDS instance and the replicas.

* You can have **up to 5 replicas** of a database for MySQL, MariaDB, and PostgreSQL.
  * You can have **up to 15 read replicas** for Aurora.
* Each Read Replica will have its own DNS Endpoint.
* Read Replicas will by default use the same Storage Type as the source database.
  * You can change the storage type of a Read Replica.

You can have Multi-AZ replicas, replicas in another region, or even replicas of other read replicas

**Replicas can be promoted to their own database, but this breaks replication.** No automatic failover. If the primary copy fails, you must manually update URLs to point at the copy.

<table data-header-hidden><thead><tr><th width="127"></th><th></th><th></th><th></th><th></th></tr></thead><tbody><tr><td><strong>DBs</strong></td><td><strong>MySQL and Maria DB</strong></td><td><strong>Oracle</strong></td><td><strong>Postgres</strong></td><td><strong>SQL Server</strong></td></tr><tr><td><strong>Replication method</strong></td><td>Logical replication</td><td>Physical replication</td><td>Physical replication</td><td>Physical replication</td></tr><tr><td><strong>Writable?</strong></td><td>Yes, can be enabled</td><td>No</td><td>No</td><td>No</td></tr><tr><td><strong>Can Backup?</strong></td><td>Yes, auto and manual</td><td>Yes, auto and manual</td><td>Yes, manual</td><td>No</td></tr><tr><td><strong>Parallel Replication?</strong></td><td>Yes</td><td>Yes</td><td>No</td><td>Yes</td></tr></tbody></table>

***

#### Multi AZ vs Read Replicas

| **Multi-AZ Deployments**                                  | **Read Replicas**                                                   |
| --------------------------------------------------------- | ------------------------------------------------------------------- |
| Synchronous replication – highly durable                  | Asynchronous replication – highly scalable                          |
| Only database engine on primary instance is active        | All read replicas are accessible and can be used for read scaling   |
| Automated backups are taken from standby                  | No backups configured by default                                    |
| Always span two Availability Zones within a single Region | Can be within an Availability Zone, Cross-AZ, or Cross-Region       |
| Database engine version upgrades happen on primary        | Database engine version upgrade is independent from source instance |
| Automatic failover to standby when a problem is detected  | Can be manually promoted to a standalone database instance          |

***

#### DB Instances

**DB instance** is **an isolated database environment** running in the cloud.

A DB instance **can contain one or multiple user-created databases**.\
Some database engines require that a database name be specified.\
You can have up to 40 Amazon RDS DB instances per AWS Account:

* 10 for each SQL Server edition (Enterprise, Standard, Web, and Express) under the "license-included" model
* 10 for Oracle under the "license-included" model
* 40 for Db2 under the "bring-your-own-license" (BYOL) licensing model
* 40 for MySQL, MariaDB, or PostgreSQL
* 40 for Oracle under the "bring-your-own-license" (BYOL) licensing model

Each database has a user-defined **database identifier** which forms part of the DNS hostname(`my-rd-instance)` and an AWS-defined RDS unique identifier (`mnopqrstuvw`).

`https://my-rd-instance.mnopqrstuvw.us-west-1.rds.amazonaws.com/`

For connection string add the db name at the end of this URL.

DB Identifier **identifies the RDS instance** and is not the database name.

***

#### DB Instance Classes

**DB instance class** just like an EC2 Instance class **determines available compute and memory** or a DB instance.

**DB Instance Class types always start with db.**

* **General-purpose**
  * db.m3, db.m4, db.m5, db.m6i, db.m6g, db.m7g
* **Memory-optimized**
  * Optimized X family: db.x2g, db.x2i, db.x1
  * Optimized Z family (High Frequency CPU): db.z1d
  * Optimized R family (with Balanced Compute): db.r7g, db.r6g, db.r6i, db.r5b, db.r5d, db.r5, db.r4, db.r3
* **Burstable-performance**
  * db.t3, db.t4g
* **Optimized Reads**
  * db.r6gd, db.r6id

***

#### DB Instance Storage

DB instances use **Elastic Block Storage (EBS) volumes for database and log storage.**

* You can utilize:
  * General Purpose SSD (gp2, gp3)
  * Provisioned IOPS SSD (io1, io2 Block Express)
  * Magnetic (Not recommended) (HDD)
* The maximum storage that most DB instance classes is 64 TB
  * Will greatly vary based on engine type and instance type and size
* You can increase the storage size of an EBS:
  * RDS will not let you reduce the size of storage, only increase
  * To decrease storage size, create a new DB instance that has less provisioned storage space

***

#### Performance Insights

Helps you to easily identify bottlenecks and performance issues. By default performance insights is turned on providing 1 week of performance data.

For additional cost you can change retention period to **2 years**.

***

#### RDS Custom

RDS Custom automates database administration tasks and operations.\
Allows customers to **directly manage aspects of RDS instead of AWS** for companies requiring third-party applications or customizations for their databases.

**What you can do:**

* Install third-party applications.
* Install custom patches.
* Create your own automation.

**How does it work:**

* You create RDS Custom DB instances.
* You connect a RDS Custom DB instance endpoint.
* You can directly access the host to make any changes.

**Works with:**

* Microsoft SQL Server
* Oracle Database

<figure><img src="../../../.gitbook/assets/2021-RDS-Custom-for-SQL-Server-1-Overview.png" alt=""><figcaption></figcaption></figure>

***

#### RDS Proxy

Creates a connection pooler so that short lived AWS Lambda functions connecting to RDS does not quickly exhaust all connections.

<figure><img src="../../../.gitbook/assets/DBBLOG-1317-image001-1000x630.png" alt=""><figcaption></figcaption></figure>

A connection pooler reuses existing connections reducing the amount of connections opening and closing.

For example; PGBouncer open source pooler for Postgres.

***

#### Optimized Read and Writes

**RDS Optimized Reads and Writes** allow database operations to maximize performance, efficiency, and throughput:

* Writes 0.5x faster
* Reads 2x faster

**RDS Optimized Reads and Writes utilizes NVMe-based SSD block storage instead of AWS EBS for temporary tables for greater performance.**

Queries that use temporary tables:

* Sorts, hash aggregations, high-load joins, and Common Table Expressions (CTEs)

RDS Optimized Reads and Writes are available for specific combinations of Instance Classes and Engine Versions, e.g.:

* db.r5b + MySQL 8.0
* Some DB engines only allow for optimized reads
* Reads and Writes have different requirements
* Additional database configuration may be required to take advantage of optimize reads and writes

***

#### RDS IAM Authentication

* **IAM Authentication** allows **authentication to an RDS instance's database using an IAM authentication token**, instead of using a password.
* This works with **MySQL**, **MariaDB**, and **PostgreSQL** databases.
* The **authentication token** is a unique string generated by Amazon RDS on request, using **AWS Signature Version 4 (SigV4)**.
* The token is valid for **15 minutes**.
* You can still use **standard database authentication** alongside IAM authentication.
* EC2 instances can use IAM Authentication instead of a password for database connections.

Create a policy and attach to user or role to allow ability to authenticate as specific users. Also create db users and grant database access.

```
arn:aws:rds-db:region:account-id:dbuser:DbiResourceId/db-user-name
```

Generate Auth Token to be used in place of password when authenticating.

```bash
aws rds generate-db-auth-token \
    --hostname mydb.123456789012.us-east-1.rds.amazonaws.com \
    --port 3306 \
    --region us-east-1 \
    --username db_user
## you will use this instead of password
```

A sample command to enable IAM authentication on an RDS instance is:

```bash
aws rds modify-db-instance \
--db-instance-identifier mydbinstance \
--apply-immediately \
--enable-iam-database-authentication
```

***

#### Kerberos Authentication

**Kerberos** is a **network authentication protocol** that is **directly integrated** **with Microsoft Active Directory.**

RDS support for Kerberos and Active Directory provides single sign-on and centralized authentication for database users.

**Works with:**

* **AWS Directory Service** for Microsoft Active Directory
* Your own **on-premises Active Directory**

**Can be used with the following database types:**

* **Microsoft SQL Server**
* **PostgreSQL**
* **MySQL**
* **Oracle**

**Additional Details:**

* **Microsoft SQL Server** and **PostgreSQL** DB instances support one-way and two-way forest trust relationships.
* **Oracle DB instances** support one-and two-way **external** and forest trust relationships.

***

#### Secrets Manager Integration

AWS Secrets Manager **can manage an RDS instance's master user password**, allowing it to be rotated automatically.

* By default, the password is rotated every seven days.
* Web applications need to be configured to programmatically retrieve the password from Secrets Manager.
* If you delete a DB instance, the secret (password) is also deleted.

**Limitations (does not work with):**

* Microsoft SQL Server
* Amazon RDS Blue/Green Deployment
* Amazon RDS Custom
* Oracle Data Guard switchover
* RDS for Oracle with CDB(container database)

**Sample Command to Let Secrets Manager Manage the Master User Password for RDS:**

```bash
aws rds modify-db-instance \
--db-instance-identifier mydbinstance \
--db-instance-class db.m5.large \
--apply-immediately \
--manage-master-user-password
```

RDS generates the master user password and manages it throughout its lifecycle in Secrets Manager.

***

#### Master User Account

That's the initial database account that's created when you provision a new DB instance.

This account is granted **full administrative privileges** on the database

Master User Account username and password is set at the **time of creation** of the RDS instance.

```bash
aws rds create-db-instance \
  --db-instance-identifier mydbinstance \
  --allocated-storage 20 \
  --db-instance-class db.t3.micro \
  --engine mysql \
  --master-username mymasteruser \
  --master-user-password mysecurepassword
```

The username will be visible in the AWS console.

It's recommended to **not directly** use the Master User Account for daily use.\
Instead, you should create database users with the least amount of permission to perform specific duties.

You can **reset** the Master User Account password:

```bash
aws rds modify-db-instance \
  --db-instance-identifier your-instance-identifier \
  --master-user-password 'new_password' \
  --apply-immediately
```

Password format and restrictions vary per database engine but generally, passwords need to be at least 8 characters long.

***

#### Database Activity Streams

**Database Activity Streams** allows you to **control administrator access to data streams** to secure both external and internal security threats.

**Turning on Activity Streams via the AWS CLI**

```bash
aws rds start-activity-stream \
  --mode async \
  --kms-key-id my-kms-key-arn \
  --resource-arn my-instance-arn \
  --engine-native-audit-fields-included \
  --apply-immediately
```

• Amazon RDS pushes activities to an Amazon Kinesis data stream in near real time.\
• Kinesis stream is created automatically.

* Activity streams feature in Amazon RDS is free; Kinesis is not.\
  • From Kinesis, you can monitor the activity stream, or other services and applications can consume the activity stream for further analysis.

***

#### Parameter Groups

**Parameter group** acts as a **container for engine configuration values** that are applied to one or more DB instances. Parameter groups let you change database parameters that specify how the database is configured.

Modifying a parameter group to change database parameters via AWS CLI:

```bash
aws rds modify-db-parameter-group \
  --db-parameter-group-name mydbparametergroup \
  --parameters "ParameterName=max_connections,ParameterValue=250,ApplyMethod=immediate" \
               "ParameterName=max_allowed_packet,ParameterValue=1024,ApplyMethod=immediate"
```

**Each database engine will completely different database parameters:**

***

#### Public Accessibility

**RDS Public Access(sible)** option changes if the DNS Endpoint will resolve to the private IP address from **traffic from outside the VPC**.

Example command to create a publicly accessible RDS instance:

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
  --engine-version 8.0.23
```

{% hint style="info" %}
**Public Access** does not override Security Groups rules, so ensure you allow inbound traffic on your specific DB ports.
{% endhint %}

The **Public Access** feature is useful when you are confident with password authentication and security groups, and you want the convenience to connect to the RDS instance without having to use an intermediate way of accessing the RDS instance's database.

***

### Establishing Public Connections

#### **Public Access RDS Connection Options**

When the DNS Endpoint with Public access is on, there are a few options for connecting:

1. Use a **Database management / DB IDE** tool to establish a connection (e.g., TablePlus, DBeaver, DataGrip, Navicat).
2. Use **AWS CloudShell** and use a database client or database driver via code to establish a connection.
3. Use a database client via your local terminal (e.g., psql, mysql).
4. Programmatically connect with a **database driver** from your language of choice (e.g., JDBC).
   1. Generally, you will do this via a web server.

#### What is a connection URL string?

A connection URL string is a single string containing all the parameters necessary to connect to a database. It’s a convenient way to quickly configure a connection for database drivers and database command-line clients.

#### Formats for Different Database Types:

* **MySQL Format:**\
  `mysql://[hostname]:[port]/[databaseName]?[properties]`
* **MariaDB Format:**\
  `mariadb://[hostname]:[port]/[databaseName]?[properties]`
* **PSQL Format:**\
  `postgresql://[username]:[password]@[hostname]:[port]/[databaseName]?[properties]`
* **Oracle Format:**\
  `oracle:thin:@[hostname]:[port]:[SID]`\
  or\
  `jdbc:oracle:thin:@//[hostname]:[port]/[serviceName]`
* **SQL Server Format:**\
  `sqlserver://[hostname]:[port];databaseName=[databaseName];user=[user];password=[password]`

#### Default Ports for Database Engines:

* **MySQL:** 3306
* **PostgreSQL:** 5432
* **Oracle:** 1521
* **SQL Server:** 1433
* **Aurora MySQL:** 3306
* **Aurora PostgreSQL:** 5432

***

### Establishing Private Connections

Private RDS Connection Options:

* Launch a Cloud9 server (in a public subnet) in the same VPC
* Connect through a Bastion or Jumpbox and tunnel through the box
* Launch an EC2 instance and connect via SSH or Sessions Manager and establish a connection
* Use AWS Client VPN to connect your machine to your VPC and establish a connection to your VPC
* For on-premise using AWS Direct Connect, they can join from their on-premise network
* AWS CloudShell **can’t be used** because it doesn’t reside within a customer-managed VPC

***

#### RDS Security Groups

To establish a connection for both **public** and **private** connections, you need to open the DB ports **inbound**.

When a database hangs during a connection, it’s often due to **misconfigured Security Group rules**.

***

#### RDS Blue Green Deployments

**RDS Blue/Green Deployments** copies a production database environment in a separate, synchronized staging environment.

* Test database changes in a safe staging environment without affecting the production environment.
* Stay current with database patches and system updates.
* Implement and test newer database features.

**Creating a blue/green deployment for RDS via AWS CLI**:

```bash
aws rds create-blue-green-deployment \
--blue-green-deployment-name my-blue-green-deployment \
--source arn:aws:rds:us-east-2:123456789012:db:mydb1 \
--target-engine-version 8.0.31 \
--target-db-parameter-group-name mydbparametergroup \
--target-db-instance-class db.m5.8xlarge \
--upgrade-target-storage-config
```

_Different database engines will require different prerequisites steps before replication._

***

#### RDS Extended Support

**Amazon RDS Extended Support** allows you to run your database on a major engine version past the RDS end of standard support date for an additional cost.

* Gives you more time to upgrade to a supported major engine version.
* Amazon RDS will supply patches for Critical and High CVEs as defined by the National Vulnerability Database (NVD) CVSS severity ratings.
* Available for up to 3 years past the RDS end of standard support date for a major engine version.
  * After this point, AWS will automatically upgrade your RDS engine version.
