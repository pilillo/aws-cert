# Governance and management tools: Service Catalog, License Manager, Health and observability

**Why it matters:** the outline lists a group of management services that show up as "least operational overhead" or "keep teams within company standards" answers. Each is easy points once you know the one job it does.

<div class="dia"><svg viewBox="0 0 640 180" role="img" aria-label="A platform team publishes approved CloudFormation templates as products in a Service Catalog portfolio with a launch constraint. Developers launch products from the portfolio; Service Catalog assumes the launch role to create the resources, so developers don't need broad permissions."><rect class="b" x="10" y="50" width="170" height="70"/><text x="22" y="76">Platform team</text><text x="22" y="98" class="m">approved templates</text><line class="ln" x1="180" y1="85" x2="230" y2="85"/><rect class="y" x="230" y="40" width="180" height="90"/><text x="244" y="66" class="ty">Portfolio</text><text x="244" y="88" class="ty">products</text><text x="244" y="110" class="ty">+ launch constraint</text><line class="ln" x1="410" y1="85" x2="460" y2="85"/><rect class="b" x="460" y="30" width="170" height="110"/><rect class="g" x="460" y="30" width="6" height="110"/><text x="474" y="56">Developers launch</text><text x="474" y="80" class="m">Service Catalog uses</text><text x="474" y="100" class="m">the launch role to</text><text x="474" y="120" class="m">create resources</text></svg></div>

## Self-service within standards: AWS Service Catalog
**Service Catalog** lets an organization create and manage **catalogs of IT services approved for use on AWS**, from single servers and databases to complete multi-tier architectures. Administrators group **products** (CloudFormation templates) into **portfolios**, add constraints and tags, and grant users access to the portfolio.
- A **launch constraint** names the **IAM role that Service Catalog assumes** when a user launches, updates or terminates a product. Users then need permissions only for Service Catalog, not for CloudFormation and every underlying service. Without a launch constraint, users launch with their own credentials and need all those permissions.
- Typical question: "Developers must create only approved, compliant stacks, without being given broad IAM permissions" → Service Catalog with launch constraints.

## Software licenses: AWS License Manager
**AWS License Manager** manages software licenses from vendors such as **Microsoft, SAP, Oracle and IBM** across Regions and accounts in an organization. It tracks software licensed by **vCPUs, physical cores, sockets or number of machines**, and enforces the rules you set and can **limit licensing overages**. It pairs with **bring your own license (BYOL)** on Dedicated Hosts.

## Knowing what AWS is doing: AWS Health
- **AWS Health Dashboard – Service health**: a public page showing events for **all AWS services across Regions**, viewable without signing in.
- **Your account health** (signed in): events that **affect your own resources**, both issues in progress and **planned activities** you should prepare for. AWS Health events can be sent to **EventBridge** to automate the response (for example, notify a team or move a workload).

## Observability for containers: Managed Prometheus and Managed Grafana
- **Amazon Managed Service for Prometheus**: a **serverless, Prometheus-compatible monitoring service for container metrics**. It uses the same data model and **PromQL** query language as open-source Prometheus, so teams already using Prometheus on EKS or self-managed Kubernetes keep their tools without running servers.
- **Amazon Managed Grafana**: **fully managed Grafana** to query and visualize metrics, logs and traces from many sources: CloudWatch, OpenSearch Service, X-Ray, Timestream and Managed Service for Prometheus.
- Rule of thumb: "already uses Prometheus/Grafana and wants it managed" → these two. "AWS-native metrics, alarms and logs" → CloudWatch.

## Reviews and interfaces
- **AWS Well-Architected Tool**: reviews a workload manually against the **Well-Architected Framework** and tracks improvement plans (lesson 30).
- **AWS Management Console** (web UI), **AWS CLI** (scripts) and **CloudFormation** (templates) are three interfaces to the same APIs. For repeatable environments, prefer infrastructure as code to console clicks.
- **AWS Proton** offered self-service infrastructure templates for platform teams. **AWS ended support for Proton on October 7, 2026**: its console and resources are no longer accessible, though infrastructure it deployed stays in place. For new designs, use Service Catalog or CloudFormation-based pipelines.

## Exam traps
- "Only approved products, users without broad permissions" → Service Catalog + launch constraint (not SCPs alone, which only deny).
- "Track Oracle or Windows licenses and stop overuse" → License Manager.
- "Get notified automatically when AWS events affect our resources" → AWS Health (account view) + EventBridge.
- "Managed Prometheus-compatible monitoring for EKS" → Managed Service for Prometheus; dashboards → Managed Grafana.

## Recap
- Service Catalog = approved self-service products; launch constraints remove the need for broad user permissions.
- License Manager tracks and limits licenses; AWS Health reports events affecting your account.
- Managed Prometheus (metrics) + Managed Grafana (dashboards) are the managed open-source observability pair.
