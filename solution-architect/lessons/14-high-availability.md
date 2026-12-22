# High availability: load balancers, Auto Scaling groups and Route 53

**Why it matters:** "remove the single point of failure" and "survive the loss of an AZ" are the core of Domain 2. The answer is usually the same trio: ELB + Auto Scaling across AZs + health checks.

<div class="dia"><svg viewBox="0 0 640 210" role="img" aria-label="Route 53 points to an Application Load Balancer spanning two AZs. An Auto Scaling group keeps instances in both AZs and replaces unhealthy ones. A Multi-AZ database has a primary in one AZ and a standby in the other."><rect class="y" x="250" y="10" width="140" height="34"/><text x="268" y="32" class="ty">Route 53</text><line class="ln" x1="320" y1="44" x2="320" y2="60"/><rect class="b" x="120" y="60" width="400" height="34"/><text x="230" y="82">Application Load Balancer</text><rect class="o" x="40" y="104" width="270" height="96"/><text x="52" y="122">AZ a</text><rect class="b" x="60" y="130" width="90" height="30"/><rect class="g" x="60" y="130" width="6" height="30"/><text x="72" y="150">EC2</text><rect class="b" x="170" y="130" width="120" height="30"/><text x="180" y="150">DB primary</text><rect class="o" x="330" y="104" width="270" height="96"/><text x="342" y="122">AZ b</text><rect class="b" x="350" y="130" width="90" height="30"/><rect class="g" x="350" y="130" width="6" height="30"/><text x="362" y="150">EC2</text><rect class="b" x="460" y="130" width="120" height="30"/><text x="470" y="150">DB standby</text><text x="60" y="186" class="m">Auto Scaling group spans both AZs</text></svg></div>

## Elastic Load Balancing
A load balancer spreads requests across healthy **targets** in several AZs and stops sending traffic to targets that fail **health checks**.
- **Application Load Balancer (ALB)** — layer 7 (HTTP/HTTPS/gRPC): routing by **path** (`/api/*`), **host name**, headers or query string; targets can be instances, IPs, Lambda functions or containers; integrates with WAF and Cognito.
- **Network Load Balancer (NLB)** — layer 4 (TCP/UDP/TLS): very high performance, millions of requests per second, and a **static IP per AZ** (optionally an Elastic IP). Use for non-HTTP protocols or when clients need fixed IPs.
- **Gateway Load Balancer (GWLB)** — sends traffic through fleets of **third-party virtual appliances** (firewalls, IDS) using GENEVE on port 6081.

| | ALB | NLB | GWLB |
|---|---|---|---|
| Layer | 7: understands HTTP | 4: sees only connections and ports | 3: passes whole packets to appliances |
| Protocols | HTTP, HTTPS, gRPC | TCP, UDP, TLS | IP traffic, using GENEVE on port 6081 |
| Can route by | path, host name, headers, query string | port only | — (sends everything through appliances) |
| Fixed IP addresses | no | yes, one per AZ (optionally Elastic IPs) | — |
| Backend sees the client IP | in the `X-Forwarded-For` header | can preserve it directly | — |
| AWS WAF | yes | no | — |
| Pick it when | web apps and microservices | non-HTTP, extreme performance, static IPs | inserting firewalls or IDS into traffic |

Session **stickiness** keeps a user on one target, but it fights scaling; storing sessions in **ElastiCache or DynamoDB** makes the web tier **stateless**, which is the better design.

### Load balancer details the exam likes
- An **ALB terminates the connection**, so backends see the load balancer's IP; the client's IP arrives in the **X-Forwarded-For** header (plus X-Forwarded-Proto and X-Forwarded-Port). An **NLB** can **preserve the client IP** for its targets.
- **Cross-zone load balancing** spreads traffic evenly across targets in all enabled AZs. It's **always on at the load balancer level for ALB** (can be turned off per target group) and **off by default for NLB and GWLB**.
- **Deregistration delay** (connection draining): when a target is removed, the load balancer stops sending it new requests and waits **300 seconds by default** for in-flight requests to finish.
- **Multiple TLS certificates**: an HTTPS listener can hold several certificates and picks the right one per hostname using **SNI (Server Name Indication)** — host several HTTPS sites behind one ALB or NLB.

## EC2 Auto Scaling
An **Auto Scaling group (ASG)** keeps between *min* and *max* instances running from a **launch template**, spread across the AZs (subnets) you choose.
- **Self-healing**: unhealthy instances are terminated and replaced. By default the ASG uses EC2 status checks; enable **ELB health checks** so an instance whose application fails the load balancer's check is replaced too. A **health check grace period** gives new instances time to boot.
- If an AZ fails, the ASG launches replacements in the remaining AZs.
- Scaling policies (target tracking, step, scheduled, predictive) are covered in the compute lesson.

## Amazon Route 53
Route 53 is AWS's DNS service. **Alias records** point a name at AWS resources (ALB, CloudFront, S3 website, API Gateway) and, unlike CNAME, work at the **zone apex** (`example.com`). Routing policies:

| Policy | Use |
|---|---|
| Simple | one resource |
| **Failover** | active-passive: primary, and secondary when the primary's health check fails |
| **Latency** | send users to the Region with the lowest latency |
| **Geolocation** | by user's continent/country (content rights, language, legal) |
| Geoproximity | by distance, with a bias to shift traffic |
| **Weighted** | split by percentage (canary releases, A/B) |
| Multivalue answer | up to several healthy records, client-side spreading |
| IP-based | by the client's IP range |

**Health checks** monitor endpoints (or CloudWatch alarms) so Route 53 stops answering with unhealthy records.

## Designing out single points of failure
- One EC2 instance → ASG across ≥ 2 AZs behind an ALB.
- One database instance → RDS Multi-AZ or Aurora with replicas.
- One NAT gateway → one per AZ.
- One Region → DR strategy (next lesson).
- Watch **service quotas**: a standby Region needs its quotas (e.g. EC2 instance limits) raised in advance, or failover will fail to scale.

**Workload visibility**: CloudWatch metrics and alarms show health against business targets (error rate, latency); **AWS X-Ray** traces requests across services to find which component causes latency or errors.

**Immutable infrastructure**: replace instances with new ones built from a fresh image instead of patching in place — CloudFormation and launch templates make the environment reproducible.

## Exam traps
- Instance passes EC2 status checks but the app is broken and never replaced → enable ELB health checks on the ASG.
- Need fixed IP addresses for a load balancer → NLB (or Global Accelerator in front of an ALB).
- `example.com` (apex) pointing to an ALB → Route 53 alias record, not CNAME.
- Active-passive across Regions → failover routing with health checks; lowest latency → latency routing.

## Recap
- ALB (L7, path/host routing), NLB (L4, static IPs, extreme performance), GWLB (appliances).
- ASG across AZs self-heals; use ELB health checks.
- Route 53 policies: failover, latency, geolocation, weighted, multivalue; alias at the apex.
