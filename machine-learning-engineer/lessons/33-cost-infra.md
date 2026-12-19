# Cost of training and hosting

**Why it matters:** match the buying option to the workload, and find what runs for nothing. Most cost questions are one of these two.

<div class="dia"><svg viewBox="0 0 640 182" role="img" aria-label="Matching workloads with purchasing options: interruptible training on Spot, steady endpoints on a Savings Plan, unpredictable work on demand."><rect class="b" x="10" y="8" width="297" height="46"/><text x="22" y="27">Training</text><text x="22" y="45" class="m">can restart</text><line class="ln" x1="307" y1="31" x2="333" y2="31"/><path class="f" d="M326 27L333 31L326 35z"/><rect class="b" x="333" y="8" width="297" height="46"/><rect class="g" x="333" y="8" width="6" height="46"/><text x="345" y="27">Spot</text><text x="345" y="45" class="m">up to 90% less</text><rect class="b" x="10" y="66" width="297" height="46"/><text x="22" y="85">Endpoint</text><text x="22" y="103" class="m">always on</text><line class="ln" x1="307" y1="89" x2="333" y2="89"/><path class="f" d="M326 85L333 89L326 93z"/><rect class="b" x="333" y="66" width="297" height="46"/><rect class="g" x="333" y="66" width="6" height="46"/><text x="345" y="85">Savings Plan</text><text x="345" y="103" class="m">1 or 3 years</text><rect class="b" x="10" y="124" width="297" height="46"/><text x="22" y="143">New project</text><text x="22" y="161" class="m">unknown</text><line class="ln" x1="307" y1="147" x2="333" y2="147"/><path class="f" d="M326 143L333 147L326 151z"/><rect class="y" x="333" y="124" width="297" height="46"/><text x="345" y="143" class="ty">On-Demand</text><text x="345" y="161" class="ty">no commitment</text></svg></div>

## Buying options
| Option | Best for |
|---|---|
| **On-Demand** | short, unpredictable work |
| **Managed Spot training** | interruptible jobs with checkpoints, **up to 90% off** |
| **SageMaker AI Savings Plans** | steady SageMaker use, **up to 64% off**, any instance family or Region |
| **Compute Savings Plans** | EC2, **Fargate, Lambda**, up to 66% off |
| **EC2 Instance Savings Plans** | one instance family in one Region, up to 72% off |
| **Capacity Blocks for ML** | reserving GPU instances for a **future date** and a short time |

Compute Savings Plans **don't cover SageMaker**. That's a favourite trap.

## Stop paying for nothing
- **Notebooks and Studio spaces** left running → automatic idle shutdown.
- **Endpoints** without traffic → delete, serverless, or scale to zero.
- **Many small endpoints** → multi-model endpoint or inference components.
- **Nightly predictions on a 24-hour endpoint** → batch transform.
- **Old images, logs, checkpoints** → ECR and S3 lifecycle rules, log retention.

## Right size
**Inference Recommender** tests instance types for a model. **AWS Compute Optimizer** recommends sizes from real utilisation of EC2, Auto Scaling groups, EBS, Lambda and more. Often a smaller GPU, or **Inferentia**, meets the latency target. A bigger instance can be cheaper for training if the job finishes much sooner.

## See and control spending
| Question | Tool |
|---|---|
| Where did the money go? | **Cost Explorer** |
| Which team or project? | **cost allocation tags** (activate them in Billing) |
| Warn me before we pass 5,000 | **AWS Budgets** |
| React automatically | **budget actions**: apply an IAM policy or SCP, stop EC2 or RDS instances |
| Something strange happened | **Cost Anomaly Detection** |
| General advice | **AWS Trusted Advisor** |

You can backfill an activated tag for up to 12 past months, but costs from before a resource was tagged stay unassigned. So tag from day one.

## Exam traps
- Budgets **warn** by default. They don't stop resources unless you configure an action.
- Spot is for training jobs, not for a customer-facing endpoint.
- Cost Explorer looks back and forecasts; Budgets alerts on a limit.

## Recap
- Spot for interruptible, Savings Plans for steady, On-Demand for unknown.
- Remove idle endpoints and notebooks first; it's the quickest saving.
- Tags + Cost Explorer + Budgets = visibility and control.
