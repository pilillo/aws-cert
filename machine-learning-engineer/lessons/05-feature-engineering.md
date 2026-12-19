# Feature engineering: scaling, encoding, binning and text

**Why it matters:** the exam describes a column and a problem, and asks which transformation helps. A small set of rules answers most of them.

<div class="dia"><svg viewBox="0 0 640 182" role="img" aria-label="Raw columns become model-ready features: income gets a log transform, colour becomes one-hot columns, and age is standardized."><rect class="b" x="10" y="8" width="189" height="46"/><text x="22" y="27">Income</text><text x="22" y="45" class="m">long tail</text><line class="ln" x1="199" y1="31" x2="225" y2="31"/><path class="f" d="M218 27L225 31L218 35z"/><rect class="y" x="225" y="8" width="189" height="46"/><text x="237" y="27" class="ty">Log transform</text><line class="ln" x1="415" y1="31" x2="441" y2="31"/><path class="f" d="M434 27L441 31L434 35z"/><rect class="b" x="441" y="8" width="189" height="46"/><text x="453" y="27">evenly spread</text><rect class="b" x="10" y="66" width="189" height="46"/><text x="22" y="85">Colour</text><text x="22" y="103" class="m">no order</text><line class="ln" x1="199" y1="89" x2="225" y2="89"/><path class="f" d="M218 85L225 89L218 93z"/><rect class="y" x="225" y="66" width="189" height="46"/><text x="237" y="85" class="ty">One-hot encode</text><line class="ln" x1="415" y1="89" x2="441" y2="89"/><path class="f" d="M434 85L441 89L434 93z"/><rect class="b" x="441" y="66" width="189" height="46"/><text x="453" y="85">one 0/1 column each</text><rect class="b" x="10" y="124" width="189" height="46"/><text x="22" y="143">Age</text><text x="22" y="161" class="m">18 to 95</text><line class="ln" x1="199" y1="147" x2="225" y2="147"/><path class="f" d="M218 143L225 147L218 151z"/><rect class="y" x="225" y="124" width="189" height="46"/><text x="237" y="143" class="ty">Standardize</text><line class="ln" x1="415" y1="147" x2="441" y2="147"/><path class="f" d="M434 143L441 147L434 151z"/><rect class="b" x="441" y="124" width="189" height="46"/><text x="453" y="143">mean 0, deviation 1</text></svg></div>

## Numbers
- **Standardization** (z-score): subtract the mean, divide by the standard deviation. Result: mean 0, standard deviation 1. A good default.
- **Min-max normalization**: squeeze values into 0–1. One extreme value squashes all the others.
- **Robust scaling**: uses the median and quartiles, so **outliers** hardly matter.
- **Log transformation**: for long-tailed values such as income or page views.
- **Binning**: turn a number into ranges (age 0–17, 18–64, 65+) when the exact value adds noise.

Algorithms based on distance or gradients (k-means, k-NN, linear models, neural networks) need scaling. **Tree-based models such as XGBoost don't**: they only ask "is it above this value?".

## Categories
- **One-hot encoding**: one 0/1 column per value, for categories **without order** (colour).
- **Ordinal encoding**: integers for categories **with order** (small < medium < large). Using it on colours would invent an order.
- **High cardinality** (thousands of values, such as postcodes): one-hot explodes the table. Use embeddings, hashing, target encoding or grouped rare values.

## Splitting and combining
**Feature splitting** breaks a field into useful parts: a timestamp becomes hour, weekday and month. **Feature crosses** combine fields (city × hour).

## Text
**Tokenization** splits text into tokens. Classic pipelines then lowercase, remove **stop words**, stem words and count them with **TF-IDF**, which gives more weight to words that are rare across documents. Foundation models need none of that: they bring their **own tokenizer**, and removing words takes away context.

## Data leakage
**Leakage** means the model sees information it won't have at prediction time.
- Fit scalers and imputers on the **training set only**, then apply them to validation and test data.
- Remove columns filled in after the outcome (such as `cancellation_reason` when predicting cancellations).
- For time data, split by time, never at random.

A score that looks too good in testing and collapses in production is the classic sign.

## Exam traps
- Unordered categories → one-hot, not ordinal.
- Outliers present → robust scaling, not min-max.
- Training and serving must use the **same** transformation code and the same fitted values.

## Recap
- Scale for distance and gradient models; trees don't need it.
- One-hot without order, ordinal with order.
- Fit transformations on training data only.
