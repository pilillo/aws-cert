# Transforming data: Glue, DataBrew, EMR and Data Wrangler

**Why it matters:** several AWS tools do the same job. The question always contains the hint: *no code*, *serverless*, *existing Spark cluster*, *data scientist in SageMaker*.

<div class="dia"><svg viewBox="0 0 640 124" role="img" aria-label="Choosing a transformation tool by who does the work: visual tools for analysts and data scientists, code-based tools for engineers."><rect class="y" x="10" y="8" width="297" height="46"/><text x="22" y="27" class="ty">DataBrew</text><text x="22" y="45" class="ty">no code, analysts</text><rect class="y" x="333" y="8" width="297" height="46"/><text x="345" y="27" class="ty">Data Wrangler</text><text x="345" y="45" class="ty">visual, in Canvas</text><rect class="b" x="10" y="66" width="189" height="46"/><text x="22" y="85">AWS Glue</text><text x="22" y="103" class="m">serverless Spark</text><rect class="b" x="225" y="66" width="189" height="46"/><text x="237" y="85">Amazon EMR</text><text x="237" y="103" class="m">full Spark control</text><rect class="b" x="441" y="66" width="189" height="46"/><text x="453" y="85">AWS Lambda</text><text x="453" y="103" class="m">small, per event</text></svg></div>

## Who uses what
- **AWS Glue**: serverless **Spark** jobs for extract, transform and load (ETL). You write or generate code and pay while it runs.
- **AWS Glue DataBrew**: a visual tool with **over 250 ready-made transformations**, **no code**. Steps are saved as a reusable **recipe**. It also profiles data and masks personal information.
- **SageMaker Data Wrangler**: visual data preparation for data scientists, now part of **SageMaker Canvas**. Analyses, transforms and export to a pipeline or Feature Store.
- **Amazon EMR**: managed Spark, Hive and Hadoop clusters with full control of versions and tuning. Best for very large or existing Spark work.
- **SageMaker Processing jobs**: run your own script (scikit-learn, Spark) for pre-processing or evaluation on managed instances that stop when finished.
- **AWS Lambda**: small transformations per event, up to 30 minutes (older study material says 15).

## Glue features worth knowing
- **Job bookmarks** remember what was already processed, so a nightly job handles **only new data**.
- **Grouping** small input files stops the Spark driver running out of memory when there are very many of them.
- **FindMatches** uses ML to find records that describe the same thing even when no key matches: **fuzzy deduplication**.
- **Streaming ETL jobs** process data in windows, **100 seconds by default**.

## EMR nodes and Spot
The **primary** node manages the cluster, **core** nodes store data in HDFS and run tasks, **task** nodes only run tasks. Losing a task node loses no data, so put **Spot** Instances there. Keep primary and core nodes On-Demand when the data matters.

## Merging sources
Join tables in Glue or Spark on a shared key. Check that keys have the same type and format first: `"00123"` and `123` don't match. For events, join on the time the event **happened**, not when it arrived.

## Exam traps
- "Business analysts, no code" → DataBrew. "Data scientists inside SageMaker" → Data Wrangler.
- "Job reprocesses all the old files each night" → turn on job bookmarks.
- "The company already has Spark scripts and needs custom cluster settings" → EMR.

## Recap
- Glue = serverless Spark; DataBrew and Data Wrangler = visual; EMR = control.
- Bookmarks for new data only; FindMatches for fuzzy duplicates.
- Spot goes on EMR task nodes.
