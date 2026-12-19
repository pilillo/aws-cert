# Measuring traditional models

**Why it matters:** the metric must match the cost of the mistake. The question tells you which mistake hurts; you choose the metric.

<div class="dia"><svg viewBox="0 0 640 124" role="img" aria-label="A confusion matrix. Correct predictions are true positives and true negatives. Mistakes are false positives, which are false alarms, and false negatives, which are missed cases."><rect class="b" x="10" y="8" width="297" height="46"/><rect class="g" x="10" y="8" width="6" height="46"/><text x="22" y="27">True positive</text><text x="22" y="45" class="m">caught</text><rect class="b" x="333" y="8" width="297" height="46"/><rect class="r" x="333" y="8" width="6" height="46"/><text x="345" y="27">False positive</text><text x="345" y="45" class="m">false alarm</text><rect class="b" x="10" y="66" width="297" height="46"/><rect class="r" x="10" y="66" width="6" height="46"/><text x="22" y="85">False negative</text><text x="22" y="103" class="m">missed</text><rect class="b" x="333" y="66" width="297" height="46"/><rect class="g" x="333" y="66" width="6" height="46"/><text x="345" y="85">True negative</text><text x="345" y="103" class="m">correctly ignored</text></svg></div>

## Classification
| Metric | Meaning | Use when |
|---|---|---|
| **Accuracy** | share of all predictions that are right | classes are balanced |
| **Precision** | of those flagged, how many were right: TP / (TP + FP) | **false alarms** are costly (blocking good payments) |
| **Recall** | of the real cases, how many were found: TP / (TP + FN) | **missed cases** are costly (disease, fraud) |
| **F1** | harmonic mean of precision and recall | you need both, with imbalanced classes |
| **AUC-ROC** | how well the model ranks positives above negatives, for **every threshold** | comparing models |

**Example:** 100 real frauds. The model flags 80 payments and 60 of them are fraud. Precision = 60/80 = **75%**. Recall = 60/100 = **60%**.

The **threshold** turns a score into yes/no. Lower it → more cases caught: recall up, precision down. Raise it → the opposite. You can change it **without retraining**.

With very rare positives, a **precision–recall curve** tells you more than ROC.

## Regression
- **RMSE**: typical error in the target's own units; **punishes large errors**. 0 is perfect.
- **MAE**: average absolute error; **less sensitive to outliers**.
- **R²**: share of the variation explained; 1 is perfect.
- **MAPE**: error in percent; breaks when real values are near zero.

## Baselines
A number means nothing alone. Compare with a **baseline**: always predicting the average, the current rule, or the model in production. A 92%-accurate model is poor if the majority class is 95%. The same baseline is the reference for later **drift detection**.

## Trade-offs
A model that is 0.3% better but needs ten times the training time, or misses the latency limit, is usually the wrong choice. Decide on the business target first, then take the cheapest model that meets it.

## Exam traps
- Missed cases cost lives → **recall**. False alarms annoy customers → **precision**.
- Never accept accuracy as the metric for a rare event.
- "Large errors are especially bad" → RMSE; "ignore a few extreme values" → MAE.

## Recap
- Precision is about alarms, recall is about misses, F1 balances them.
- The threshold trades one for the other.
- Always compare with a baseline.
