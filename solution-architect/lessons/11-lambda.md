# Serverless compute: AWS Lambda

**Why it matters:** "minimize operational overhead" is one of the most common phrases in SAA-C03 questions, and Lambda is often the answer — until a limit rules it out.

<div class="dia"><svg viewBox="0 0 640 180" role="img" aria-label="Event sources such as API Gateway, S3, SQS and EventBridge invoke a Lambda function. Lambda runs as many copies as there are concurrent events, up to the account concurrency limit, and you pay per request and duration."><rect class="b" x="10" y="20" width="150" height="30"/><text x="22" y="40">API Gateway</text><rect class="b" x="10" y="60" width="150" height="30"/><text x="22" y="80">S3 event</text><rect class="b" x="10" y="100" width="150" height="30"/><text x="22" y="120">SQS (polling)</text><rect class="b" x="10" y="140" width="150" height="30"/><text x="22" y="160">EventBridge</text><line class="ln" x1="160" y1="95" x2="250" y2="95"/><rect class="y" x="250" y="55" width="170" height="80"/><text x="266" y="85" class="ty">Lambda function</text><text x="266" y="110" class="ty">N copies in parallel</text><text x="440" y="80" class="m">pay per request</text><text x="440" y="104" class="m">+ GB-seconds</text><text x="440" y="128" class="m">no servers to patch</text></svg></div>

## What Lambda is
You upload code (a zip or a **container image**), choose a runtime and memory, and Lambda runs it **in response to events**. There are no servers to manage; it **scales automatically** by running more copies in parallel, and you pay per request and per compute time. Idle code costs nothing.

## Limits that decide whether Lambda fits
| Setting | Value |
|---|---|
| Memory | 128 MB to 10,240 MB, in 1-MB increments |
| CPU | allocated in proportion to memory; 1,769 MB ≈ one vCPU |
| Timeout (maximum) | 1,800 seconds (30 minutes) |
| Concurrency (default) | 1,000 concurrent executions per Region, can be increased |
| `/tmp` storage | 512 MB to 10,240 MB |
| Container image | up to 10 GB |
| .zip deployment package | 50 MB zipped via API/SDK (larger via S3); 250 MB unzipped including layers |
| Environment variables | 4 KB in total |

The documented maximum timeout was **15 minutes** for years and many study materials still say so; current Lambda documentation gives **30 minutes**. Either way, jobs that run for **hours**, need special hardware or long-lived connections belong on **ECS/Fargate, AWS Batch or EC2**.

**More memory = more CPU**: a CPU-bound function often gets faster *and* cheaper when you raise memory. AWS Compute Optimizer can recommend memory sizes.

## Concurrency
- **Reserved concurrency** guarantees a function a slice of the account limit *and* caps it at that number — useful to protect a downstream database from too many connections.
- **Provisioned concurrency** keeps execution environments initialized so requests have no **cold start**; you pay for them while configured. Use for latency-sensitive APIs.

**Lambda SnapStart** improves start-up performance by resuming new execution environments from a snapshot of an already-initialized one — another fix for cold starts, without paying for provisioned concurrency.

## How Lambda is invoked
- **Synchronous** (API Gateway, ALB, SDK call): caller waits for the result.
- **Asynchronous** (S3, SNS, EventBridge): Lambda queues the event and retries on error; failed events can go to a **DLQ or an on-failure destination**.
- **Event source mapping** (SQS, Kinesis, DynamoDB Streams, MSK): Lambda polls the source and invokes your function with batches.

## Lambda in a VPC
Attach a function to private subnets to reach RDS or other private resources. It then has **no internet access** unless those subnets route through a **NAT gateway** — or reach AWS services through VPC endpoints. Put **RDS Proxy** between many Lambda copies and a relational database so they share a pool of connections.

## Related serverless pieces
- **Lambda@Edge / CloudFront Functions**: run code at CloudFront edge locations (header rewrites, auth, redirects).
- **AWS SAM / Serverless Application Repository**: templates and shareable serverless apps.

## Exam traps
- A job that takes several hours → not Lambda: use Fargate, Batch or EC2.
- Unpredictable, spiky, short requests with "least operational overhead" → Lambda (with API Gateway).
- Cold-start latency complaints → provisioned concurrency.
- Lambda in a VPC can't reach the internet → add a NAT gateway route (an IGW alone doesn't help, functions have no public IP).
- Too many DB connections from Lambda → RDS Proxy and/or reserved concurrency.

## Recap
- Event-driven, auto-scaling, pay-per-use compute with no servers.
- Memory 128–10,240 MB (CPU scales with it); timeout up to 30 minutes in current docs; 1,000 concurrent executions per Region by default.
- Reserved concurrency caps/guarantees; provisioned concurrency removes cold starts.
