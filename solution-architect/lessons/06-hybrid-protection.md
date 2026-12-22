# Connecting securely and blocking attacks: VPN, Direct Connect, WAF, Shield

**Why it matters:** questions mix "connect the data center" and "protect the website" requirements. Each has one service that fits best.

<div class="dia"><svg viewBox="0 0 640 200" role="img" aria-label="On-premises data center connected to AWS by two paths: a Site-to-Site VPN with two encrypted tunnels over the internet, and a private Direct Connect link. Internet users reach an application through Shield and WAF at the edge."><rect class="b" x="10" y="60" width="130" height="70"/><text x="22" y="90">On-premises</text><text x="22" y="110" class="m">data center</text><line class="ln" x1="140" y1="80" x2="380" y2="80"/><text x="160" y="72" class="m">VPN: 2 IPsec tunnels</text><line class="ln" x1="140" y1="115" x2="380" y2="115"/><text x="160" y="135" class="m">Direct Connect: private line</text><rect class="o" x="380" y="40" width="250" height="120"/><text x="392" y="62">AWS</text><rect class="y" x="400" y="80" width="210" height="34"/><text x="412" y="102" class="ty">Shield + WAF → your app</text></svg></div>

## Site-to-Site VPN
An **AWS Site-to-Site VPN** connection is an **encrypted IPsec** link over the internet between your **customer gateway** (your router) and a **virtual private gateway** or **Transit Gateway**. Each connection has **two tunnels** for redundancy. It's quick to set up (hours) and cheap, but performance depends on the internet. **AWS Client VPN** is the different service for individual laptops connecting to a VPC.

Setting up a VPN to a virtual private gateway: give AWS the customer gateway's public IP, then **enable route propagation** in the subnets' route tables (or add static routes) so VPC traffic for on-premises networks goes to the VPN. Remember that security groups must also allow the on-premises traffic (including ICMP if you want to ping).

## AWS Direct Connect (DX)
**Direct Connect** is a **private, dedicated network connection** from your premises (via a DX location) to AWS. It gives consistent latency and bandwidth (it doesn't cross the public internet), but takes weeks to provision. You pay port hours and data transfer out.
- Traffic on DX is **not encrypted by default**. For encryption, run a **VPN over DX** (or MACsec on supported dedicated connections).
- A single DX connection is a single point of failure. For resilience use **two connections at different DX locations**, or a **VPN as a backup** path for a DX.
- **Private virtual interface** → your VPCs; **public virtual interface** → AWS public endpoints like S3; **transit virtual interface** → a Transit Gateway.

### VPN vs Direct Connect vs Client VPN, side by side
The three names sound alike but are very different things:

| | Site-to-Site VPN | Direct Connect | Client VPN |
|---|---|---|---|
| **What it physically is** | An encrypted tunnel *across the public internet*, over the internet line you already have | A **dedicated cable** (fiber) from your router to AWS at a Direct Connect location, directly or through a partner; no internet in the path | A VPN app on each **person's device** that connects them to AWS |
| **Connects** | A whole network (data center, office) to AWS | A whole network to AWS | One user at a time |
| **On your side** | A customer gateway device: a router or software with a public IP | A circuit to a DX location; a router that speaks BGP, single-mode fiber at 1, 10, 100 or 400 Gbps for a dedicated port | An OpenVPN-based client on the laptop |
| **Time to set up** | Hours: it's all configuration | Usually weeks: a physical circuit has to be ordered and installed | Hours |
| **Bandwidth and latency** | Up to 1.25 Gbps per standard tunnel; latency varies with the internet | The speed of the port; consistent latency, because nobody else's internet traffic shares it | Per user |
| **Encrypted?** | Always (IPsec) | **No** by default: add a VPN over DX or MACsec | Always |
| **Cost shape** | Low: per connection-hour plus data transfer | Higher fixed cost: port hours (plus the circuit from a provider) and data transfer out | Per hour for each subnet association and each active connection |
| **Typical pick** | Start quickly, modest traffic, backup for DX | Large steady volumes, predictable performance, "must not cross the internet" | Remote employees |

Rule of thumb: **VPN = fast and encrypted, but internet quality. DX = private and predictable, but slow to get and not encrypted on its own.** Many companies run both: DX for the traffic, VPN as the backup path.

### More hybrid options
- **Dedicated connections** are physical ports ordered from AWS; **hosted connections** are provided through an AWS Direct Connect Partner, often at smaller speeds.
- A **Direct Connect gateway** lets one DX connection reach VPCs in **multiple Regions**, through virtual private gateways or a Transit Gateway.
- **VPN CloudHub** connects several branch offices to each other through their Site-to-Site VPNs to the same virtual private gateway (hub-and-spoke over the internet).
- **Traffic Mirroring** copies network traffic from elastic network interfaces to security or monitoring appliances for content inspection and threat monitoring.

## AWS WAF: layer-7 filtering
**AWS WAF** is a web application firewall in front of **CloudFront, ALB, API Gateway, AppSync and Cognito user pools**. Web ACLs contain rules that inspect HTTP requests: block **SQL injection** and **cross-site scripting**, match IPs or countries (**geo-match**), and **rate-based rules** that block an IP sending too many requests. AWS **Managed Rules** give ready-made rule sets.

WAF can't be attached to a Network Load Balancer. If a design needs **fixed IP addresses and WAF**, put **Global Accelerator** (static IPs) in front of an **ALB** that has the WAF web ACL.

## AWS Shield: DDoS protection
- **Shield Standard**: automatic, **no extra cost**, protects every customer against common network and transport-layer (L3/L4) DDoS attacks.
- **Shield Advanced**: paid; enhanced protection for EC2, ELB, CloudFront, Global Accelerator and Route 53, access to the **Shield Response Team**, and **cost protection** against scaling charges caused by an attack.

## Other protective services
- **AWS Network Firewall**: managed stateful firewall and intrusion prevention for traffic in and out of a **VPC** (all protocols, not only HTTP).
- **AWS Firewall Manager**: central management of WAF rules, Shield Advanced, security groups and Network Firewall across all accounts of an Organization.
- **Amazon GuardDuty**: threat detection that analyses CloudTrail, VPC Flow Logs and DNS logs with machine learning (compromised instances, crypto-mining, unusual API calls). Detects; doesn't block.
- **Amazon Inspector**: scans EC2, container images and Lambda for software **vulnerabilities**.

### Which one stops what
| Service | Sits where | Looks at | Blocks, or only reports? | Question words |
|---|---|---|---|---|
| Security group | each network interface | port, protocol, source (allow only) | blocks | "only the web tier may reach the DB" |
| Network ACL | subnet edge | port, protocol, IP (allow and deny) | blocks | "deny this IP range" |
| AWS WAF | CloudFront, ALB, API Gateway… | HTTP requests: URLs, headers, body | blocks | SQL injection, XSS, rate limit, countries |
| Shield | AWS edge and load balancers | traffic floods (DDoS) | absorbs attacks | DDoS, response team, cost protection |
| Network Firewall | in the VPC's traffic path | all traffic in or out of the VPC, any protocol | blocks | intrusion prevention for a whole VPC |
| GuardDuty | reads logs, not in the path | CloudTrail, Flow Logs, DNS logs | **only reports** | "detect" compromised instances or unusual API calls |
| Inspector | scans resources | installed software | **only reports** | "vulnerabilities", CVEs |
| Firewall Manager | management layer over all accounts | your rules, not traffic | applies others' rules | "every account in the Organization" |

## Exam traps
- Needs encryption over Direct Connect → add a VPN over DX (or MACsec); DX alone is private, not encrypted.
- Fast, cheap, encrypted hybrid connection → Site-to-Site VPN. Consistent high bandwidth → DX.
- SQL injection / XSS / rate limiting → WAF. Large DDoS with response team and cost protection → Shield Advanced.
- WAF does not attach to a Network Load Balancer or directly to an EC2 instance.

## Recap
- VPN: encrypted, internet, quick. DX: private, consistent, slow to set up, not encrypted by default.
- WAF filters HTTP requests; Shield absorbs DDoS; Network Firewall filters VPC traffic.
- GuardDuty detects threats; Inspector finds vulnerabilities.
