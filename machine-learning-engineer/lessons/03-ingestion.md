# Getting data in: batch, streaming and troubleshooting

**Why it matters:** the guide lists Kinesis, Flink and Kafka by name. The questions ask which one fits, and how to fix a stream that can't keep up.

<div class="dia"><svg viewBox="0 0 640 124" role="img" aria-label="Events flow into Kinesis Data Streams or Amazon MSK, are processed by Managed Service for Apache Flink, and can be delivered to S3 by Amazon Data Firehose."><rect class="b" x="10" y="8" width="136" height="46"/><text x="22" y="27">Producers</text><text x="22" y="45" class="m">apps, sensors</text><line class="ln" x1="146" y1="31" x2="172" y2="31"/><path class="f" d="M164 27L172 31L164 35z"/><rect class="y" x="172" y="8" width="136" height="46"/><text x="184" y="27" class="ty">Data Streams</text><text x="184" y="45" class="ty">or Amazon MSK</text><line class="ln" x1="307" y1="31" x2="333" y2="31"/><path class="f" d="M326 27L333 31L326 35z"/><rect class="b" x="333" y="8" width="136" height="46"/><text x="345" y="27">Flink</text><text x="345" y="45" class="m">windows, joins</text><line class="ln" x1="468" y1="31" x2="494" y2="31"/><path class="f" d="M488 27L494 31L488 35z"/><rect class="b" x="494" y="8" width="136" height="46"/><text x="506" y="27">Feature store</text><text x="506" y="45" class="m">or S3</text><rect class="b" x="10" y="66" width="189" height="46"/><text x="22" y="85">Producers</text><text x="22" y="103" class="m">apps, logs</text><line class="ln" x1="199" y1="89" x2="225" y2="89"/><path class="f" d="M218 85L225 89L218 93z"/><rect class="y" x="225" y="66" width="189" height="46"/><text x="237" y="85" class="ty">Data Firehose</text><text x="237" y="103" class="ty">load and convert</text><line class="ln" x1="415" y1="89" x2="441" y2="89"/><path class="f" d="M434 85L441 89L434 93z"/><rect class="b" x="441" y="66" width="189" height="46"/><text x="453" y="85">Amazon S3</text><text x="453" y="103" class="m">Parquet files</text></svg></div>

## The streaming family
- **Kinesis Data Streams**: stores an ordered stream that several consumers can read and **replay**. Records are kept **24 hours by default, up to 365 days**.
- **Amazon Data Firehose**: the easy way to **load** streams into S3, Redshift or OpenSearch. It can call a **Lambda** function to transform records and **convert JSON to Parquet or ORC**. No replay.
- **Managed Service for Apache Flink**: runs code on streams in SQL, Java, Scala or Python: rolling averages, joins, anomaly detection over time windows.
- **Amazon MSK**: managed **Apache Kafka**. Choose it when the team already uses Kafka tools.
- **Kinesis Video Streams**: live video from cameras, for Rekognition or your own models.

## When a stream can't keep up
With **provisioned** capacity, each shard takes **1 MB or 1,000 records per second in** and gives **2 MB per second out**, shared by all its readers.

| Symptom | Fix |
|---|---|
| Writes throttled on every shard | add shards, or switch to **on-demand** mode |
| Writes throttled on one shard only (a **hot shard**) | use a **partition key** with many different values |
| Several consumers slow each other down | **enhanced fan-out**: 2 MB per second per shard for each consumer |

## Batch sources
- **DynamoDB export to S3** uses point-in-time recovery and **doesn't consume read capacity**, so the live table isn't slowed. Scanning the table would be.
- **Zero-ETL integrations** copy data continuously without a pipeline to maintain, for example DynamoDB to OpenSearch Service.
- **AWS DataSync** moves files from on-premises storage to S3, EFS or FSx.
- **AWS Glue crawlers** look at files in S3 and register tables in the **Data Catalog**, so Athena, Glue and EMR can query them.

## Exam traps
- "Least effort to deliver a stream to S3 in Parquet" → Firehose, not a custom consumer.
- "Several applications read the same events, and one must re-read yesterday's" → Data Streams, not Firehose.
- "Five-minute sliding average on a stream" → Flink.

## Recap
- Streams store and replay; Firehose delivers; Flink computes; MSK is Kafka.
- Shard limits: 1 MB/s or 1,000 records/s in, 2 MB/s out.
- Export DynamoDB through point-in-time recovery, not scans.
