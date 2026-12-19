# ML pipelines, retraining and Model Registry

**Why it matters:** "automate retraining when quality drops, with a human approval" can be built from three services. The exam asks you to connect them.

<div class="dia"><svg viewBox="0 0 640 124" role="img" aria-label="An automated retraining loop: an event starts a pipeline that processes, trains, evaluates and registers a model; approval starts the deployment."><rect class="b" x="10" y="8" width="189" height="46"/><text x="22" y="27">Event</text><text x="22" y="45" class="m">drift, schedule</text><line class="ln" x1="199" y1="31" x2="225" y2="31"/><path class="f" d="M218 27L225 31L218 35z"/><rect class="y" x="225" y="8" width="189" height="46"/><text x="237" y="27" class="ty">Pipeline</text><text x="237" y="45" class="ty">process, train</text><line class="ln" x1="415" y1="31" x2="441" y2="31"/><path class="f" d="M434 27L441 31L434 35z"/><rect class="b" x="441" y="8" width="189" height="46"/><text x="453" y="27">Evaluate</text><text x="453" y="45" class="m">good enough?</text><rect class="b" x="10" y="66" width="189" height="46"/><text x="22" y="85">Register</text><text x="22" y="103" class="m">pending</text><line class="ln" x1="199" y1="89" x2="225" y2="89"/><path class="f" d="M218 85L225 89L218 93z"/><rect class="y" x="225" y="66" width="189" height="46"/><text x="237" y="85" class="ty">Approve</text><line class="ln" x1="415" y1="89" x2="441" y2="89"/><path class="f" d="M434 85L441 89L434 93z"/><rect class="b" x="441" y="66" width="189" height="46"/><rect class="g" x="441" y="66" width="6" height="46"/><text x="453" y="85">Deploy</text></svg></div>

## Choosing the orchestrator
| Service | Choose when |
|---|---|
| **SageMaker Pipelines** | ML work inside SageMaker; serverless; tracks lineage |
| **AWS Step Functions** | many different AWS services, branching, retries |
| **Amazon MWAA** | the team already has **Apache Airflow** DAGs |

**Step Functions**: **Standard** workflows run up to **one year** with exactly-once steps; **Express** up to **five minutes**, at-least-once, for high volume. The `.sync` pattern starts a training job and **waits for it to finish**. The **task token** pattern waits for an outside answer, such as a human decision.

## SageMaker Pipelines
A pipeline is a **DAG** (steps with dependencies). Typical steps: **Processing → Training (or Tuning) → Evaluation → Condition → Register Model**.
- A **Condition** step continues only if, say, F1 ≥ 0.85.
- **Step caching** reuses results when a step's inputs haven't changed, which saves money on reruns.
- **Parameters** (instance type, data path) let one pipeline serve several cases.

## Starting a retraining
- **Schedule**: every Monday, through EventBridge.
- **New data**: S3 event → EventBridge → pipeline.
- **Drift or quality alarm**: CloudWatch alarm → EventBridge → pipeline.

Compare the new model with the **current production model** on the same recent test data. Retrained doesn't mean better.

## SageMaker Model Registry
Models live in **model groups**; each trained model is a numbered **version** with metrics, lineage and an approval status:

`PendingManualApproval` → `Approved` or `Rejected`

A change to **Approved** can trigger the deployment pipeline. Changing an approved version to **Rejected** makes the project's pipeline deploy the latest version that's still approved: a quick way back.

**Model Cards** document intended use, risk rating and evaluation results for auditors.

## Exam traps
- "Which data and code produced this model?" → registry plus lineage tracking.
- Pipeline reruns all the expensive steps after a small change at the end → enable step caching.
- Existing Airflow DAGs → MWAA, not a rewrite.

## Recap
- Pipelines for ML, Step Functions for mixed services, MWAA for Airflow.
- Condition step = quality gate; registry approval = release gate.
- Events start the retraining, comparison decides the release.
