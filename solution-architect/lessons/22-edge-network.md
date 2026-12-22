# Global and hybrid networks: CloudFront, Global Accelerator, Transit Gateway

**Why it matters:** Task 3.4 asks you to design global, hybrid and multi-tier network topologies and pick the right edge service.

<div class="dia"><svg viewBox="0 0 640 200" role="img" aria-label="CloudFront caches content at edge locations close to users. Global Accelerator gives two static anycast IPs and carries traffic over the AWS backbone to the closest healthy Regional endpoint, without caching."><rect class="b" x="10" y="80" width="90" height="40"/><text x="28" y="105">Users</text><line class="ln" x1="100" y1="90" x2="200" y2="50"/><line class="ln" x1="100" y1="110" x2="200" y2="150"/><rect class="y" x="200" y="30" width="210" height="40"/><text x="212" y="55" class="ty">CloudFront: cache at edge</text><rect class="y" x="200" y="130" width="210" height="40"/><text x="212" y="155" class="ty">Global Accelerator, 2 IPs</text><line class="ln" x1="410" y1="50" x2="480" y2="50"/><line class="ln" x1="410" y1="150" x2="480" y2="150"/><rect class="b" x="480" y="30" width="150" height="40"/><rect class="g" x="480" y="30" width="6" height="40"/><text x="492" y="55">S3 / ALB origin</text><rect class="b" x="480" y="130" width="150" height="40"/><rect class="g" x="480" y="130" width="6" height="40"/><text x="492" y="155">ALB/NLB/EC2</text><text x="200" y="100" class="m">HTTP content, cached</text><text x="200" y="190" class="m">TCP/UDP, not cached, fast failover</text></svg></div>

## Amazon CloudFront (CDN)
CloudFront caches content at **edge locations** worldwide, reducing latency and load on the **origin** (S3, ALB, EC2, API Gateway, any HTTP server).
- **Cache behaviors** per path; cache duration from the origin's `Cache-Control` headers or TTL settings; **invalidations** remove objects early (versioned file names are cheaper).
- **Origin access control (OAC)** keeps an S3 origin private: only CloudFront can read it. (OAI is the legacy version.)
- **Signed URLs / signed cookies** restrict who can view private content (one file vs many files).
- **Invalidations** remove cached files before they expire; **geo restriction** blocks or allows countries; HTTPS with ACM certificates (from `us-east-1`), WAF and Shield integration.
- **Origin failover** with an origin group: switch to a secondary origin on errors.
- Edge code: **CloudFront Functions** (lightweight header/URL manipulation at very high scale) and **Lambda@Edge** (more powerful, can call network services).
- Also accelerates **dynamic** content and uploads over the AWS backbone.

**CloudFront vs S3 Cross-Region Replication**: CloudFront caches copies at the edge for a TTL — best for static content needed everywhere. CRR keeps full, near-real-time copies in a few chosen Regions — better for frequently changing data that must be read with low latency in those Regions. **CloudFront VPC origins** can also serve content from ALBs, NLBs or EC2 instances in **private subnets**, so the origin needs no public exposure.

## AWS Global Accelerator
Global Accelerator gives you **two static anycast IPv4 addresses** at the edge. Users connect to the nearest edge location, then traffic travels over the **AWS global network** to the best **healthy** endpoint (ALB, NLB, EC2, Elastic IP) in one or more Regions.
- **No caching**: works for **TCP and UDP** (gaming, VoIP, IoT) and for HTTP that can't be cached.
- **Fast failover** between Regions using health checks, without DNS caching problems.
- **Static IPs** that clients can allow-list.

**CloudFront vs Global Accelerator**: cacheable HTTP(S) content → CloudFront. Non-HTTP protocols, static IPs, or fast deterministic multi-Region failover → Global Accelerator.

## Connecting many VPCs
- **VPC peering**: private routing between two VPCs (same or different account/Region). **Not transitive**: A↔B and B↔C does not give A↔C. CIDRs **must not overlap**. Fine for a few VPCs.
- **AWS Transit Gateway**: a regional **hub** that connects thousands of VPCs and on-premises networks (VPN, Direct Connect) with route tables for segmentation; peer Transit Gateways across Regions. Choose it as soon as there are many VPCs or a hub-and-spoke requirement.
- **AWS PrivateLink**: expose one service to many VPCs, one-way, even with overlapping CIDRs.
- **AWS RAM (Resource Access Manager)**: share subnets, Transit Gateways and other resources with other accounts in your organization (e.g. a central networking account owns a shared VPC).

The next lesson puts these side by side with VPN and Direct Connect, starting from the requirement in the question.

## IP addressing for growth
Plan non-overlapping CIDRs across VPCs and on-premises from the start (peering and routing require it). You can add secondary CIDR blocks to a VPC later. Use larger subnets than today's needs, and keep tiers in separate subnets per AZ.

## Exam traps
- Static IPs for a global application + Regional failover → Global Accelerator.
- Global users downloading images/video → CloudFront (+ S3 with OAC).
- 30 VPCs plus on-premises need full connectivity → Transit Gateway, not a mesh of peerings.
- Peering fails because CIDRs overlap → re-address, or use PrivateLink for the specific service.

## Recap
- CloudFront: cached HTTP content at the edge, OAC, signed URLs, edge functions.
- Global Accelerator: 2 static anycast IPs, AWS backbone, TCP/UDP, fast health-based failover.
- Peering is 1:1 and non-transitive; Transit Gateway is the hub; PrivateLink shares one service.
