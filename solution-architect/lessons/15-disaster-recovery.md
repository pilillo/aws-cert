# Disaster recovery: RPO, RTO and the four strategies

**Why it matters:** "the business can tolerate X minutes of data loss and Y hours of downtime — which design is cheapest?" is a guaranteed question type.

<div class="dia"><svg viewBox="0 0 640 200" role="img" aria-label="Four DR strategies on a scale: backup and restore (cheapest, hours of RTO), pilot light, warm standby, and multi-site active-active (most expensive, near-zero RTO and RPO)."><line class="ln" x1="20" y1="150" x2="620" y2="150"/><rect class="b" x="20" y="60" width="130" height="70"/><rect class="g" x="20" y="60" width="6" height="70"/><text x="30" y="88">Backup &amp;</text><text x="30" y="108">restore</text><rect class="b" x="170" y="60" width="130" height="70"/><text x="180" y="98">Pilot light</text><rect class="b" x="320" y="60" width="130" height="70"/><text x="330" y="98">Warm standby</text><rect class="b" x="470" y="60" width="150" height="70"/><rect class="r" x="470" y="60" width="6" height="70"/><text x="480" y="88">Multi-site</text><text x="480" y="108">active-active</text><text x="20" y="175" class="m">cheaper, RPO/RTO hours</text><text x="430" y="175" class="m">costlier, RPO/RTO near zero</text></svg></div>

## Two numbers
- **RPO (recovery point objective)**: the maximum acceptable **data loss**, measured in time — "we can lose at most 5 minutes of orders".
- **RTO (recovery time objective)**: the maximum acceptable **downtime** — "we must be back within 1 hour".
Lower numbers cost more. The exam wants the **cheapest strategy that meets both**.

## The four strategies (from the AWS DR whitepaper)
1. **Backup and restore** — back up data (and infrastructure as code) to another Region; rebuild everything after a disaster. Lowest cost; RPO/RTO in **hours**.
2. **Pilot light** — the **data is live-replicated** to the DR Region (e.g. Aurora Global Database, S3 CRR), and core infrastructure is defined, but application servers are **switched off** (or not deployed) until needed. RPO/RTO in **tens of minutes**.
3. **Warm standby** — a **scaled-down but fully working** copy of the production stack runs in the DR Region and can take traffic immediately, then scales up. RPO/RTO in **minutes**.
4. **Multi-site active/active** — full production in two or more Regions serving traffic at the same time. RPO/RTO near **zero**; highest cost.

The difference between pilot light and warm standby: pilot light **can't serve requests** until you deploy/start servers; warm standby **can**, just at lower capacity.

## Building blocks for each Region-level copy
| Data | Cross-Region option |
|---|---|
| S3 | Cross-Region Replication (S3 RTC for a 15-minute replication SLA) |
| EBS / AMIs | copy snapshots and AMIs to the other Region (Data Lifecycle Manager, AWS Backup) |
| RDS | cross-Region read replica (promote on disaster), or snapshot copy |
| Aurora | **Aurora Global Database**: replicas in up to 10 secondary Regions, fast failover |
| DynamoDB | **Global tables**: multi-active replicas in several Regions |
| Everything | **AWS Backup** cross-Region / cross-account copy |

Traffic is moved with **Route 53 failover** routing or **Global Accelerator**. **AWS Elastic Disaster Recovery** continuously replicates servers (on-premises or EC2) to a low-cost staging area and launches them in minutes — a managed pilot-light-style option.

## Backups inside one Region
- **RDS automated backups**: daily snapshot + transaction logs → **point-in-time restore**. Retention **0 to 35 days** (0 disables them); default is **7 days** in the console and **1 day** via API/CLI.
- **DynamoDB point-in-time recovery**: up to **35 days** of recovery points, per-second granularity.
- **EBS snapshots** are **incremental** and stored in S3 behind the scenes.

## Exam traps
- RTO of hours and lowest cost → backup and restore. Minutes with a running scaled-down stack → warm standby.
- "Data replicated continuously but servers off" → pilot light.
- Read replicas aren't backups: a bad `DELETE` replicates to them. Use point-in-time restore.
- Test DR regularly and pre-raise service quotas in the DR Region.

## Recap
- RPO = data loss, RTO = downtime; pick the cheapest strategy meeting both.
- Backup/restore → pilot light → warm standby → active/active: cost up, RPO/RTO down.
- Cross-Region tools: S3 CRR, Aurora Global Database, DynamoDB global tables, AWS Backup, Route 53 failover.
