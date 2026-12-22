# Follow the packet: which route wins, return traffic and "can X reach Y?"

**Why it matters:** many SAA-C03 questions describe a network that doesn't work and ask why, or ask which path traffic takes. Walk the path hop by hop, in both directions, and the answer appears.

<div class="dia"><svg viewBox="0 0 640 300" role="img" aria-label="A request from an internet user enters through the internet gateway (step 1) to an Application Load Balancer in the public subnet, goes over the local route to the app server in a private subnet (step 2) and on to the database in a second private subnet (step 3). The app server's outbound internet traffic goes to the NAT gateway in the public subnet, and its traffic to S3 in the same Region goes to a gateway endpoint."><rect class="b" x="20" y="8" width="130" height="34"/><text x="32" y="30">Internet user</text><line class="ln" x1="150" y1="25" x2="250" y2="25"/><text x="194" y="18" class="m">1</text><rect class="y" x="250" y="8" width="140" height="34"/><text x="262" y="30" class="ty">Internet gateway</text><polyline class="ln" points="320,42 320,52 120,52 120,134"/><rect class="o" x="10" y="62" width="620" height="230"/><text x="140" y="84">VPC 10.0.0.0/16 · every route table: 10.0.0.0/16 → local</text><rect class="b" x="30" y="96" width="180" height="180"/><rect class="g" x="30" y="96" width="6" height="180"/><text x="46" y="118">Public subnet</text><rect class="b" x="50" y="134" width="140" height="34"/><text x="62" y="156">ALB · SG 443</text><rect class="y" x="50" y="196" width="140" height="34"/><text x="62" y="218" class="ty">NAT gateway</text><text x="46" y="262" class="m">0.0.0.0/0 → IGW</text><rect class="b" x="230" y="96" width="180" height="180"/><text x="246" y="118">Private: app</text><rect class="b" x="250" y="134" width="140" height="34"/><text x="262" y="156">App · SG 8080</text><text x="246" y="236" class="m">0.0.0.0/0 → NAT</text><text x="246" y="262" class="m">S3 prefix list → vpce</text><rect class="b" x="430" y="96" width="180" height="180"/><text x="446" y="118">Private: data</text><rect class="b" x="450" y="134" width="140" height="34"/><text x="462" y="156">DB · SG 5432</text><text x="446" y="262" class="m">local route only</text><line class="ln" x1="190" y1="151" x2="250" y2="151"/><text x="214" y="144" class="m">2</text><line class="ln" x1="390" y1="151" x2="450" y2="151"/><text x="414" y="144" class="m">3</text><line class="ln" x1="250" y1="162" x2="190" y2="210"/></svg></div>

## Which route wins: the most specific one
A packet can match several routes, because `0.0.0.0/0` matches every IPv4 address. AWS uses the most specific route that matches the traffic. This is known as the **longest prefix match**: a `/32` beats a `/24`, which beats a `/16`, which beats `/0`.

```
Destination      Target
10.0.0.0/16      local
10.1.0.0/16      pcx-0a1b   (peering to VPC B)
0.0.0.0/0        nat-0c2d
```
- To `10.0.3.7` → `local` (stays in the VPC).
- To `10.1.4.20` → the peering connection: `/16` is more specific than `/0`.
- To any other address → the NAT gateway.

Two more rules:
- If a **propagated** route (added automatically by VPN route propagation) has a destination identical to a **static** route, the static route takes priority.
- A **gateway endpoint** adds a route whose destination is a prefix list for the service (the S3 or DynamoDB address ranges of that Region) and whose target is the endpoint. Those ranges are more specific than `0.0.0.0/0`, so the endpoint route takes precedence for that service, and all other traffic keeps using the NAT gateway or IGW. Prefix lists are specific to a Region: traffic to S3 **in another Region** still goes out through the NAT gateway or IGW.

## A request, hop by hop
Follow a user opening the app in the picture:
1. **User → ALB.** The public subnet's route table has `0.0.0.0/0 → IGW`; the ALB's security group allows 443 from `0.0.0.0/0`; the public subnet's NACL allows inbound 443.
2. **ALB → app on 8080.** Same VPC, so the **local route** carries it. The app's security group allows 8080 *from the ALB's security group*; the app subnet's NACL allows inbound 8080 from the public subnets' CIDRs.
3. **App → database on 5432.** Local route again; the DB security group allows 5432 from the app security group.

## The return trip
Every request has a reply going the other way.
- **Security groups are stateful**: the reply to an allowed request is allowed automatically, whatever the rules say.
- **Network ACLs are stateless**: each subnet's NACL must *also* allow the reply as it leaves, usually to the **ephemeral ports** (1024–65535) of the caller. In the picture that means outbound ephemeral ports from the data subnet to the app subnet, from the app subnet to the public subnet, and from the public subnet to the internet.

A NACL that allows only the service port in both directions is the classic "connection opens but no response arrives" bug.

## Going out from a private subnet
- **To the internet** (patches, third-party APIs): private route table `0.0.0.0/0 → NAT gateway`; the NAT gateway sits in the public subnet, whose route table sends `0.0.0.0/0` to the IGW. Replies come back through the NAT gateway; nobody on the internet can start a connection inward.
- **To S3 or DynamoDB in the same Region**: the gateway endpoint route wins (above), no NAT needed.
- **Through a peered VPC: never.** If VPC A has an internet gateway, NAT device, VPN, Direct Connect connection or gateway endpoint, resources in a peered VPC B can't use them. This is called *edge-to-edge routing*, and VPC peering doesn't support it.

## The "can X reach Y?" checklist
| # | Ask | Typical miss |
|---|---|---|
| 1 | Is there a route from X's subnet toward Y? | No NAT route, no peering route |
| 2 | Is there a route **back** from Y's subnet to X? | Peering: each VPC owner must add a route to the other VPC's range |
| 3 | Does Y's security group allow the port from X (CIDR or SG)? | Source is the wrong SG or CIDR |
| 4 | Do both subnets' NACLs allow the request **and** the reply? | Ephemeral ports missing |
| 5 | For internet traffic: does the resource have a public IPv4 address, Elastic IP or IPv6 address (or a load balancer or NAT gateway in front)? | Instance in a public subnet without a public IP |

## Exam traps
- `0.0.0.0/0` is the **least** specific route: any more specific route (peering, endpoint, VPN) overrides it for its range.
- An instance in a public subnet with no public IPv4 address or Elastic IP can't reach or be reached from the internet, even with the IGW route.
- Connecting a Lambda function to a public subnet doesn't give it internet access or a public IP address: use private subnets with a route to a NAT gateway.
- Peering is active but nothing flows → a route is missing in one of the two VPCs, or a security group blocks it.
- VPC B can't reach on-premises through VPC A's VPN or Direct Connect → use a Transit Gateway.

## Recap
- The most specific matching route wins; static beats propagated for an identical destination.
- Security groups remember connections; NACLs need explicit rules for replies on ephemeral ports.
- Check route there, route back, security group, NACL both ways and public IP — in that order.
