# Hyperparameter tuning, overfitting and combining models

**Why it matters:** exam questions show training and validation scores and ask what to do next. Read the gap between the two numbers.

<div class="dia"><svg viewBox="0 0 640 182" role="img" aria-label="Comparing training and validation error: both high means underfitting, low training but high validation error means overfitting."><rect class="b" x="10" y="8" width="189" height="46"/><text x="22" y="27">Train bad</text><text x="22" y="45" class="m">Validate bad</text><line class="ln" x1="199" y1="31" x2="225" y2="31"/><path class="f" d="M218 27L225 31L218 35z"/><rect class="y" x="225" y="8" width="189" height="46"/><text x="237" y="27" class="ty">Underfitting</text><line class="ln" x1="415" y1="31" x2="441" y2="31"/><path class="f" d="M434 27L441 31L434 35z"/><rect class="b" x="441" y="8" width="189" height="46"/><text x="453" y="27">More model power</text><rect class="b" x="10" y="66" width="189" height="46"/><text x="22" y="85">Train good</text><text x="22" y="103" class="m">Validate bad</text><line class="ln" x1="199" y1="89" x2="225" y2="89"/><path class="f" d="M218 85L225 89L218 93z"/><rect class="y" x="225" y="66" width="189" height="46"/><text x="237" y="85" class="ty">Overfitting</text><line class="ln" x1="415" y1="89" x2="441" y2="89"/><path class="f" d="M434 85L441 89L434 93z"/><rect class="b" x="441" y="66" width="189" height="46"/><text x="453" y="85">Simplify, more data</text><rect class="b" x="10" y="124" width="189" height="46"/><text x="22" y="143">Train good</text><text x="22" y="161" class="m">Validate good</text><line class="ln" x1="199" y1="147" x2="225" y2="147"/><path class="f" d="M218 143L225 147L218 151z"/><rect class="b" x="225" y="124" width="189" height="46"/><rect class="g" x="225" y="124" width="6" height="46"/><text x="237" y="143">Good fit</text><line class="ln" x1="415" y1="147" x2="441" y2="147"/><path class="f" d="M434 143L441 147L434 151z"/><rect class="b" x="441" y="124" width="189" height="46"/><text x="453" y="143">Deploy</text></svg></div>

## Underfitting and overfitting
**Underfitting**: the model is too simple. Add features, use a stronger model, train longer, **reduce** regularization.

**Overfitting**: the model memorised the training data. Fix it with:
- more or augmented data,
- **regularization**: **L1** pushes some weights to exactly zero (selects features), **L2** keeps all weights small,
- **dropout** (neural networks), **smaller trees** (XGBoost `max_depth`),
- **early stopping**, fewer features.

**K-fold cross-validation** trains K times, each time testing on a different part. It gives a trustworthy score when data is small.

**Catastrophic forgetting**: after fine-tuning on a narrow task, a model loses its older skills. Use a lower learning rate, fewer epochs, mix in general examples, or use **LoRA**-style tuning, which leaves the original weights frozen.

## SageMaker automatic model tuning (AMT)
You give ranges and one **objective metric**; AMT runs many training jobs and keeps the best.

| Strategy | How it works | Choose when |
|---|---|---|
| **Bayesian** | learns from finished jobs | few, expensive jobs |
| **Random** | independent tries | many jobs **in parallel** |
| **Grid** | every combination, categorical values only | small, reproducible search |
| **Hyperband** | stops weak jobs early, moves resources to good ones | deep learning with many epochs |

- Use a **logarithmic scale** for ranges such as a learning rate from 0.0001 to 0.1.
- **Warm start** reuses earlier tuning jobs: `IDENTICAL_DATA_AND_ALGORITHM` for the same data, `TRANSFER_LEARNING` for changed data.
- Tune the few hyperparameters that matter; each extra one enlarges the search.

## When the loss won't go down
| Sign | Likely cause |
|---|---|
| Loss jumps or becomes NaN | learning rate too high, exploding gradients → lower it, clip gradients |
| Loss barely moves | learning rate too low, or **vanishing gradients** → ReLU, batch normalization, better initialization |
| Validation loss rises while training loss falls | overfitting → stop early |

**SageMaker Debugger** had built-in rules for these signs; it's closed to new customers, and AWS recommends **MLflow, TensorBoard and CloudWatch** instead.

## Combining models (ensembles)
- **Bagging**: models on random samples in parallel, averaged (Random Forest). Lowers variance.
- **Boosting**: models in sequence, each correcting the last (XGBoost). Lowers bias.
- **Stacking**: another model learns how to combine the predictions.

## Exam traps
- Overfitting → **more** regularization; underfitting → **less**.
- Many parallel jobs make Bayesian search learn less; use random search.
- Training accuracy alone never shows overfitting.

## Recap
- Compare training with validation scores before choosing a fix.
- Bayesian for few jobs, random for parallel, Hyperband for long deep learning runs.
- Bagging in parallel, boosting in sequence, stacking with a model on top.
