# VPC basics: subnets, route tables, internet and NAT gateways

**Why it matters:** nearly every architecture question has a VPC in it. You must be able to read a design and say which instances can reach the internet and which can't.

<div class="dia"><svg viewBox="0 0 640 250" role="img" aria-label="A VPC with a public subnet and a private subnet. The internet gateway is attached to the VPC. The public subnet's route table sends 0.0.0.0/0 to the internet gateway and holds the web server and the NAT gateway. The private subnet's route table sends 0.0.0.0/0 to the NAT gateway, so the app server can reach out but can't be reached from the internet."><rect class="y" x="250" y="8" width="140" height="34"/><text x="262" y="30" class="ty">Internet gateway</text><line class="ln" x1="320" y1="42" x2="320" y2="62"/><rect class="o" x="10" y="62" width="620" height="180"/><text x="22" y="84">VPC 10.0.0.0/16</text><rect class="b" x="30" y="96" width="270" height="130"/><rect class="g" x="30" y="96" width="6" height="130"/><text x="46" y="118">Public subnet 10.0.1.0/24</text><rect class="b" x="50" y="136" width="90" height="34"/><text x="62" y="158">web EC2</text><rect class="y" x="170" y="136" width="110" height="34"/><text x="186" y="158" class="ty">NAT gateway</text><text x="46" y="208" class="m">route 0.0.0.0/0 → IGW</text><rect class="b" x="340" y="96" width="270" height="130"/><text x="356" y="118">Private subnet 10.0.2.0/24</text><rect class="b" x="480" y="136" width="110" height="34"/><text x="494" y="158">app EC2</text><text x="356" y="208" class="m">route 0.0.0.0/0 → NAT gateway</text><line class="ln" x1="480" y1="153" x2="280" y2="153"/></svg></div>

## VPC and subnets
A **VPC** is your private network in a Region, defined by a CIDR block such as `10.0.0.0/16`. You divide it into **subnets**; each subnet lives in **exactly one AZ**. Subnet sizes go from `/28` to `/16`, and AWS reserves **the first four IP addresses and the last IP address** of every subnet — a `/24` gives you 251 usable addresses, not 256.

**Sizing exercise:** a subnet must hold 29 instances. A `/27` has 32 addresses minus 5 reserved = 27, which is too few; a `/26` has 64 − 5 = 59, which fits. If a subnet runs out of IPv4 addresses (even in a dual-stack VPC, where instances still need an IPv4 address), you can associate an **additional IPv4 CIDR block** with the VPC and create new subnets from it.

## Public vs private is about routing
Every subnet is associated with a **route table**. A subnet is **public** when its route table has a route `0.0.0.0/0 → internet gateway (IGW)`. Instances there also need a public IP (or Elastic IP) to be reached from the internet.

A **private** subnet has no route to the IGW. Typical layout (the **multi-tier** pattern): load balancer in public subnets, application servers and databases in private subnets, all repeated in two or three AZs.

## Outbound only: NAT gateway
Instances in private subnets often need to download patches but must not be reachable from the internet. A **NAT gateway** sits in a **public** subnet; the private subnet's route table sends `0.0.0.0/0` to it. Connections can start *from* the private instance outward, never inward.

- A NAT gateway is **managed and redundant inside one AZ**, but it is a zonal resource. If the AZ hosting it fails, private subnets in other AZs that route through it lose internet access. For high availability, create **one NAT gateway per AZ** and route each private subnet to the one in its own AZ.
- **Newer option:** a **regional NAT gateway** automatically expands across the AZs where you have workloads, needs no public subnet, and uses one NAT gateway ID for every AZ. The exam outline was written around the classic **zonal** NAT gateway (it contrasts one shared NAT gateway with one NAT gateway per AZ), so know both.
- A **NAT instance** is an EC2 instance you manage yourself (patching, scaling, failover, disabling source/destination check). It's the legacy option; it can be cheaper for tiny workloads but you own its availability.
- For IPv6, the outbound-only equivalent is the **egress-only internet gateway**.

## Other gateways you'll meet
- **Virtual private gateway**: the AWS end of a Site-to-Site VPN or Direct Connect into one VPC.
- **Transit Gateway**: a hub connecting many VPCs and on-premises networks (performance-and-edge lesson).
- **VPC endpoints**: private access to AWS services without IGW or NAT (next lesson).

## Settings to know
| Item | Value |
|---|---|
| Subnet size | `/28` to `/16` |
| Reserved per subnet | first four and the last IP address |
| Subnet spans | one AZ |
| NAT gateway placement | public subnet; one per AZ for HA |

## Exam traps
- "Public subnet" means a route to an IGW — not a special checkbox.
- The NAT gateway goes in the **public** subnet; the route pointing to it is in the **private** subnet's route table.
- One shared NAT gateway is cheaper but is a single point of failure for the other AZs.
- A NAT gateway doesn't allow inbound connections from the internet; for that you need a load balancer or public IP in a public subnet.

## Recap
- Subnets are zonal; route tables decide public vs private.
- NAT gateway = outbound internet for private subnets, placed in a public subnet, one per AZ for resilience.
- Repeat every tier in at least two AZs.
