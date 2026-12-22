# Securing traffic in a VPC: security groups, NACLs and endpoints

**Why it matters:** "allow only the web tier to reach the database" and "reach S3 without the internet" are among the most common SAA-C03 scenarios.

<div class="dia"><svg viewBox="0 0 640 190" role="img" aria-label="A network ACL wraps the subnet boundary and is stateless; a security group wraps each instance and is stateful."><rect class="o" x="20" y="20" width="420" height="150"/><text x="32" y="42">Subnet — NACL: stateless, allow + deny, numbered rules</text><rect class="y" x="60" y="70" width="150" height="70"/><text x="72" y="96" class="ty">SG (stateful,</text><text x="72" y="116" class="ty">allow only)</text><rect class="y" x="250" y="70" width="150" height="70"/><text x="262" y="96" class="ty">SG on DB</text><text x="262" y="116" class="ty">src = web SG</text><text x="460" y="70" class="m">SG: instance level</text><text x="460" y="100" class="m">NACL: subnet level</text><text x="460" y="130" class="m">Deny an IP? → NACL</text></svg></div>

## Security groups (SG)
A security group is a virtual firewall on an **elastic network interface** (instance, RDS, Lambda in a VPC, load balancer...).
- **Allow rules only** — you can't write a deny.
- **Stateful**: if a request is allowed out, the response is allowed back in automatically (and vice versa).
- A rule's source can be **another security group**. "Database accepts 3306 only from the app servers" → DB SG inbound rule with source = app SG. It keeps working as instances scale in and out.
- By default: all inbound denied, all outbound allowed.

- In **VPC peering** in the same Region, a rule can reference a security group in the peer VPC (even in another account).

**Elastic network interfaces (ENIs)** are the virtual network cards that security groups attach to. An ENI lives in one AZ, keeps its private IPs, Elastic IPs and security groups when detached, and can be moved to another instance in the same AZ — a simple way to fail over a fixed private IP.

## Network ACLs (NACL)
A network ACL is a firewall at the **subnet boundary**.
- **Allow and deny rules**, evaluated **in order of rule number, lowest first**; the first match wins.
- **Stateless**: return traffic must be allowed explicitly, usually the **ephemeral port range** (1024–65535) for responses.
- The default NACL allows everything; a new custom NACL denies everything until you add rules.
- Use a NACL to **block a specific IP address or range** — something a security group can't do.

### Security group vs network ACL, side by side
| | Security group | Network ACL |
|---|---|---|
| Protects | one network interface (an instance, a database, a load balancer) | a whole subnet: everything inside it |
| Rules | allow only | allow **and** deny |
| Remembers connections? | yes (stateful): replies pass automatically | no (stateless): replies need their own rule |
| Order | all rules are combined into one set: no order | lowest rule number first, first match wins |
| Source can be | an IP range or **another security group** | IP ranges only |
| Use it for | "who may talk to this resource" — your everyday tool | a coarse extra layer, or blocking specific IPs |

## VPC endpoints: reaching AWS services privately
Without endpoints, a private instance reaches S3 through a NAT gateway and the public S3 endpoint. Endpoints keep traffic on the AWS network:
- **Gateway endpoint**: for **S3 and DynamoDB only**. It's a target in your route table. **No additional charge.** Works only for traffic from inside that VPC (not from on-premises over VPN).
- **Interface endpoint (AWS PrivateLink)**: an ENI with private IPs in your subnet, for most AWS services (and S3 too). Charged per hour and per GB. Reachable from on-premises over VPN/Direct Connect and from peered VPCs.
- **Endpoint policies** limit which resources can be used through the endpoint; S3 **bucket policies** can require `aws:SourceVpce` so the bucket only accepts requests through your endpoint.

| | Gateway endpoint | Interface endpoint |
|---|---|---|
| What it is | an entry in your route table, no IP address of its own | a network interface with a private IP in your subnet |
| Services | S3 and DynamoDB only | most AWS services (and S3) |
| Price | no additional charge | per hour and per GB |
| Reachable from on-premises or peered VPCs? | no | yes |
| Pick it when | private instances talk to S3/DynamoDB in the same VPC | any other service, or access from outside the VPC |

**PrivateLink** also lets *you* publish a service: put it behind a Network Load Balancer, create an endpoint service, and consumers in other VPCs/accounts connect with interface endpoints — no peering, no overlapping-CIDR problem, one-way access.

## Putting it together: classic three-tier rules
| Tier | Inbound rule |
|---|---|
| ALB SG | 443 from 0.0.0.0/0 |
| App SG | 8080 from ALB SG |
| DB SG | 5432 from App SG |

## Exam traps
- Security groups can't deny; NACLs can. Blocking one attacker IP → NACL (or AWS WAF for HTTP).
- NACLs are stateless: forgetting the outbound ephemeral ports breaks responses.
- Gateway endpoints: only S3 and DynamoDB, free, route-table based. Everything else: interface endpoints.
- "Private subnet, no NAT, must read S3" → gateway endpoint, not a NAT gateway.

## Recap
- SG: instance level, stateful, allow only, can reference other SGs.
- NACL: subnet level, stateless, ordered allow/deny.
- Endpoints keep AWS-service traffic private; gateway type is free for S3/DynamoDB.
