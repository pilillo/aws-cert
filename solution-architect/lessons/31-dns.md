# DNS with Route 53: hosted zones, records, health checks and hybrid DNS

**Why it matters:** the routing policies (in the high-availability lesson) only make sense once you know how DNS records, hosted zones and TTLs behave — and hybrid DNS between AWS and a data center is a common scenario.

<div class="dia"><svg viewBox="0 0 640 200" role="img" aria-label="Hybrid DNS with Route 53 Resolver: on-premises DNS forwards queries for AWS names to an inbound endpoint in the VPC; the VPC forwards queries for on-premises names through an outbound endpoint to the on-premises DNS server. Both travel over VPN or Direct Connect."><rect class="b" x="10" y="60" width="170" height="80"/><text x="24" y="90">On-premises</text><text x="24" y="114" class="m">DNS server</text><rect class="o" x="300" y="20" width="330" height="160"/><text x="312" y="42">VPC</text><rect class="y" x="320" y="58" width="160" height="36"/><text x="332" y="81" class="ty">Inbound endpoint</text><rect class="y" x="320" y="120" width="160" height="36"/><text x="332" y="143" class="ty">Outbound endpoint</text><rect class="b" x="505" y="80" width="115" height="50"/><text x="517" y="110">Resolver</text><line class="ln" x1="180" y1="80" x2="320" y2="76"/><line class="ln" x1="320" y1="138" x2="180" y2="120"/><text x="196" y="68" class="m">AWS names →</text><text x="190" y="160" class="m">← on-prem names</text><line class="ln" x1="480" y1="76" x2="505" y2="96"/><line class="ln" x1="480" y1="138" x2="505" y2="116"/></svg></div>

## DNS basics you need
- A **domain registrar** sells you a domain name; a **DNS service** answers queries for it. Route 53 can be both, but you can register a domain elsewhere and still host its DNS in Route 53 by pointing the registrar's name-server records to the Route 53 hosted zone.
- A **hosted zone** is the container of records for a domain. A **public hosted zone** answers internet queries; a **private hosted zone** answers queries only **from within the VPCs you associate with it** (e.g. `db.internal.example.com`).
- Common **record types**: `A` (name → IPv4), `AAAA` (name → IPv6), `CNAME` (name → another name), `NS` (name servers), `MX` (mail).
- **TTL** (time to live, in seconds) says how long resolvers may cache an answer. A high TTL means fewer queries but slower propagation of changes; lower the TTL before a planned migration. (Alias records use the TTL of the target AWS resource.)

## CNAME vs alias
- **CNAME** points a name to any other DNS name, but **not at the zone apex** (`example.com` itself).
- **Alias** is a Route 53 extension that points to AWS resources — load balancers, CloudFront, API Gateway, S3 website endpoints, other records in the zone — and **works at the zone apex**. You can't alias to an EC2 instance's DNS name.

## Health checks
Route 53 health checks feed the failover, latency, weighted and other policies:
- **Endpoint** health checks probe an IP or domain over HTTP, HTTPS or TCP from locations around the world.
- How endpoint checks decide: health checkers in several locations probe every **30 seconds (or 10 seconds, at extra cost)**; an HTTP(S) check passes only if the endpoint answers with a **2xx or 3xx** status, and the endpoint is healthy when **more than 18%** of checkers report it healthy.
- **Calculated** health checks combine the results of other health checks (healthy if, say, at least 2 of 3 child checks pass).
- **CloudWatch alarm** health checks follow an alarm's state — the way to health-check **private resources**, which Route 53's checkers can't reach directly.

## Hybrid DNS: Route 53 Resolver endpoints
Instances in a VPC use the Route 53 Resolver automatically. To connect DNS with a data center (over VPN or Direct Connect):
- **Inbound endpoint**: on-premises DNS servers forward queries for AWS-hosted names (like private hosted zones) **into** the VPC.
- **Outbound endpoint** + **forwarding rules**: queries from the VPC for on-premises domains are forwarded **out** to the on-premises DNS servers.

## Exam traps
- `example.com` → ALB: alias record, not CNAME.
- Private names only resolvable inside the VPC → private hosted zone associated with that VPC.
- On-premises servers must resolve private AWS names → Resolver **inbound** endpoint; AWS resources must resolve on-premises names → **outbound** endpoint with a forwarding rule.
- Health-checking a private resource → health check on a CloudWatch alarm.

## Recap
- Registrar ≠ DNS service; hosted zones are public or private (per VPC).
- TTL controls caching; alias works at the apex and targets AWS resources.
- Health checks: endpoint, calculated, CloudWatch alarm. Resolver inbound/outbound endpoints for hybrid DNS.
