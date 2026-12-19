# Watching live models: metrics, A/B tests and shadow tests

**Why it matters:** questions give you a metric that moved and ask what is wrong, or ask how to compare two models on real users.

<div class="dia"><svg viewBox="0 0 640 90" role="img" aria-label="An A/B test: the endpoint splits live traffic between two production variants by weight, and results are compared on a business metric."><rect class="b" x="10" y="8" width="189" height="46"/><text x="22" y="27">Users</text><line class="ln" x1="199" y1="31" x2="225" y2="31"/><path class="f" d="M218 27L225 31L218 35z"/><rect class="y" x="225" y="8" width="189" height="46"/><text x="237" y="27" class="ty">Endpoint</text><text x="237" y="45" class="ty">weights 9 and 1</text><line class="ln" x1="415" y1="31" x2="441" y2="31"/><path class="f" d="M434 27L441 31L434 35z"/><rect class="b" x="441" y="8" width="189" height="46"/><text x="453" y="27">Variant A</text><text x="453" y="45" class="m">90%</text><text x="10" y="80" class="m">The other 10% of requests go to variant B</text></svg></div>

## Endpoint metrics in CloudWatch
| Metric | High value means |
|---|---|
| **ModelLatency** | the **container** is slow: heavy model, small instance |
| **OverheadLatency** | time added by SageMaker around the model |
| **Invocation4XXErrors** | the **client** sends bad requests: format, size |
| **Invocation5XXErrors** | the **model or container** fails: read its logs |
| **CPU / GPU / memory utilisation** | capacity limits |

SageMaker latencies are in **microseconds**: 250,000 is a quarter of a second.

Look at **p95 or p99**, not only the average: averages hide slow requests.

## Alarms and dashboards
- **CloudWatch alarm** → SNS message, scaling or rollback.
- **Anomaly detection** learns the normal daily pattern, so you don't guess a fixed threshold.
- **CloudWatch Logs Insights** queries logs; **dashboards** show service metrics; **Amazon QuickSight** (Amazon Quick) shows business metrics to non-engineers.

## A/B testing
Put two **production variants** behind one endpoint and give each a **weight**. Share = weight ÷ total: weights 9 and 1 send 90% and 10%.
- `TargetVariant` in the request sends it to **one specific variant** and overrides the weights. Useful for tests, or to keep a user on the same variant.
- Change weights without redeploying the models.

Do it right: choose **one main metric and the sample size first**, change only one thing, run full weeks, and wait for **statistical significance**. Stopping on the first good day picks winners by luck.

## A/B or shadow?
Use a **shadow variant** when you only need technical proof (latency, errors, outputs) and users must not be affected. Use **A/B** when you need to know how people react.

## Watching the data workflow
Pipelines fail too. Send failed **SageMaker Pipelines, Step Functions, Glue** runs through **EventBridge** to SNS. Also alarm on what **didn't** happen: no new file by 06:00, zero invocations.

## Exam traps
- 4XX → fix the caller, 5XX → fix the model.
- High ModelLatency isn't solved by changing the network.
- Equal weights of 1 and 1 → 50% each; weights aren't percentages.

## Recap
- ModelLatency for the container, OverheadLatency for SageMaker.
- Weights split traffic; TargetVariant overrides them.
- Shadow for safety, A/B for business impact.
