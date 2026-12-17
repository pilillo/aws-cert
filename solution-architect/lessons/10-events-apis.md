# Events, fan-out, workflows and APIs: SNS, EventBridge, Step Functions, API Gateway

**Why it matters:** event-driven and microservice designs are explicitly in the exam outline. You need to pick the right glue between components.

<div class="dia"><svg viewBox="0 0 640 200" role="img" aria-label="Fan-out: one SNS topic receives an order event and delivers a copy to three SQS queues, one per downstream service, each processing at its own pace."><rect class="b" x="10" y="80" width="110" height="44"/><text x="24" y="107">Order service</text><line class="ln" x1="120" y1="102" x2="180" y2="102"/><rect class="y" x="180" y="80" width="130" height="44"/><text x="196" y="107" class="ty">SNS topic</text><line class="ln" x1="310" y1="102" x2="380" y2="40"/><line class="ln" x1="310" y1="102" x2="380" y2="102"/><line class="ln" x1="310" y1="102" x2="380" y2="164"/><rect class="b" x="380" y="20" width="240" height="40"/><rect class="g" x="380" y="20" width="6" height="40"/><text x="392" y="45">SQS → billing</text><rect class="b" x="380" y="82" width="240" height="40"/><rect class="g" x="380" y="82" width="6" height="40"/><text x="392" y="107">SQS → shipping</text><rect class="b" x="380" y="144" width="240" height="40"/><rect class="g" x="380" y="144" width="6" height="40"/><text x="392" y="169">SQS → analytics</text></svg></div>

## Amazon SNS: publish/subscribe
An **SNS topic** pushes each message to all its **subscribers**: SQS queues, Lambda functions, HTTP endpoints, email, SMS, mobile push, Data Firehose.
- **Fan-out pattern**: SNS → several SQS queues. Each service gets its own durable copy and processes at its own pace; adding a consumer doesn't change the producer.
- **Message filtering**: a **filter policy** on a subscription delivers only matching messages (for example only `"type": "refund"`), so you don't need one topic per message type.
- **SNS FIFO** topics keep message order and deduplicate messages, for subscribers that need strict ordering.

## Amazon EventBridge: event routing
**EventBridge** receives events on an **event bus** — from AWS services (an EC2 state change, an S3 object created), from your apps, or from **SaaS partners** — and **rules** match events by content and send them to targets (Lambda, Step Functions, SQS, SNS, API destinations...). **EventBridge Scheduler** runs tasks on a schedule (cron or one-time). Choose EventBridge when the question says "react to events from many sources", "route by event content", "SaaS integration" or "schedule".

## AWS Step Functions: workflows
**Step Functions** coordinates multiple steps — Lambda functions, ECS tasks, AWS SDK calls — as a **state machine** with branching, parallel steps, retries, error handling and waiting for human approval.
- **Standard workflows**: up to **one year**, **exactly-once** execution, full history. For long-running, auditable business processes.
- **Express workflows**: up to **five minutes**, **at-least-once**, very high rates. For high-volume event processing.

Pick Step Functions over "Lambda calling Lambda" whenever there are several steps, retries or long waits.

## Amazon API Gateway
**API Gateway** is a managed front door for **REST, HTTP and WebSocket APIs**, usually in front of Lambda or other backends.
- **Throttling**: an account-level limit per Region (**10,000 requests per second** by default, with burst capacity), plus per-stage/method limits and **usage plans with API keys** per client. Throttled clients get HTTP 429.
- **Caching** (REST APIs): responses cached per stage; **default TTL 300 seconds, maximum 3600 seconds**.
- **Auth**: IAM, **Cognito user pools**, or **Lambda authorizers**; protect with **AWS WAF**.
- Endpoint types: **edge-optimized** (via CloudFront), **Regional**, **private** (only from your VPC via an interface endpoint).

## Choosing the glue
| Need | Service |
|---|---|
| Buffer work for consumers that pull | SQS |
| Same message to many subscribers | SNS (fan-out to SQS) |
| Route events by content from AWS/SaaS sources | EventBridge |
| Multi-step process with retries, waits, branches | Step Functions |
| HTTP API in front of Lambda/services | API Gateway |

## Exam traps
- One event must reach several independent services, each reliably → SNS + one SQS queue per service, not one shared queue.
- A workflow that waits days for approval → Step Functions **Standard**, not Express.
- Protect a backend from traffic spikes per client → API Gateway throttling/usage plans (and/or a queue).
- Schedule a Lambda every night → EventBridge Scheduler (or an EventBridge schedule rule), not an always-on EC2 cron.

## Recap
- SNS pushes to many; SQS stores for pull; together they give durable fan-out.
- EventBridge routes events by content; Step Functions orchestrates steps (Standard 1 year, Express 5 minutes).
- API Gateway: managed APIs with throttling (10,000 rps default per Region), caching and auth.
