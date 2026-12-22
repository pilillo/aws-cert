# Choosing a connectivity option: peering, Transit Gateway, PrivateLink, VPN, Direct Connect

**Why it matters:** multi-VPC and hybrid questions usually offer four services that all "connect networks". Each fits a different requirement; the words in the question tell you which.

<div class="dia"><svg viewBox="0 0 640 240" role="img" aria-label="Left: four VPCs connected by VPC peering need six separate links and traffic can't pass through one VPC to another. Right: four networks — three VPCs and an on-premises data center over VPN or Direct Connect — each attach once to a Transit Gateway hub, which routes between all of them."><text x="20" y="24">Peering: 4 VPCs = 6 links, no transit</text><rect class="b" x="30" y="50" width="70" height="30"/><text x="40" y="70">VPC A</text><rect class="b" x="200" y="50" width="70" height="30"/><text x="210" y="70">VPC B</text><rect class="b" x="30" y="170" width="70" height="30"/><text x="40" y="190">VPC C</text><rect class="b" x="200" y="170" width="70" height="30"/><text x="210" y="190">VPC D</text><line class="ln" x1="100" y1="65" x2="200" y2="65"/><line class="ln" x1="100" y1="185" x2="200" y2="185"/><line class="ln" x1="65" y1="80" x2="65" y2="170"/><line class="ln" x1="235" y1="80" x2="235" y2="170"/><line class="ln" x1="100" y1="80" x2="200" y2="170"/><line class="ln" x1="200" y1="80" x2="100" y2="170"/><line class="ln" x1="315" y1="20" x2="315" y2="225"/><text x="340" y="24">Transit Gateway: attach once</text><rect class="b" x="340" y="50" width="70" height="30"/><text x="350" y="70">VPC A</text><rect class="b" x="550" y="50" width="70" height="30"/><text x="560" y="70">VPC B</text><rect class="b" x="340" y="170" width="70" height="30"/><text x="350" y="190">VPC C</text><rect class="b" x="520" y="170" width="110" height="30"/><text x="530" y="190">On-premises</text><rect class="y" x="410" y="105" width="140" height="40"/><text x="422" y="130" class="ty">Transit Gateway</text><line class="ln" x1="375" y1="80" x2="440" y2="105"/><line class="ln" x1="585" y1="80" x2="520" y2="105"/><line class="ln" x1="375" y1="170" x2="440" y2="145"/><line class="ln" x1="575" y1="170" x2="520" y2="145"/><text x="530" y="222" class="m">via VPN / DX</text></svg></div>

## Start from the requirement
| The question says… | Choose | What it actually is | Why not the usual distractor |
|---|---|---|---|
| Two or three VPCs, simple, lowest cost | **VPC peering** | A direct private link between exactly two VPCs; traffic goes straight from one to the other | Transit Gateway adds attachment-hour and processing charges |
| Many VPCs and on-premises, transitive routing, central control | **Transit Gateway** | A regional router you attach every VPC and VPN/DX to once; its route tables decide who reaches whom | Peering isn't transitive and becomes a mesh |
| One service consumed by many VPCs, overlapping CIDRs, one-way access | **PrivateLink** (NLB + endpoint service) | Not a network link at all: consumers get a private IP in their own subnet that leads to *one* service | Peering and Transit Gateway can't route between overlapping CIDRs, and they open whole networks |
| Data center, encrypted, ready in hours, modest bandwidth | **Site-to-Site VPN** | An IPsec-encrypted tunnel across the internet, between your router and AWS | Direct Connect takes weeks to provision |
| Consistent bandwidth and latency, large volumes | **Direct Connect** (+ VPN for encryption or backup) | A dedicated physical line from your router to AWS, not shared with internet traffic | A VPN's speed and latency depend on the internet |
| One Direct Connect connection to VPCs in several Regions | **Direct Connect gateway** | A global routing object that connects one DX's virtual interface to VPCs in many Regions | Not one DX per Region |
| Branch offices talking to each other through AWS | **VPN CloudHub** | Several Site-to-Site VPNs on the same virtual private gateway, which then route between the offices | Peering and PrivateLink connect VPCs, not offices |
| Individual laptops | **Client VPN** | A VPN app on each user's device | Site-to-Site VPN connects networks, not users |
| Other accounts launching into a central VPC | **RAM** subnet sharing | Resource Access Manager: the networking account shares its subnets, and other accounts launch instances into them | Peering gives each account its own VPC to manage |

## Where a VPN ends on the AWS side
- A **virtual private gateway** is the VPN endpoint on the Amazon side that can be attached to a **single VPC**.
- A **Transit Gateway** is a transit hub to interconnect multiple VPCs and on-premises networks, and can also be the VPN endpoint. Pick it as soon as several VPCs (today or planned) need the data center.
- **Bandwidth:** a standard VPN tunnel carries up to 1.25 Gbps. A *Large Bandwidth Tunnel* supports up to 5 Gbps and is available for VPN connections attached to a Transit Gateway or Cloud WAN. To go further, aggregate several tunnels with **ECMP** (equal-cost multi-path) on a Transit Gateway; to use ECMP, the VPN connection must be configured for **dynamic routing (BGP)**. ECMP is not supported on VPN connections that use static routing.

## Direct Connect: which virtual interface?
A Direct Connect connection is a physical link; traffic runs over **virtual interfaces (VIFs)**:
| VIF | Reaches |
|---|---|
| **Private VIF** | a VPC using private IP addresses (through a virtual private gateway or a Direct Connect gateway) |
| **Public VIF** | all AWS public services (for example S3 public endpoints) using public IP addresses |
| **Transit VIF** | one or more Transit Gateways associated with Direct Connect gateways |

A **Direct Connect gateway** is a globally available resource: associate it with virtual private gateways or with a Transit Gateway (when you have multiple VPCs in the same Region) to reach VPCs in any Region except the China Regions. It doesn't let two associated virtual private gateways send traffic to each other — it's for on-premises ↔ VPC traffic, not VPC ↔ VPC.

## Why peering stops scaling
- **Not transitive**: A↔B and A↔C doesn't give B↔C.
- **No edge-to-edge routing**: VPC B can't use VPC A's internet gateway, NAT gateway, VPN, Direct Connect or gateway endpoint.
- **Routes on both sides**: each VPC owner must add a route to the other VPC's range.
- **A full mesh grows fast**: n VPCs need n × (n − 1) / 2 connections — 10 VPCs need 45 — and each VPC is limited to 50 active peering connections by default (adjustable up to 125).

**Transit Gateway segmentation:** each attachment is associated with exactly one Transit Gateway route table. Put production and development attachments on separate route tables so they can't reach each other while both reach shared services and on-premises.

## Exam traps
- VPC B must reach on-premises through VPC A's VPN or DX → not possible with peering; attach both VPCs to a Transit Gateway.
- More VPN bandwidth with ECMP → Transit Gateway + BGP; static routes rule ECMP out.
- On-premises must reach S3 over Direct Connect without the internet → **public** VIF (a private VIF only reaches VPCs).
- Prod and dev must not talk but both need shared services → separate Transit Gateway route tables.
- One VPC and one VPN today, 15 VPCs next year → terminate the VPN on a Transit Gateway, not on a virtual private gateway per VPC.

## Recap
- Peering for a few VPCs; Transit Gateway for many plus on-premises; PrivateLink for one service with overlapping CIDRs.
- VPN = encrypted and quick (1.25 Gbps per standard tunnel, ECMP on TGW with BGP); Direct Connect = consistent, with private, public or transit VIFs.
- Direct Connect gateway reaches VPCs in many Regions; Transit Gateway route tables segment traffic.
