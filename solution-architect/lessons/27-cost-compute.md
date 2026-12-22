# Cost-optimized compute: purchase options, right-sizing and cost tools

**Why it matters:** Task 4.2 asks you to pick purchase options, instance sizes and compute services by cost — and to know the tools that show where money goes.

<div class="dia"><svg viewBox="0 0 640 190" role="img" aria-label="Purchase options matched to workloads: On-Demand for short unpredictable use, Savings Plans or Reserved Instances for steady baseline use, Spot for interruption-tolerant work."><rect class="b" x="10" y="20" width="200" height="150"/><text x="24" y="46">On-Demand</text><text x="24" y="74" class="m">no commitment</text><text x="24" y="98" class="m">spiky, short-term,</text><text x="24" y="120" class="m">can't be interrupted</text><rect class="b" x="220" y="20" width="200" height="150"/><rect class="g" x="220" y="20" width="6" height="150"/><text x="234" y="46">Savings Plans / RIs</text><text x="234" y="74" class="m">1- or 3-year commitment</text><text x="234" y="98" class="m">steady baseline</text><rect class="y" x="430" y="20" width="200" height="150"/><text x="444" y="46" class="ty">Spot</text><text x="444" y="74" class="ty">big discounts</text><text x="444" y="98" class="ty">can be interrupted</text><text x="444" y="120" class="ty">(2-minute notice)</text></svg></div>

## EC2 purchase options
- **On-Demand**: pay by the second/hour, no commitment. Short, unpredictable or uninterruptible workloads.
- **Savings Plans**: commit to an amount of compute spend **per hour** for **one or three years**:
  - **Compute Savings Plans**: up to 66% off On-Demand; apply **regardless of instance family, size, Region, OS or tenancy**, and also to **Fargate and Lambda**. Most flexible.
  - **EC2 Instance Savings Plans**: up to 72% off, for **one instance family in one Region** (e.g. m5 in Virginia).
- **Reserved Instances (RIs)**: one- or three-year commitment to an instance configuration. **Standard RIs** give the bigger discount but can't be exchanged; **Convertible RIs** can be exchanged for other configurations.
- **Spot Instances**: unused EC2 capacity at steep discounts; AWS can **interrupt** them with a **two-minute warning**. For **fault-tolerant, flexible** work: batch jobs, data analysis, CI, stateless web tiers in a mixed ASG, EMR task nodes.
- **Spot Fleet / EC2 Fleet** requests capacity across many pools (instance types × AZs), optionally mixing On-Demand. Allocation strategies: **price-capacity-optimized (recommended)** picks the pools with most spare capacity, then the lowest price; capacity-optimized favours capacity alone; lowest-price minimises cost but raises interruption risk.
- **On-Demand Capacity Reservations**: hold EC2 capacity for you in one chosen AZ, with no term commitment — **no billing discount** by themselves (combine with Savings Plans).
- **Dedicated Hosts**: a whole physical server; for **bring-your-own-license** software licensed per socket/core, or compliance. **Dedicated Instances**: single-tenant hardware without host-level control.

A common optimal mix: **Savings Plans for the baseline**, **On-Demand** for peaks, **Spot** for interruptible parts — an Auto Scaling group can mix On-Demand and Spot across several instance types.

| Option | You commit to | Discount | Can AWS take it back? | Flexibility |
|---|---|---|---|---|
| On-Demand | nothing | none | no | complete |
| Savings Plans | an amount of spend per hour, for 1 or 3 years | up to 66% (Compute) or 72% (EC2 Instance) | no | Compute: any family, Region, Fargate, Lambda |
| Reserved Instances | an instance configuration, for 1 or 3 years | yes (Standard more than Convertible) | no | Convertible RIs can be exchanged |
| Spot | nothing | steep | **yes, with a two-minute warning** | the work must tolerate interruptions |
| Capacity Reservation | nothing; you pay while it's held | none by itself | no | guarantees capacity in one AZ |
| Dedicated Host | the whole physical server | — | no | for per-socket/per-core licenses and compliance |

## Choosing the compute model by cost
- **Lambda**: cheapest for spiky or low, intermittent traffic — no cost when idle.
- **Fargate**: containers without managing servers; pay per task vCPU/memory.
- **EC2**: cheapest for steady, high utilization, especially with Savings Plans.
- **Graviton** instances often give better price-performance; Lambda functions on **arm64** (Graviton) can also get significantly better price and performance than on x86_64.
- **T (burstable) instances** that run busy all day pay extra in unlimited mode; a fixed-performance M or C instance is then cheaper.
- Turn off **non-production** environments outside working hours (scheduled scaling, Instance Scheduler); production needs Multi-AZ, dev/test often doesn't.
- **Hibernation** and **Auto Scaling** stop paying for idle capacity.

## Cost visibility tools
| Tool | Use |
|---|---|
| **AWS Cost Explorer** | visualize costs by service/tag/account; up to 13 months back, forecast ahead; RI/Savings Plans recommendations |
| **AWS Budgets** | set cost/usage/RI/Savings Plans budgets; **alerts** on actual or forecasted spend; budget actions |
| **AWS Cost and Usage Report (CUR)** | the most detailed billing data, delivered to S3 for Athena/Quick analysis |
| **Cost allocation tags** | tag resources (e.g. `project`, `team`) and **activate** the tags to split costs |
| **AWS Compute Optimizer** | right-sizing recommendations for EC2, ASGs, EBS, Lambda, ECS on Fargate |
| **Consolidated billing (Organizations)** | one bill; volume discounts, RIs and Savings Plans shared across accounts |
| **Cost Anomaly Detection** | alerts on unusual spend |
| **AWS Pricing Calculator** | free tool to **estimate costs before building** a solution |
| **AWS License Manager** | track and limit vendor licenses (BYOL), see lesson 34 |

## Exam traps
- Steady 24/7 usage that may change instance family or move to Fargate/Lambda → **Compute** Savings Plans.
- Batch job that can restart → Spot; a database that can't be interrupted → not Spot.
- Capacity Reservation alone doesn't save money.
- "Alert when forecasted monthly spend exceeds $X" → AWS Budgets. "Which team spent what" → cost allocation tags (activated) + Cost Explorer/CUR.
- Per-core licensed software → Dedicated Hosts.
- "Estimate the monthly cost of a design before deploying it" → Pricing Calculator; "analyze what we already spent" → Cost Explorer.

## Recap
- On-Demand (flexible), Savings Plans/RIs (1 or 3 years, baseline), Spot (interruptible, big discount).
- Compute SP: any family/Region + Fargate + Lambda; EC2 Instance SP: one family in one Region, higher discount.
- Cost Explorer (analyze), Budgets (alert), CUR (detail), tags (allocate), Compute Optimizer (right-size).
