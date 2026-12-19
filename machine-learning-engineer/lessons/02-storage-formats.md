# Where ML data lives: storage services and file formats

**Why it matters:** "training is slow to start", "queries scan too much" and "storage is too expensive" are all storage or format questions.

<div class="dia"><svg viewBox="0 0 640 124" role="img" aria-label="Two paths from Amazon S3 to a training job: streaming directly with fast file mode, or through FSx for Lustre when very high throughput is needed."><rect class="b" x="10" y="8" width="189" height="46"/><text x="22" y="27">Amazon S3</text><text x="22" y="45" class="m">data lake</text><line class="ln" x1="199" y1="31" x2="225" y2="31"/><path class="f" d="M218 27L225 31L218 35z"/><rect class="y" x="225" y="8" width="189" height="46"/><text x="237" y="27" class="ty">Fast file mode</text><text x="237" y="45" class="ty">stream, no copy</text><line class="ln" x1="415" y1="31" x2="441" y2="31"/><path class="f" d="M434 27L441 31L434 35z"/><rect class="b" x="441" y="8" width="189" height="46"/><text x="453" y="27">Training job</text><rect class="b" x="10" y="66" width="189" height="46"/><text x="22" y="85">Amazon S3</text><text x="22" y="103" class="m">data lake</text><line class="ln" x1="199" y1="89" x2="225" y2="89"/><path class="f" d="M218 85L225 89L218 93z"/><rect class="y" x="225" y="66" width="189" height="46"/><text x="237" y="85" class="ty">FSx for Lustre</text><text x="237" y="103" class="ty">very fast files</text><line class="ln" x1="415" y1="89" x2="441" y2="89"/><path class="f" d="M434 85L441 89L434 93z"/><rect class="b" x="441" y="66" width="189" height="46"/><text x="453" y="85">Training job</text><text x="453" y="103" class="m">many GPUs</text></svg></div>

## Picking the storage
| Need | Choose |
|---|---|
| Cheap, durable, huge data lake | **Amazon S3** |
| Very fast shared files for GPU clusters, linked to an S3 bucket | **Amazon FSx for Lustre** |
| Shared files for many instances, grows by itself | **Amazon EFS** |
| A disk for one instance | **Amazon EBS** |
| Single-digit-millisecond lookups by key | **Amazon DynamoDB** |
| SQL analytics on a warehouse | **Amazon Redshift** |

S3 supports at least **3,500 writes or 11,000 reads per second per prefix** (older material says 5,500 reads) and scales up as traffic grows. If uploads are throttled, spread objects over more prefixes. Use **multipart upload** for objects of 100 MB or more.

## File formats
- **CSV / JSON**: row by row, readable, big. Fine for small data and exchange.
- **Apache Parquet / ORC**: **columnar** and compressed. A query that needs 3 of 200 columns reads only those 3, so it's faster and cheaper in Athena, Redshift Spectrum and Spark.
- **JSON Lines**: one JSON object per line. The standard for FM fine-tuning and batch inference files.
- **RecordIO / TFRecord**: many small records packed into a few large files, good for images in deep learning.

**Partitioning** data in S3 by a column you filter on (such as `date=2026-12-01/`) lets queries skip whole folders.

## How training jobs read from S3
- **File mode**: copies the full dataset to the instance before training starts. Simple, slow to start with big data.
- **Fast file mode**: shows S3 objects as local files and **streams them on demand**, so training starts without waiting for the download. Best when data is read sequentially.
- **Pipe mode**: the older streaming mode, largely replaced by fast file mode.

## Exam traps
- Millions of tiny files hurt Spark, Athena and training. Combine them into fewer, larger files.
- "Analysts query a few columns of a wide table" → Parquet or ORC, not JSON.
- "GPUs sit idle waiting for data from S3" → fast file mode or FSx for Lustre, not a bigger GPU.

## Recap
- S3 is the data lake; FSx for Lustre adds speed on top of it.
- Columnar formats for analytics, JSON Lines for FM data.
- Fast file mode streams; file mode downloads first.
