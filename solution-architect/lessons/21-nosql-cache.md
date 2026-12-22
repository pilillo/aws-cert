# Purpose-built databases and caching: DynamoDB, ElastiCache and friends

**Why it matters:** "determine an appropriate database type" and "integrate caching" are explicit skills; the exam rewards matching the data model to the database.

<div class="dia"><svg viewBox="0 0 640 170" role="img" aria-label="Lazy-loading cache: the application reads from the cache first; on a miss it reads the database and writes the result into the cache."><rect class="b" x="10" y="60" width="120" height="50"/><text x="30" y="90">App</text><line class="ln" x1="130" y1="85" x2="240" y2="85"/><text x="140" y="76" class="m">1 read</text><rect class="y" x="240" y="60" width="150" height="50"/><text x="256" y="90" class="ty">Cache (hit?)</text><line class="ln" x1="390" y1="85" x2="490" y2="85"/><text x="400" y="76" class="m">2 miss → DB</text><rect class="b" x="490" y="60" width="140" height="50"/><rect class="g" x="490" y="60" width="6" height="50"/><text x="510" y="90">Database</text><text x="200" y="150" class="m">3 write result into cache with a TTL</text></svg></div>

## Amazon DynamoDB
A serverless **key-value and document** database with single-digit-millisecond latency at any scale. Tables have a **partition key** (and optional sort key); items can be up to **400 KB**.
- **Capacity modes**: **on-demand** (pay per request, no planning — unpredictable or new workloads) or **provisioned** (set read/write capacity units, optionally with auto scaling and reserved capacity — steady, predictable traffic, cheaper at high utilization).
- **DAX (DynamoDB Accelerator)**: in-memory cache in front of DynamoDB for **microsecond** reads, no application rewrite beyond using the DAX client.
- **Global tables**: multi-Region, multi-active replication — users write in their nearest Region.
- **DynamoDB Streams**: ordered change log of item changes, to trigger Lambda.
- **TTL**: expired items are deleted automatically within a few days, **without consuming write throughput** — free cleanup of sessions or old events.
- **Point-in-time recovery**: restore to any second in the last **35 days**.
- Fine-grained access with IAM conditions on keys; gateway VPC endpoint for private access.

## Amazon ElastiCache
Managed in-memory caches: **Valkey / Redis OSS** (replication, Multi-AZ failover, persistence, rich data structures like sorted sets for leaderboards, pub/sub) and **Memcached** (simple, multithreaded, no replication or persistence). Uses:
- **Caching** database query results to cut latency and database load.
- **Session store** so web servers become stateless.

| | ElastiCache Valkey / Redis OSS | ElastiCache Memcached | DAX |
|---|---|---|---|
| Sits in front of | any database or app | any database or app | **DynamoDB only** |
| Replication and failover | yes, Multi-AZ | no | yes: a primary node and read replicas |
| Data kept after a restart | persistence available | no | not needed: DynamoDB holds the data |
| Data types | rich: sorted sets, pub/sub… | simple key-value | DynamoDB items |
| Code changes | you write the caching logic | you write the caching logic | use the DAX client; same DynamoDB calls |
| Pick it when | sessions, leaderboards, an HA cache | the simplest cache | microsecond DynamoDB reads |
Strategies: **lazy loading / cache-aside** (fill on a miss; data can be stale — use a TTL) and **write-through** (update the cache on every write; fresh data, more writes).

Security: Valkey/Redis OSS support an **AUTH token** (a password on top of security groups) and **IAM authentication**, plus encryption in transit.

### DynamoDB and S3
- **Export to S3**: any point in the PITR window (PITR must be enabled); exports **don't consume read capacity** — ideal for analytics with Athena.
- **Import from S3** (CSV, DynamoDB JSON, Ion) creates a **new table** and **doesn't consume write capacity**.

## Other purpose-built databases
| Need | Service |
|---|---|
| MongoDB-compatible document DB | **Amazon DocumentDB** |
| Apache Cassandra-compatible wide-column | **Amazon Keyspaces** |
| Graph relationships (social networks, fraud, recommendations) | **Amazon Neptune** |
| Data warehouse, columnar analytics with SQL | **Amazon Redshift** |
| Search and log analytics | **Amazon OpenSearch Service** |
| Relational, transactions, joins | **RDS / Aurora** |
| Time-series data (IoT sensors, metrics) | **Amazon Timestream** |


## Relational or DynamoDB?
Choose **DynamoDB** for known access patterns by key, massive scale, serverless operation and spiky traffic. Choose **RDS/Aurora** for complex queries, joins, and existing SQL applications. Read-heavy and repeated queries on either → add a cache (DAX for DynamoDB, ElastiCache for RDS).

## Exam traps
- Microsecond reads on DynamoDB without changing the data model → DAX (not ElastiCache).
- Session state for an Auto Scaling web tier → ElastiCache or DynamoDB, not the instance's memory.
- Caching needs replication/failover or sorted sets → Valkey/Redis OSS, not Memcached.
- Delete old items for free → DynamoDB TTL.
- Users in several Regions writing locally → DynamoDB global tables.

## Recap
- DynamoDB: key-value, on-demand vs provisioned, DAX, global tables, Streams, TTL, PITR (35 days), items up to 400 KB.
- ElastiCache: Valkey/Redis OSS (HA, persistence) vs Memcached (simple); cache-aside vs write-through.
- Match the data model: documents, graph, wide-column, warehouse, search each have a service.
