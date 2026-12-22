# Moving data and applications: DataSync, Snow, Transfer Family, DMS, MGN

**Why it matters:** "lowest-cost or fastest way to move X TB with Y bandwidth" and "migrate this database to a different engine" are frequent questions across Domains 3 and 4.

<div class="dia"><svg viewBox="0 0 640 190" role="img" aria-label="Decision guide: online transfer with DataSync when bandwidth is enough; offline physical transfer when it is not; DMS for databases; Application Migration Service for servers."><rect class="b" x="10" y="20" width="200" height="40"/><text x="22" y="45">Files, enough bandwidth</text><line class="ln" x1="210" y1="40" x2="270" y2="40"/><rect class="y" x="270" y="20" width="360" height="40"/><text x="282" y="45" class="ty">DataSync (online), Transfer Family (SFTP)</text><rect class="b" x="10" y="70" width="200" height="40"/><text x="22" y="95">Huge data, slow link</text><line class="ln" x1="210" y1="90" x2="270" y2="90"/><rect class="y" x="270" y="70" width="360" height="40"/><text x="282" y="95" class="ty">Offline: Snowball / Data Transfer Terminal</text><rect class="b" x="10" y="120" width="200" height="40"/><text x="22" y="145">Databases / servers</text><line class="ln" x1="210" y1="140" x2="270" y2="140"/><rect class="y" x="270" y="120" width="360" height="40"/><text x="282" y="145" class="ty">DMS (+ SCT), Application Migration Service</text></svg></div>

## Do the arithmetic first
Time to transfer ≈ data size ÷ usable bandwidth. 100 TB over a 1 Gbps link at full use is roughly 9–10 days; at 100 Mbps it's over three months. If the deadline is shorter than that, the network can't do it: go **offline** (physical device) or add bandwidth (Direct Connect takes weeks to set up).

## Online transfer
- **AWS DataSync**: managed, accelerated online copying between on-premises storage (**NFS, SMB, HDFS, object storage**) and S3, EFS or FSx, and between AWS storage services. Handles scheduling, encryption, integrity checks and incremental runs. "Migrate a file share to EFS/FSx/S3 over the network" → DataSync.
- **AWS Transfer Family**: managed **SFTP/FTPS/FTP/AS2** endpoints into S3 or EFS, for partners who send files that way.
- **S3 Transfer Acceleration**: faster long-distance uploads straight into a bucket.
- **Storage Gateway**: ongoing hybrid access (not a one-time migration tool).

## Offline transfer
**AWS Snow Family** devices (Snowball Edge) are shipped to you, filled locally and shipped back to load into S3; they also offer edge compute for disconnected sites. Exam scenarios still use Snowball for "petabytes, limited bandwidth". Note that **AWS Snowball Edge is no longer available to new customers**: for new customers AWS recommends DataSync to move data over the network, **AWS Data Transfer Terminal** when data has to travel physically, or partner solutions.

### Which transfer tool?
| | DataSync | Transfer Family | S3 Transfer Acceleration | Storage Gateway | Snowball Edge / Data Transfer Terminal |
|---|---|---|---|---|---|
| Moves | files and objects, one-off or scheduled | files that partners send | uploads into one bucket | nothing by itself: gives on-premises apps ongoing access to AWS storage | data on physical devices |
| Path | your network | your partners' internet connection | the internet, then the AWS edge and backbone | your network | shipped or carried |
| Pick it when | migrating a file share or keeping copies in sync | "partners use SFTP" | users far away upload to S3 | hybrid storage that stays in use | the network is too slow for the deadline |

## Databases
- **AWS DMS (Database Migration Service)**: migrates databases to AWS with the source **staying online**, and keeps them in sync with **change data capture (CDC)** until cut-over. Works for **homogeneous** (MySQL → RDS MySQL) and **heterogeneous** (Oracle → Aurora PostgreSQL) migrations.
- **AWS SCT (Schema Conversion Tool)** / DMS Schema Conversion: converts the **schema and code** (stored procedures) for heterogeneous migrations. Rule: different engines → SCT + DMS; same engine → DMS (or native tools).

## Servers and applications
- **AWS Application Migration Service (MGN)**: **lift-and-shift (rehost)** of physical, virtual or cloud servers to EC2 with continuous block-level replication and short cut-over.
- **AWS Application Discovery Service**: inventories on-premises servers, their utilization and dependencies to plan a migration. It is **no longer open to new customers**; AWS points new users to **AWS Transform**, which provides similar capabilities.
- **VMware Cloud on AWS**: move VMware VMs without conversion.

| | DMS | SCT / DMS Schema Conversion | MGN |
|---|---|---|---|
| Moves | the **data** of a database, kept in sync (CDC) while the source runs | the **schema and code** (tables, stored procedures) to another engine | **whole servers** (their disks) to EC2 |
| Needed when | any database migration | the target engine is different | lift-and-shift of servers |

## Exam traps
- Small dataset, good connection, recurring sync → DataSync, not a Snow device.
- Bandwidth math says weeks/months and the deadline is days → offline transfer.
- Oracle → Aurora PostgreSQL with minimal downtime → SCT for the schema + DMS with CDC.
- Rehost hundreds of VMs quickly → Application Migration Service.

## Recap
- Compute transfer time from size and bandwidth before choosing.
- Online: DataSync, Transfer Family; offline: Snow devices (exam) / Data Transfer Terminal (current).
- Databases: DMS (+CDC), SCT for engine changes; servers: Application Migration Service.
