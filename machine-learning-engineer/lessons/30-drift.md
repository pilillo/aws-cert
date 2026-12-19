# Drift: how models get worse in production

**Why it matters:** a model doesn't crash when the world changes. It keeps answering, only worse. You have to look for it.

<div class="dia"><svg viewBox="0 0 640 66" role="img" aria-label="Drift monitoring: live requests are captured, compared with a baseline from training data on a schedule, and violations raise an alarm that can start retraining."><rect class="b" x="10" y="8" width="136" height="46"/><text x="22" y="27">Endpoint</text><text x="22" y="45" class="m">capture data</text><line class="ln" x1="146" y1="31" x2="172" y2="31"/><path class="f" d="M164 27L172 31L164 35z"/><rect class="b" x="172" y="8" width="136" height="46"/><text x="184" y="27">S3</text><line class="ln" x1="307" y1="31" x2="333" y2="31"/><path class="f" d="M326 27L333 31L326 35z"/><rect class="y" x="333" y="8" width="136" height="46"/><text x="345" y="27" class="ty">Compare</text><text x="345" y="45" class="ty">with baseline</text><line class="ln" x1="468" y1="31" x2="494" y2="31"/><path class="f" d="M488 27L494 31L488 35z"/><rect class="b" x="494" y="8" width="136" height="46"/><text x="506" y="27">Alarm</text><text x="506" y="45" class="m">then retrain</text></svg></div>

## Four kinds of drift
| Kind | What changes | What you need to detect it |
|---|---|---|
| **Data quality** | inputs: ranges, missing values, types | a baseline of the inputs |
| **Model quality** | accuracy, F1, RMSE | **ground truth labels**, often days later |
| **Bias drift** | fairness between groups | predictions per group (some metrics need labels) |
| **Feature attribution drift** | which features drive predictions | SHAP values, then and now |

**Data drift** means the inputs changed (more young customers). **Concept drift** means the relationship changed (a new fraud trick makes old patterns useless). Inputs can look normal during concept drift, so only labels or business results reveal it.

## The recipe
1. **Capture** requests and predictions (all or a sample) to S3.
2. Create a **baseline** from the training data: statistics and allowed limits.
3. **Compare** on a schedule, such as every hour or day.
4. **Alert** through CloudWatch, and investigate or start retraining.

Statistical distance between two distributions can be measured with the **Kolmogorov–Smirnov** test, **Jensen–Shannon** divergence or the **population stability index (PSI)**.

## The AWS tools, and what changed
**SageMaker Model Monitor** does the recipe above with ready-made jobs: the baseline job writes `statistics.json` and `constraints.json`, and later runs report violations. For attribution drift it compares feature rankings with **NDCG** and raises an alert **below 0.90**.

**Model Monitor is closed to new customers.** For new projects AWS recommends its open-source monitoring solutions (SageMaker MLflow with **Evidently AI**, Athena, Lambda, EventBridge), QuickSight dashboards and CloudWatch. The four kinds of drift and the recipe stay the same, and that's what questions test.

## When labels arrive late
You learn whether a loan was repaid after months. Until then, watch **proxies**: input drift, the distribution of predictions, confidence, and customer complaints. Join the labels by a request ID when they arrive.

## Exam traps
- Model quality monitoring without ground truth isn't possible.
- Data Capture pauses when the instance disk gets too full: keep usage **below 75%**.
- First check for a broken upstream pipeline. A column full of nulls is a bug, not drift; retraining on it makes things worse.

## Recap
- Data quality, model quality, bias, feature attribution.
- Baseline → compare → alert → investigate → retrain.
- Concept drift needs labels to prove it.
