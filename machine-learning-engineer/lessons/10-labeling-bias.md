# Labeling, class imbalance and bias

**Why it matters:** a fraud model that always says "no fraud" is 99.9% accurate and useless. Imbalance and bias are guaranteed exam topics.

<div class="dia"><svg viewBox="0 0 640 66" role="img" aria-label="A training set with very few fraud cases is rebalanced by creating synthetic minority examples, while the test set keeps the real proportions."><rect class="b" x="10" y="8" width="136" height="46"/><text x="22" y="27">99% normal</text><text x="22" y="45" class="m">1% fraud</text><line class="ln" x1="146" y1="31" x2="172" y2="31"/><path class="f" d="M164 27L172 31L164 35z"/><rect class="y" x="172" y="8" width="136" height="46"/><text x="184" y="27" class="ty">Rebalance</text><text x="184" y="45" class="ty">SMOTE, weights</text><line class="ln" x1="307" y1="31" x2="333" y2="31"/><path class="f" d="M326 27L333 31L326 35z"/><rect class="b" x="333" y="8" width="136" height="46"/><text x="345" y="27">Train</text><line class="ln" x1="468" y1="31" x2="494" y2="31"/><path class="f" d="M488 27L494 31L488 35z"/><rect class="b" x="494" y="8" width="136" height="46"/><rect class="r" x="494" y="8" width="6" height="46"/><text x="506" y="27">Test</text><text x="506" y="45" class="m">real shares</text></svg></div>

## Getting labels
Humans label data, several people per item, and their answers are **consolidated** into one label. More workers per item means better labels at a higher cost. Workers can be the public (**Mechanical Turk**), a **vendor**, or your own **private** workforce, which is the choice for confidential data.

**Active learning** lets a model label the easy items and sends only uncertain ones to people. **Amazon SageMaker Ground Truth** provides all of this (its automated labeling needs at least **1,250 objects**, with 5,000 recommended).

> **What changed:** Ground Truth, Clarify and Amazon A2I are **no longer open to new customers**; existing customers keep using them. Exams can lag behind such changes, so know the names and, above all, the concepts.

## Class imbalance
When one class is rare:
- **Oversample** the rare class, or **undersample** the common one (this loses data).
- **SMOTE** creates **synthetic** minority examples between real neighbours.
- **Class weights** make mistakes on the rare class cost more (`scale_pos_weight` in XGBoost).
- For images, **augment**: flip, rotate, crop. For text: paraphrase or back-translate.
- Judge with **precision, recall or F1**, never accuracy alone.

Rebalance **only the training set**. Validation and test data must look like the real world.

## Splitting well
**Shuffle** so order doesn't matter, except for time series. Use a **stratified** split to keep class proportions equal in each set. Keep all the records of one patient or customer in **one** set.

## Measuring bias before training
Bias metrics compare groups, called **facets** (age group, region):

| Metric | Question it answers |
|---|---|
| **Class imbalance (CI)** | does one group have far more samples? Ranges from −1 to 1; near 0 is balanced |
| **Difference in proportions of labels (DPL)** | does one group get positive labels more often? |
| **KL / JS divergence** | how different are the label distributions? |

The same idea applies to text and images: count examples per language, skin tone, lighting or dialect, and collect more where a group is thin. Bias can also come from *how* data was collected (**sampling bias**) or from labelers' habits.

## Exam traps
- CI is about **how many samples**, DPL about **labels**. Neither needs a trained model.
- Balancing the test set hides real performance.
- Medical or confidential images → private workforce, not Mechanical Turk.

## Recap
- Rebalance training data only; judge with precision and recall.
- CI compares counts, DPL compares positive labels.
- Fix thin groups with more or augmented data, then measure again.
