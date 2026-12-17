# AWS foundations: Regions, AZs and who secures what

**Why it matters:** almost every SAA-C03 answer depends on *where* a resource lives (one AZ, one Region, global) and on *who* is responsible for securing it. Get these two ideas right first.

<div class="dia"><svg viewBox="0 0 640 214" role="img" aria-label="A Region drawn as a large box containing three Availability Zones, each with its own data centers. Edge locations sit outside the Region, closer to users."><rect class="o" x="10" y="10" width="460" height="196"/><text x="24" y="34">Region (e.g. eu-west-1)</text><rect class="b" x="24" y="50" width="134" height="130"/><text x="50" y="74">AZ a</text><rect class="b" x="40" y="90" width="100" height="30"/><rect class="g" x="40" y="90" width="6" height="30"/><text x="52" y="110" class="m">data center</text><rect class="b" x="172" y="50" width="134" height="130"/><text x="198" y="74">AZ b</text><rect class="b" x="188" y="90" width="100" height="30"/><rect class="g" x="188" y="90" width="6" height="30"/><text x="200" y="110" class="m">data center</text><rect class="b" x="320" y="50" width="134" height="130"/><text x="346" y="74">AZ c</text><rect class="b" x="336" y="90" width="100" height="30"/><rect class="g" x="336" y="90" width="6" height="30"/><text x="348" y="110" class="m">data center</text><rect class="y" x="500" y="40" width="126" height="44"/><text x="512" y="67" class="ty">Edge location</text><rect class="y" x="500" y="120" width="126" height="44"/><text x="512" y="147" class="ty">Edge location</text><text x="24" y="194" class="m">low-latency links between AZs</text></svg></div>

## About the exam
SAA-C03 has **65 questions in 130 minutes**: 50 scored and 15 unscored questions (you can't tell which). Questions are multiple choice (one right answer out of four) or multiple response (two or more right answers out of five or more). Unanswered questions count as wrong, so always answer. Results are a scaled score from 100 to 1,000; the minimum passing score is 720. The four domains are weighted 30% secure, 26% resilient, 24% high-performing and 20% cost-optimized (exam guide version 1.1).

## Regions, Availability Zones, edge locations
- A **Region** is a geographic area (for example `us-east-1`, `eu-west-1`). Regions are isolated from each other: data stays in the Region you choose unless you copy it out. You pick a Region for **latency to users, data-residency law, service availability and price**.
- An **Availability Zone (AZ)** is one or more data centers with independent power and networking, inside a Region. AZs in a Region are linked by low-latency networking, so you can run a database in one AZ and its synchronous standby in another.
- **Edge locations** are points of presence in many cities used by CloudFront, Route 53 and Global Accelerator to get closer to users.

**Scope of services** is a classic exam lever:

| Scope | Examples |
|---|---|
| Global | IAM, Route 53, CloudFront, WAF on CloudFront |
| Regional | S3 buckets, DynamoDB tables, Lambda, SQS, VPC |
| Zonal (one AZ) | EC2 instance, EBS volume, subnet, NAT gateway |

A design is **highly available** when a single AZ can fail and the workload keeps running: put copies in at least two AZs. Surviving a whole Region outage needs a **multi-Region** design (see the disaster-recovery lesson).

## The shared responsibility model
AWS is responsible for **security *of* the cloud**: the buildings, hardware, the network, and the software that runs managed services. You are responsible for **security *in* the cloud**: your data, who can access it (IAM), encryption choices, network rules, and the operating system of your EC2 instances.

The line moves with the service type:
- **EC2 (infrastructure)**: you patch the guest OS, configure firewalls, install software.
- **RDS (managed)**: AWS patches the database engine and OS; you still manage users, network access and encryption settings.
- **Lambda / S3 (serverless)**: no servers to patch; you still own code, data, permissions and bucket policies.

## The root user and first steps
The email address that created the account is the **root user**. It can do everything, including closing the account. Best practice: turn on **MFA** for root, create no access keys for it, and use it only for the few tasks that require it. Day-to-day work happens through IAM roles or IAM Identity Center users.

## Exam traps
- An EBS volume lives in one AZ: to use it in another AZ you snapshot it and create a new volume there.
- "Highly available" means multi-AZ; "disaster recovery from a Region failure" means multi-Region.
- Patching the guest OS of EC2 is the **customer's** job; patching RDS is AWS's job.
- Encryption is available in most services, but turning it on and managing keys is the customer's responsibility.

## Recap
- Region → AZs → data centers; edge locations sit close to users.
- Spread across AZs for availability, across Regions for disaster recovery.
- AWS secures *of* the cloud; you secure *in* the cloud, and more so the less managed the service.
