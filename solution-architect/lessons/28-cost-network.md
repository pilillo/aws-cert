# Cost-optimized networks and databases: data transfer, NAT, endpoints, DX

**Why it matters:** Tasks 4.3 and 4.4 cover database and network costs — especially the hidden costs of data transfer and NAT gateways.

<div class="dia"><svg viewBox="0 0 640 200" role="img" aria-label="Where data transfer costs arise: data between AZs, between Regions and out to the internet is charged; traffic to S3 through a NAT gateway pays NAT processing while a gateway endpoint has no additional charge."><rect class="b" x="10" y="20" width="170" height="40"/><text x="22" y="45">Same AZ, private IP</text><text x="190" y="45" class="m">cheapest path</text><rect class="b" x="10" y="70" width="170" height="40"/><text x="22" y="95">AZ ↔ AZ</text><text x="190" y="95" class="m">charged both ways</text><rect class="b" x="10" y="120" width="170" height="40"/><text x="22" y="145">Region ↔ Region / out</text><text x="190" y="145" class="m">charged</text><rect class="b" x="380" y="40" width="250" height="40"/><rect class="r" x="380" y="40" width="6" height="40"/><text x="394" y="65">S3 via NAT: NAT fees</text><rect class="b" x="380" y="110" width="250" height="40"/><rect class="g" x="380" y="110" width="6" height="40"/><text x="394" y="135">S3 via endpoint: no extra</text></svg></div>

## Where network money goes
- **Data transfer**: data **out** to the internet and **between Regions** is charged, and EC2 traffic **across Availability Zones** in the same Region is charged **in each direction**. Keep chatty components in the same AZ when the design allows, and use private IPs.
- **NAT gateways**: billed **per hour** and **per GB processed**. Large flows through NAT (for example to S3 or DynamoDB) are an expensive mistake.
- **Load balancers, public IPv4 addresses, VPN connections, Direct Connect ports** all have hourly components. Every public IPv4 address, **in use or idle** (including an unattached Elastic IP), is charged per hour. Release idle Elastic IPs and keep instances private behind load balancers or NAT.

## Cutting NAT and transfer costs
- **Gateway VPC endpoints** for **S3 and DynamoDB** have **no additional charge** and remove NAT processing for that traffic.
- **Interface endpoints** are billed for each hour in each AZ plus per GB processed, but can still be cheaper than NAT for heavy traffic to one service.
- **One NAT gateway per AZ** costs more hours but avoids cross-AZ data charges and a single point of failure; **one shared NAT gateway** is cheapest for low-traffic, non-critical environments (e.g. dev).
- **CloudFront** reduces origin data transfer and is often cheaper per GB to the internet than serving directly from EC2 or S3.
- Prefer **same-Region** replication unless DR or compliance needs another Region.

## Hybrid connectivity by cost and need
| Need | Choice |
|---|---|
| Quick, low volume, encrypted | **Site-to-Site VPN** (add more tunnels/connections to scale) |
| Large steady volumes, consistent performance | **Direct Connect** — pay port hours plus data transfer out; choose the port speed to fit |
| Occasional bulk data | offline transfer or DataSync over existing links |
| Many VPCs | **Transit Gateway** (charged per attachment-hour and for the traffic it processes) vs **VPC peering** (you pay for data that crosses AZs) |

For two or three VPCs with heavy traffic, peering avoids Transit Gateway's attachment and processing charges; for many VPCs, Transit Gateway's simplicity wins.

## Throttling as a cost and protection control
**API Gateway throttling and usage plans**, SQS buffering, and WAF rate-based rules keep traffic spikes and abusive clients from scaling backends (and bills) without limit.

## Cost-optimized databases
- **DynamoDB**: **on-demand** for unpredictable traffic; **provisioned + auto scaling** (and reserved capacity) for steady traffic; **TTL** deletes old items without consuming write capacity.
- **Aurora Serverless v2** for intermittent workloads; **RDS reserved instances** (and Database Savings Plans) for steady ones.
- **Read replicas and caching** (ElastiCache, DAX) can be cheaper than scaling the primary up.
- **Snapshot and backup retention**: keep what compliance requires, not more; automated backup retention is up to 35 days, so long-term retention uses manual snapshots or AWS Backup with cold storage.
- **Columnar/time-series formats**: Redshift and Parquet on S3 for analytics instead of large relational instances.
- **Migration**: moving from commercial engines (Oracle, SQL Server) to Aurora PostgreSQL/MySQL with SCT + DMS removes license costs.

## Exam traps
- Private instances pull terabytes from S3 through NAT → add an S3 gateway endpoint.
- High, steady data volume to on-premises with consistent performance → Direct Connect rather than VPN over the internet.
- A dev VPC with three NAT gateways → one shared NAT gateway is acceptable there.
- Spiky DynamoDB traffic with idle periods → on-demand capacity.
- Many idle Elastic IPs or a public IP on every backend instance → release them; put instances in private subnets.

## Recap
- Data out, cross-Region and cross-AZ traffic cost money; keep traffic private and local where possible.
- Gateway endpoints are free for S3/DynamoDB; NAT bills hours and GB.
- Direct Connect for large steady volumes, VPN for quick/low volume; peering vs Transit Gateway by scale.
