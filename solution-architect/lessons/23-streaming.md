# Streaming data: Kinesis Data Streams, Data Firehose and MSK

**Why it matters:** Task 3.5 asks you to design streaming architectures and pick ingestion configurations by frequency, size and speed.

<div class="dia"><svg viewBox="0 0 640 190" role="img" aria-label="Producers write records into a Kinesis data stream made of shards. Several consumers read the same data independently. Data Firehose loads data into destinations like S3, Redshift and OpenSearch with buffering."><rect class="b" x="10" y="70" width="110" height="44"/><text x="24" y="97">Producers</text><line class="ln" x1="120" y1="92" x2="170" y2="92"/><rect class="y" x="170" y="40" width="170" height="104"/><text x="186" y="64" class="ty">Data stream</text><rect class="b" x="186" y="74" width="138" height="18"/><text x="194" y="88" class="m">shard 1</text><rect class="b" x="186" y="98" width="138" height="18"/><text x="194" y="112" class="m">shard 2</text><line class="ln" x1="340" y1="70" x2="420" y2="50"/><line class="ln" x1="340" y1="110" x2="420" y2="130"/><rect class="b" x="420" y="30" width="200" height="40"/><rect class="g" x="420" y="30" width="6" height="40"/><text x="432" y="55">Lambda / KCL apps</text><rect class="b" x="420" y="112" width="200" height="40"/><rect class="g" x="420" y="112" width="6" height="40"/><text x="432" y="137">Firehose → S3</text></svg></div>

## Kinesis Data Streams (KDS)
A durable, ordered stream for **real-time** processing by **several consumers** that can **replay** data.
- Data is split into **shards** by **partition key**; order is kept **within a shard**.
- Each shard supports up to **1 MB/s or 1,000 records/s of writes** and **2 MB/s of reads**. More throughput → more shards (provisioned mode) or **on-demand mode**, which manages shards for you.
- **Retention**: **24 hours by default, up to 365 days**. Consumers can re-read within that window — unlike SQS, where a message is gone once deleted.
- **Enhanced fan-out** gives each consumer its own read throughput per shard.
- Consumers: Lambda, the Kinesis Client Library, Managed Service for Apache Flink, Firehose.

## Amazon Data Firehose (formerly Kinesis Data Firehose)
The easiest way to **load** streaming data into destinations — **S3, Redshift, OpenSearch, Splunk, HTTP endpoints** and more — fully managed, scaling automatically.
- **Buffers** by size or time before delivery → **near real time**, not real time.
- Can **transform** records with Lambda and **convert formats** (JSON → Parquet/ORC) on the way into S3.
- No replay, no custom consumers: it's a delivery pipe.

## Amazon MSK
**Managed Streaming for Apache Kafka**: managed Kafka clusters (or MSK Serverless). Choose it when the application already uses **Kafka APIs** or needs Kafka features; choose Kinesis for an AWS-native, simpler service.

## Amazon Managed Service for Apache Flink
Runs **Apache Flink** applications that process streams in real time (windowed aggregations, anomaly detection) reading from Kinesis Data Streams or MSK — when the question needs SQL-like or code-based analysis *on* the stream rather than just delivery.

## Amazon Kinesis Video Streams
Ingests and stores **video** (and audio) from cameras for playback and analysis, e.g. with Rekognition.

## Side by side
| | Kinesis Data Streams | Data Firehose | Amazon MSK | SQS |
|---|---|---|---|---|
| What it is | a stream your own consumers read | a delivery pipe into S3, Redshift, OpenSearch… | managed Apache Kafka | a queue |
| Speed | real time | near real time (buffers first) | real time | as fast as consumers pull |
| Replay old data? | yes, within retention (24 h default, up to 365 days) | no | yes, within Kafka retention | no: a message is gone once deleted |
| Who reads | several consumers, each sees everything | nobody: it writes to the destination | Kafka consumers | one group of workers |
| You manage | shards (or on-demand mode) | nothing | the cluster (or MSK Serverless) | nothing |

## Picking an ingestion pattern
| Requirement | Choice |
|---|---|
| Real-time processing, multiple consumers, replay | Kinesis Data Streams |
| Load streaming data into S3/Redshift/OpenSearch with least effort | Data Firehose |
| Existing Kafka producers/consumers | Amazon MSK |
| Decouple work items for one consumer group, no replay | SQS |
| Clickstream to a data lake in Parquet | Firehose with format conversion → S3 |

Secure ingestion endpoints with IAM, KMS encryption, and **VPC interface endpoints** so producers in private subnets don't need the internet.

## Exam traps
- "Real time" with custom processing → Data Streams; "near real time" delivery to S3/Redshift → Firehose.
- Throttling (`ProvisionedThroughputExceeded`) → add shards, use on-demand mode, or fix a hot partition key.
- Ordering per customer → partition key = customer ID.
- Need to reprocess yesterday's data → Data Streams with enough retention (Firehose can't replay).

## Recap
- KDS: shards (1 MB/s or 1,000 records/s in, 2 MB/s out each), 24 h default retention up to 365 days, replay.
- Firehose: managed, buffered, near-real-time delivery with transforms and Parquet conversion.
- MSK for Kafka; Kinesis Video Streams for video.
