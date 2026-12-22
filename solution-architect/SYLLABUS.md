# SAA-C03 syllabus map

> The task statements below are condensed from the [AWS Certified Solutions Architect – Associate (SAA-C03) exam guide](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/solutions-architect-associate-03.html), © Amazon Web Services, Inc. or its affiliates, licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). This file is shared under the same license. Changes: task statements shortened and mapped to this trainer's lessons.

Every task statement of the official [SAA-C03 exam guide](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/solutions-architect-associate-03.html) (version 1.1) and the lessons that cover it. Use it as a checklist. The exam guide says its task statements are not a complete list of exam content, so lessons also cover closely related services.

## Domain 1: Design Secure Architectures (30%)

| Task | Lessons |
|---|---|
| 1.1 Design secure access to AWS resources — multi-account access, IAM and IAM Identity Center, global infrastructure, least privilege, shared responsibility, MFA, roles/STS/cross-account, Control Tower and SCPs, resource policies, directory federation | [01 Foundations](lessons/01-foundations.md), [02 IAM](lessons/02-iam.md), [03 Multi-account](lessons/03-multi-account.md), [34 Governance tools](lessons/34-governance-tools.md) |
| 1.2 Design secure workloads and applications — credentials security, service endpoints, ports/protocols, Cognito/GuardDuty/Macie, DDoS and SQL injection, VPC security components, public/private segmentation, Shield/WAF/Secrets Manager, VPN and Direct Connect | [04 VPC basics](lessons/04-vpc-basics.md), [05 VPC security](lessons/05-vpc-security.md), [35 Follow the packet](lessons/35-follow-the-packet.md), [06 Hybrid & protection](lessons/06-hybrid-protection.md), [07 Encryption](lessons/07-encryption.md), [33 Security services](lessons/33-security-services.md) |
| 1.3 Determine appropriate data security controls — governance, recovery, retention and classification, encryption and key management, KMS, ACM/TLS, key policies, backups and replication, lifecycle and protection, key rotation and certificate renewal | [07 Encryption](lessons/07-encryption.md), [08 Data protection](lessons/08-data-protection.md), [29 Monitoring](lessons/29-monitoring.md), [32 Advanced S3](lessons/32-s3-advanced.md), [26 Cost: storage](lessons/26-cost-storage.md), [33 Security services](lessons/33-security-services.md) |

## Domain 2: Design Resilient Architectures (26%)

| Task | Lessons |
|---|---|
| 2.1 Design scalable and loosely coupled architectures — API Gateway, managed services (Transfer Family, SQS, Secrets Manager), caching, microservices, event-driven design, horizontal/vertical scaling, CDN, containers and their orchestration, load balancing, multi-tier, pub/sub, serverless, storage types, read replicas, Step Functions | [09 SQS](lessons/09-sqs.md), [10 Events & APIs](lessons/10-events-apis.md), [11 Lambda](lessons/11-lambda.md), [12 Containers](lessons/12-containers.md), [13 Managed services](lessons/13-managed-services.md), [16 S3](lessons/16-s3.md), [19 Auto Scaling](lessons/19-autoscaling.md), [20 Relational](lessons/20-relational.md), [22 Edge & network](lessons/22-edge-network.md) |
| 2.2 Design highly available and/or fault-tolerant architectures — global infrastructure and Route 53, managed AI services (Comprehend, Polly), route tables, DR strategies and RPO/RTO, failover, immutable infrastructure, ALB, RDS Proxy, service quotas, durability and replication, X-Ray, legacy app reliability | [13 Managed services](lessons/13-managed-services.md), [14 High availability](lessons/14-high-availability.md), [15 Disaster recovery](lessons/15-disaster-recovery.md), [31 DNS](lessons/31-dns.md), [29 Monitoring](lessons/29-monitoring.md), [30 Operations](lessons/30-operations.md), [20 Relational](lessons/20-relational.md), [34 Governance tools](lessons/34-governance-tools.md) |

## Domain 3: Design High-Performing Architectures (24%)

| Task | Lessons |
|---|---|
| 3.1 High-performing and scalable storage — hybrid storage, S3/EFS/EBS use cases, object/file/block | [16 S3](lessons/16-s3.md), [17 Block & file](lessons/17-block-file.md), [32 Advanced S3](lessons/32-s3-advanced.md) |
| 3.2 High-performing and elastic compute — Batch, EMR, Fargate, edge, queuing, EC2 Auto Scaling, Lambda sizing, container orchestration, instance types | [11 Lambda](lessons/11-lambda.md), [12 Containers](lessons/12-containers.md), [18 EC2](lessons/18-ec2.md), [19 Auto Scaling](lessons/19-autoscaling.md) |
| 3.3 High-performing database solutions — caching (ElastiCache), access patterns, capacity planning, connections and proxies, engines and migrations, replication, database types | [20 Relational](lessons/20-relational.md), [21 NoSQL & caching](lessons/21-nosql-cache.md) |
| 3.4 High-performing and scalable networks — CloudFront, Global Accelerator, subnets and routing, load balancing, VPN/Direct Connect/PrivateLink, global and hybrid topologies | [04 VPC basics](lessons/04-vpc-basics.md), [06 Hybrid & protection](lessons/06-hybrid-protection.md), [14 High availability](lessons/14-high-availability.md), [22 Edge & network](lessons/22-edge-network.md), [35 Follow the packet](lessons/35-follow-the-packet.md), [36 Connectivity choices](lessons/36-connectivity-choices.md) |
| 3.5 Data ingestion and transformation — Athena, Lake Formation, Amazon Quick, ingestion patterns, DataSync/Storage Gateway, Glue, Kinesis, data lakes, EMR, CSV → Parquet | [23 Streaming](lessons/23-streaming.md), [24 Data lakes](lessons/24-data-lakes.md), [25 Migration](lessons/25-migration-transfer.md) |

## Domain 4: Design Cost-Optimized Architectures (20%)

| Task | Lessons |
|---|---|
| 4.1 Cost-optimized storage — Requester Pays, cost tags and tools, FSx/EFS/S3/EBS, backup, HDD/SSD types, lifecycles, DataSync/Transfer Family/Storage Gateway, tiering, batch uploads, migration | [26 Cost: storage](lessons/26-cost-storage.md), [17 Block & file](lessons/17-block-file.md), [25 Migration](lessons/25-migration-transfer.md) |
| 4.2 Cost-optimized compute — cost tools, purchasing options (Spot, RIs, Savings Plans), edge, Outposts, instance families and sizes, containers/serverless, scaling and hibernation, ALB vs NLB vs GWLB, production vs non-production | [27 Cost: compute](lessons/27-cost-compute.md), [18 EC2](lessons/18-ec2.md), [14 High availability](lessons/14-high-availability.md), [13 Managed services](lessons/13-managed-services.md), [34 Governance tools](lessons/34-governance-tools.md) |
| 4.3 Cost-optimized databases — caching, retention, capacity units, proxies, engines and migrations, replication, DynamoDB vs RDS, serverless, time-series/columnar | [28 Cost: network & databases](lessons/28-cost-network.md), [20 Relational](lessons/20-relational.md), [21 NoSQL & caching](lessons/21-nosql-cache.md) |
| 4.4 Cost-optimized networks — load balancing, NAT gateway vs instance, private/dedicated lines and VPNs, Transit Gateway and peering, DNS, NAT per AZ, Direct Connect vs VPN, transfer costs, CDN, throttling, bandwidth | [28 Cost: network & databases](lessons/28-cost-network.md), [04 VPC basics](lessons/04-vpc-basics.md), [22 Edge & network](lessons/22-edge-network.md), [36 Connectivity choices](lessons/36-connectivity-choices.md) |

## Recent changes the trainer accounts for

AWS changes faster than study guides. These current facts differ from what much older material says, and the trainer teaches the current one (checked against the docs in `sources/`):

- SQS maximum message size is **1 MiB** (older material: 256 KB).
- Lambda maximum timeout is **1,800 seconds (30 minutes)** in the current quotas page (older material: 15 minutes).
- S3 objects go up to about **50 TB** (older: 5 TB), and each prefix supports **11,000 GET/HEAD** requests per second (older: 5,500).
- EBS gp3 provisions up to **80,000 IOPS and 2,000 MiB/s** on volumes up to 64 TiB (older: 16,000 IOPS, 1,000 MiB/s, 16 TiB).
- Aurora Global Database supports up to **10** secondary Regions (older: 5).
- **Regional NAT gateways** can span AZs automatically; the exam outline still describes per-AZ (zonal) NAT gateways.
- **AWS Snowball Edge is no longer available to new customers**; the exam's in-scope list still includes the Snow Family.
- **Amazon Quick** evolved from Amazon QuickSight (the exam guide lists "Amazon Quick").
- ACM now offers **exportable public certificates**.
- **S3 Object Lambda** is available only to existing customers (since November 7, 2025); the original **Amazon Glacier vault service** no longer accepts new customers (use S3 Glacier storage classes with Object Lock).
- **Amazon Kendra** is no longer open to new customers, and **Amazon Pinpoint** reached end of support on October 30, 2026 (use Amazon SES for email).
- **AWS Proton** reached end of support on October 7, 2026 (use Service Catalog or CloudFormation-based templates).
- **AWS Data Pipeline**, **AWS Application Discovery Service** (AWS points to AWS Transform) and **AWS Audit Manager** are no longer open to new customers; the exam's in-scope list still names some of them.
- Security Hub's posture checks are now called **AWS Security Hub CSPM**.
- An unencrypted RDS instance can now be encrypted through a **blue/green deployment** or an **encrypted read replica** (same Region) as well as the classic snapshot-copy-and-restore route.
