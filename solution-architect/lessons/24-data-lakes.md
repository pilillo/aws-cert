# Data lakes and analytics: S3, Glue, Athena, Lake Formation, EMR, Redshift

**Why it matters:** "build and secure data lakes", "transform data between formats (.csv to .parquet)" and "implement visualization strategies" are listed skills in Task 3.5.

<div class="dia"><svg viewBox="0 0 640 200" role="img" aria-label="A data lake pipeline: raw data lands in S3, Glue crawlers catalog it and Glue jobs convert it to partitioned Parquet, Lake Formation governs access, and Athena, Redshift Spectrum, EMR and Amazon Quick query and visualize it."><rect class="b" x="10" y="80" width="110" height="44"/><text x="24" y="107">S3 raw (CSV)</text><line class="ln" x1="120" y1="102" x2="160" y2="102"/><rect class="y" x="160" y="80" width="130" height="44"/><text x="172" y="100" class="ty">Glue ETL +</text><text x="172" y="117" class="ty">Data Catalog</text><line class="ln" x1="290" y1="102" x2="330" y2="102"/><rect class="b" x="330" y="80" width="140" height="44"/><rect class="g" x="330" y="80" width="6" height="44"/><text x="342" y="100">S3 curated</text><text x="342" y="117" class="m">Parquet</text><line class="ln" x1="470" y1="102" x2="500" y2="102"/><rect class="b" x="500" y="40" width="130" height="124"/><text x="512" y="64">Athena</text><text x="512" y="88">Redshift</text><text x="512" y="112">EMR</text><text x="512" y="136">Amazon Quick</text><rect class="o" x="160" y="20" width="310" height="30"/><text x="172" y="40">Lake Formation: column/row access</text></svg></div>

## The data lake on S3
Store raw data cheaply in **S3**, in open formats, and query it with many engines. Zones: **raw** (as ingested) → **curated** (cleaned, converted) → consumption.

## AWS Glue
- **Glue Data Catalog**: the central metadata store (databases, tables, schemas, partitions) used by Athena, Redshift Spectrum, EMR and Lake Formation.
- **Crawlers** scan data in S3 and other stores and create/update catalog tables automatically.
- **Glue ETL jobs** (serverless Spark) transform data — the classic answer for **CSV → Parquet** conversion, joins and cleaning. **Glue DataBrew** does visual, no-code data preparation.

## Amazon Athena
**Serverless SQL queries directly on data in S3**; you pay for the data each query scans. Make it fast and cheap by:
- using **columnar formats** (Parquet, ORC) — queries read only the needed columns;
- **partitioning** (e.g. `year=/month=/day=`) so queries skip irrelevant data;
- compressing and avoiding many tiny files.

Athena is the answer for "ad hoc SQL on S3 logs with no infrastructure".

**Federated queries**: with data source connectors, Athena can also query data that isn't in S3 (relational databases, DynamoDB and others) and join it with data-lake tables.

## AWS Lake Formation
Builds and **secures** data lakes: central **fine-grained permissions** (database, table, **column, row and cell**) on top of the Glue Data Catalog, enforced for Athena, Redshift Spectrum, EMR and Glue. Choose it for "different teams may see only some columns of the data lake", instead of juggling S3 bucket policies.

## Processing and warehousing
- **Amazon EMR**: managed Hadoop/**Spark**/Hive/Presto clusters (on EC2, EKS or serverless) for large-scale processing when you need the open-source frameworks and control. Spot instances cut cost for task nodes.
- **Amazon Redshift**: columnar **data warehouse** for fast SQL analytics on structured data (provisioned or serverless). **Redshift Spectrum** queries data in S3 without loading it.
- **Amazon OpenSearch Service**: search and log analytics with dashboards.

## Which engine?
| | Athena | Redshift | EMR | Glue ETL | OpenSearch Service |
|---|---|---|---|---|---|
| What it is | SQL queries directly on files in S3 | a data warehouse: data loaded and stored for fast SQL | managed Spark/Hadoop clusters | serverless Spark jobs that transform data | a search engine with dashboards |
| Where the data lives | stays in S3 | in Redshift (Spectrum also reads S3) | S3 (or the cluster's HDFS) | read from and written back to S3 | in the OpenSearch domain |
| Servers | none | provisioned or serverless | clusters on EC2, EKS, or serverless | none | managed domains |
| Pick it when | ad hoc SQL on S3, occasional queries | frequent BI and dashboards on structured data | open-source frameworks with full control | CSV → Parquet, cleaning, joins | full-text search, log analytics |

## Visualization
**Amazon Quick** (Quick Sight is the BI feature; it evolved from **Amazon QuickSight**) builds interactive dashboards on Athena, Redshift, RDS, S3 and more, and embeds them in apps.

## Other ingestion and sharing services
- **AWS Data Exchange**: find and subscribe to third-party datasets.
- **AWS Data Pipeline**: legacy data movement orchestration (Glue/Step Functions are preferred now).
- **Amazon AppFlow**: SaaS data into S3/Redshift.

## Exam traps
- Ad hoc SQL on S3 with no servers → Athena; heavy repeated BI on structured data → Redshift.
- Reduce Athena cost → Parquet + partitions + compression.
- Column-level access across the data lake → Lake Formation.
- Discover schemas automatically → Glue crawler; convert formats → Glue job (or Firehose conversion when streaming).
- Dashboards for business users → Amazon Quick (Quick Sight).

## Recap
- S3 is the lake; Glue catalogs and transforms; Lake Formation governs.
- Athena = serverless SQL on S3 (columnar + partitions = cheaper, faster).
- EMR for Spark/Hadoop, Redshift for warehousing, Quick for dashboards.
