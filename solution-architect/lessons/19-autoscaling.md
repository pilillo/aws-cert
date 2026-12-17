# Scaling compute: Auto Scaling policies and decoupled tiers

**Why it matters:** the outline asks you to "identify metrics and conditions to perform scaling actions" and to "decouple workloads so that components can scale independently".

<div class="dia"><svg viewBox="0 0 640 180" role="img" aria-label="Target tracking works like a thermostat: you set a target such as 50 percent average CPU, and Auto Scaling adds instances when the metric is above the target and removes them when it is below."><line class="ln" x1="30" y1="150" x2="610" y2="150"/><line class="ln" x1="30" y1="150" x2="30" y2="20"/><line class="ln" x1="30" y1="85" x2="610" y2="85"/><text x="500" y="78" class="m">target 50% CPU</text><polyline class="ln" fill="none" points="30,120 120,110 200,50 280,40 360,80 440,100 520,120 610,110"/><rect class="b" x="190" y="20" width="110" height="22"/><rect class="g" x="190" y="20" width="6" height="22"/><text x="198" y="36">scale out</text><rect class="b" x="430" y="120" width="110" height="22"/><text x="438" y="136">scale in</text></svg></div>

## Scaling policy types
- **Target tracking** (recommended): keep a metric at a target value, like a thermostat — average CPU at 50%, **ALB request count per target** at 1,000, or SQS backlog per instance. Auto Scaling creates and manages the CloudWatch alarms for you.
- **Step scaling**: add/remove different amounts of capacity depending on how far an alarm is breached.
- **Simple scaling**: one adjustment per alarm, then waits for a cooldown. Legacy; prefer the others.
- **Scheduled scaling**: change capacity at known times ("scale to 10 every weekday at 08:00").
- **Predictive scaling**: forecasts daily/weekly patterns from history and launches capacity *ahead* of demand.

## Choosing the metric
- CPU-bound web tier → average CPU utilization.
- Web tier behind an ALB → `RequestCountPerTarget`.
- Queue workers → backlog per instance (`ApproximateNumberOfMessagesVisible` / number of instances).
- The metric should change **in proportion to load**: adding instances should bring it down.

## Making scaling fast and safe
- **Instance warmup**: new instances don't count toward the metric until they've warmed up, so the group doesn't over-scale.
- **Warm pools**: keep pre-initialized (stopped or hibernated) instances ready, to cut scale-out time for apps with long boot times.
- **Lifecycle hooks**: pause an instance while launching (install, register) or terminating (drain, copy logs) before it changes state.
- **Golden AMIs** boot faster than long user-data scripts.

## AWS Auto Scaling vs EC2 Auto Scaling
**EC2 Auto Scaling** scales instances in an ASG. **AWS Auto Scaling** (scaling plans) and **Application Auto Scaling** also scale other resources: ECS services, DynamoDB provisioned capacity, Aurora replicas, Spot Fleets, Lambda provisioned concurrency.

## Decoupling so tiers scale independently
A web tier that calls a slow processing tier directly must be sized for the slowest part. Put an **SQS queue** between them: the web tier scales on requests, the worker tier scales on queue depth, and a traffic spike becomes a longer queue instead of errors. Similarly, **Kinesis** decouples stream producers and consumers, and **SNS/EventBridge** decouple event publishers from subscribers.

## Exam traps
- Traffic jumps every Monday at 9:00 → scheduled (or predictive) scaling, not only reactive policies.
- Workers fall behind a queue → scale on backlog per instance, not CPU.
- New instances take 10 minutes to boot → warm pool or a pre-baked AMI.
- Scale an Aurora read tier or DynamoDB throughput → Application Auto Scaling, not an ASG.

## Recap
- Target tracking first; scheduled/predictive for known patterns; step for graded responses.
- Scale on a metric that tracks load: CPU, requests per target, queue backlog per instance.
- Queues between tiers let each tier scale on its own signal.
