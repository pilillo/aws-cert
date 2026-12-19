# Experiments, explanations and safe comparisons

**Why it matters:** you must be able to repeat a result, explain a prediction and compare a new model without hurting users.

<div class="dia"><svg viewBox="0 0 640 148" role="img" aria-label="A shadow test: every request goes to the production model, which answers the user, and a copy goes to the shadow model, whose answer is only logged."><rect class="b" x="10" y="8" width="297" height="46"/><text x="22" y="27">Request</text><line class="ln" x1="307" y1="31" x2="333" y2="31"/><path class="f" d="M326 27L333 31L326 35z"/><rect class="b" x="333" y="8" width="297" height="46"/><rect class="g" x="333" y="8" width="6" height="46"/><text x="345" y="27">Production model</text><text x="345" y="45" class="m">answers the user</text><text x="10" y="80" class="m">A copy of the request goes to:</text><rect class="b" x="10" y="90" width="189" height="46"/><text x="22" y="109">Copy</text><line class="ln" x1="199" y1="113" x2="225" y2="113"/><path class="f" d="M218 109L225 113L218 117z"/><rect class="y" x="225" y="90" width="189" height="46"/><text x="237" y="109" class="ty">Shadow model</text><text x="237" y="127" class="ty">logged only</text><line class="ln" x1="415" y1="113" x2="441" y2="113"/><path class="f" d="M434 109L441 113L434 117z"/><rect class="b" x="441" y="90" width="189" height="46"/><text x="453" y="109">Compare</text><text x="453" y="127" class="m">latency, output</text></svg></div>

## Reproducible experiments
Record four things for every run: **code version, data version, hyperparameters, environment** (container image), plus the results. Set a **random seed**.

**MLflow on SageMaker AI** is the managed tracking tool: it logs parameters, metrics and artifacts, compares runs, and stores **traces** of generative AI apps. Models registered in MLflow can be **synchronised to SageMaker Model Registry** (an opt-in setting).

For FMs, "experiment" also means comparing **prompt versions** (Bedrock Prompt Management) and **Bedrock evaluation** jobs.

## Explaining predictions
- **SHAP values**: how much each feature pushed **one prediction** up or down. Averaged over many predictions, they show which features matter **globally**.
- **Partial dependence plots (PDP)**: how the average prediction changes as one feature changes.

Example: "Loan refused: income −0.21, existing debt −0.18, age +0.02."

**SageMaker Clarify** packages SHAP, PDPs and bias metrics. It's **closed to new customers**; AWS points to the open-source SHAP library, bias formulas computed in your own pipeline, and Bedrock evaluations. The concepts are unchanged.

## Bias after training
These metrics compare the model's **predictions** between groups:
- **DPPL**: difference in positive predictions.
- **Disparate impact (DI)**: the same comparison as a **ratio**; 1 is equal.
- **Accuracy difference (AD)**: is the model right equally often for both groups?

## Comparing a new model with the current one
| Method | Who sees the new model's answers | Use for |
|---|---|---|
| **Offline test** | nobody | first check |
| **Shadow variant** | **nobody**; it gets copies of live requests | latency, errors, stability at real load |
| **A/B test** | a share of users | business results: clicks, sales |

## Exam traps
- "Test with production traffic, **no user impact**" → shadow test. "Which model sells more?" → A/B test.
- SHAP explains one prediction; PDP shows an average trend.
- CI and DPL are measured **before** training; DPPL, DI and AD **after**.

## Recap
- Track code, data, settings and environment in MLflow.
- SHAP for "why this prediction?".
- Shadow first, then A/B.
