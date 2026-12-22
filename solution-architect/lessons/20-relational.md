# Relational databases: RDS, Aurora, replicas and proxies

**Why it matters:** Task 3.3 and many resilience questions hinge on telling Multi-AZ (availability) from read replicas (read scaling), and RDS from Aurora.

<div class="dia"><svg viewBox="0 0 640 200" role="img" aria-label="Multi-AZ: a primary replicates synchronously to a standby in another AZ that takes over on failure and serves no reads. Read replicas: the primary replicates asynchronously to replicas that serve read traffic."><rect class="o" x="10" y="20" width="300" height="160"/><text x="22" y="42">Multi-AZ (availability)</text><rect class="b" x="30" y="70" width="110" height="44"/><rect class="g" x="30" y="70" width="6" height="44"/><text x="44" y="97">Primary</text><rect class="b" x="180" y="70" width="110" height="44"/><text x="194" y="97">Standby</text><line class="ln" x1="140" y1="92" x2="180" y2="92"/><text x="30" y="140" class="m">synchronous, automatic failover</text><text x="30" y="160" class="m">standby serves no reads</text><rect class="o" x="330" y="20" width="300" height="160"/><text x="342" y="42">Read replicas (performance)</text><rect class="b" x="350" y="70" width="100" height="44"/><rect class="g" x="350" y="70" width="6" height="44"/><text x="362" y="97">Primary</text><rect class="b" x="490" y="56" width="110" height="30"/><text x="502" y="76">Replica 1</text><rect class="b" x="490" y="100" width="110" height="30"/><text x="502" y="120">Replica 2</text><line class="ln" x1="450" y1="92" x2="490" y2="72"/><line class="ln" x1="450" y1="92" x2="490" y2="114"/><text x="350" y="160" class="m">asynchronous, serve reads</text></svg></div>

## Amazon RDS
**RDS** runs MySQL, PostgreSQL, MariaDB, Oracle, SQL Server and Db2 for you: provisioning, patching, backups, failover. You choose instance class and storage (gp3 or Provisioned IOPS io1/io2 for I/O-heavy databases). **Storage autoscaling** grows storage automatically when it runs low. Choose the engine the application already uses (e.g. MySQL vs PostgreSQL features and licensing); Oracle/SQL Server bring license costs.

## Multi-AZ vs read replicas
- **Multi-AZ DB instance**: a **synchronous standby** in another AZ. On failure or maintenance, RDS fails over automatically by switching the DNS endpoint. The standby **does not serve reads**. Purpose: **availability**.
- **Multi-AZ DB cluster**: a writer plus **two readable standbys** in three AZs (semisynchronous) — faster failover and some read capacity.
- **Read replicas**: **asynchronous** copies that serve **read traffic** (reports, read-heavy apps), in the same or **another Region**. A replica can be **promoted** to a standalone database (manual DR). Purpose: **read scaling**. Because replication is asynchronous, replicas can lag.

| | Multi-AZ DB instance | Multi-AZ DB cluster | Read replica | Aurora Replica |
|---|---|---|---|---|
| Copy made | synchronously | semisynchronously | asynchronously (can lag) | shares the cluster's storage |
| Serves reads? | **no** | yes (two readable standbys) | yes | yes, through the reader endpoint |
| Where | another AZ | three AZs | same or **another Region** | AZs of the Region |
| On failure | automatic failover | automatic failover | you promote it manually | automatic failover target |
| Purpose | availability | availability + some reads | read scaling, cross-Region DR | reads + availability |

## Amazon Aurora
**Aurora** is AWS's MySQL- and PostgreSQL-compatible engine with a distributed storage layer:
- The cluster volume keeps **copies of the data across three AZs** and grows automatically.
- **Up to 15 Aurora Replicas** share that storage (low replica lag), serve reads through the **reader endpoint**, and are failover targets.
- **Aurora Global Database**: one primary Region and **up to 10 read-only secondary Regions** (older material says 5), with fast storage-level replication — for global reads and fast cross-Region DR.
- **Aurora Serverless v2**: capacity in **ACUs** scales automatically with load (and can scale to zero with auto-pause) — for variable or unpredictable workloads, dev/test.

| | RDS | Aurora |
|---|---|---|
| Engines | MySQL, PostgreSQL, MariaDB, Oracle, SQL Server, Db2 | MySQL- and PostgreSQL-compatible only |
| Storage | a volume you size (storage autoscaling grows it) | a cluster volume with copies across three AZs that grows automatically |
| Read copies | read replicas (asynchronous) | up to 15 Aurora Replicas on shared storage |
| Other Regions | cross-Region read replica | Global Database (up to 10 secondary Regions) |
| Automatic capacity | — | Serverless v2 |
| Pick it when | the engine isn't MySQL/PostgreSQL, or a simple single database | MySQL/PostgreSQL needing high availability, many readers, global reach |

## More RDS and Aurora features
- **RDS Custom** (Oracle, SQL Server): a managed database where you can **access and customize the operating system and database environment** — for legacy or packaged apps that need it.
- **Aurora custom endpoints** point to a chosen subset of instances (e.g. larger instances for analytics queries, others for the app).
- **Aurora cloning** creates a copy of a cluster quickly using **copy-on-write**: little extra storage at first — ideal for a test copy of production.
- **Babelfish for Aurora PostgreSQL** accepts connections from **SQL Server clients**, so SQL Server apps can move to Aurora PostgreSQL with few code changes.
- **Aurora Auto Scaling** adds or removes Aurora Replicas with load.
- **RDS event notifications** (through SNS or EventBridge) report events such as failovers, backups and configuration changes.

## Connections: RDS Proxy
**RDS Proxy** keeps a **pool of database connections** and shares them among many clients. It protects the database from connection storms (typically **Lambda** functions scaling out), and makes failovers faster and more transparent. It can enforce IAM authentication and read credentials from Secrets Manager.

## Security and operations
- **IAM database authentication** (MariaDB, MySQL, PostgreSQL): apps connect with a short-lived authentication token instead of a password.
- A **stopped** DB instance stops instance-hour charges, but you still pay for provisioned storage and backups — for a long pause, snapshot and delete instead.

## Migrating into Aurora MySQL
- From **RDS for MySQL**: create an **Aurora read replica** of the instance; when replica lag reaches 0, point clients to it and promote it to a standalone cluster (or restore an RDS snapshot into Aurora).
- From **external MySQL**: back it up with **Percona XtraBackup** to S3 and create the Aurora cluster from those files, or use DMS.
- **DMS Multi-AZ** replication instances keep a synchronous standby in another AZ for high availability during long migrations.

## Backups and encryption
- Automated backups give point-in-time restore (retention 0–35 days); manual snapshots are kept until you delete them.
- You **can't modify** a running instance to turn on encryption at rest. Create a new, encrypted instance from it: restore a snapshot (or an encrypted snapshot copy) with a KMS key, create an **encrypted read replica in the same Region and promote it**, or use a **blue/green deployment** to minimize downtime. Older material mentions only the snapshot route.

## Exam traps
- Survive an AZ failure → Multi-AZ. Offload reporting queries → read replica. They're different features.
- Read replica in another Region is the RDS answer for cross-Region DR/reads; Aurora's is Global Database.
- Lambda exhausting DB connections → RDS Proxy.
- Unpredictable, intermittent load with least management → Aurora Serverless v2.
- Can't enable encryption on a running unencrypted instance → create an encrypted copy (snapshot restore, encrypted read replica, or blue/green for least downtime).

## Recap
- Multi-AZ = synchronous standby for availability; read replicas = asynchronous copies for reads.
- Aurora: storage across 3 AZs, up to 15 replicas, Global Database to 10 Regions, Serverless v2.
- RDS Proxy pools connections; encryption can't be switched on in place, so you create an encrypted copy.
