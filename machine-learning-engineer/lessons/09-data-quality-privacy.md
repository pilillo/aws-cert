# Data quality, cleaning and masking

**Why it matters:** models repeat whatever is wrong in their data. The exam asks how to find problems, how to fix them, and how to keep personal data out.

<div class="dia"><svg viewBox="0 0 640 90" role="img" aria-label="Data passes a quality gate: rules are checked, good records go to training and failing records are set aside for review."><rect class="b" x="10" y="8" width="189" height="46"/><text x="22" y="27">Raw data</text><text x="22" y="45" class="m">S3</text><line class="ln" x1="199" y1="31" x2="225" y2="31"/><path class="f" d="M218 27L225 31L218 35z"/><rect class="y" x="225" y="8" width="189" height="46"/><text x="237" y="27" class="ty">Quality rules</text><text x="237" y="45" class="ty">Glue, DataBrew</text><line class="ln" x1="415" y1="31" x2="441" y2="31"/><path class="f" d="M434 27L441 31L434 35z"/><rect class="b" x="441" y="8" width="189" height="46"/><rect class="g" x="441" y="8" width="6" height="46"/><text x="453" y="27">Pass</text><text x="453" y="45" class="m">mask, then train</text><text x="10" y="80" class="m">Records that fail are set aside and raise an alert, they don&#x27;t reach training</text></svg></div>

## Checking quality automatically
- **AWS Glue Data Quality**: rules written in **DQDL**, for example `IsComplete "order-id"` or `IsUnique "order-id"`. It can **recommend rules** from your data and use ML to **detect anomalies**. Runs on Data Catalog tables and inside Glue jobs.
- **DataBrew**: **rulesets** checked by a profile job, without code. Profiles show missing values, outliers and correlations.

Put the check **in the pipeline**, so bad data stops before training starts.

## Cleaning
**Missing values**
- Numeric, few missing: **median** if there are outliers, mean otherwise.
- Categorical: the most frequent value, or a category "unknown".
- Depends on other columns: predict it with a model (k-NN or regression).
- Missing for a reason? Add a "was missing" 0/1 column.
- Mostly empty column: drop it.

**Outliers**: first ask whether they're errors or real. Remove a 250-year-old customer; keep the real fraud case. Detect with z-scores, the interquartile range or **Random Cut Forest**.

**Duplicates**: exact ones are easy to drop. Use **FindMatches** for near-duplicates. Duplicates that land in both training and test sets make scores look better than they are.

## Protecting personal data (PII)
| Where | Tool |
|---|---|
| Find sensitive data in S3 buckets | **Amazon Macie** |
| Detect or redact PII in text | **Amazon Comprehend** |
| Detect PII columns in ETL | **Glue Detect PII** transform, DataBrew |
| Remove PII from call transcripts | **Amazon Transcribe** redaction |
| Limit columns, rows or cells per user | **AWS Lake Formation** |
| Block or mask PII in prompts and answers | **Bedrock Guardrails** |

**Masking** or **redaction** hides a value. **Tokenization** swaps it for a token that can be reversed with a key or vault. **Anonymization** means a person can't be identified again, even by combining columns such as postcode and birth date.

## Data for foundation models
Check prompt–response pairs for empty, cut-off or contradicting answers, and screen them for toxic content, for example with the **ApplyGuardrail** API, which checks any text without calling a model.

## Exam traps
- Macie **finds** sensitive data in S3; it doesn't rewrite your files.
- Income with billionaires → impute with the median, not the mean.
- Mask data **before** training. A model can memorise what it has seen.

## Recap
- Glue Data Quality (DQDL) or DataBrew rules as a gate in the pipeline.
- Median for skewed numbers; investigate outliers before deleting them.
- Macie finds, Comprehend redacts, Lake Formation restricts.
