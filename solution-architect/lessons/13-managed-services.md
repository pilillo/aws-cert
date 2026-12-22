# Purpose-built managed services: AI, transfer, batch and hybrid compute

**Why it matters:** the outline asks you to use "purpose-built AWS services" and "managed services with appropriate use cases". Many questions are won simply by recognizing which managed service already does the job.

## Ready-made AI services (no ML expertise needed)
| Requirement | Service |
|---|---|
| Sentiment, entities, key phrases in text | **Amazon Comprehend** |
| Text → lifelike speech | **Amazon Polly** |
| Speech → text (call recordings, subtitles) | **Amazon Transcribe** |
| Translate text between languages | **Amazon Translate** |
| Faces, objects, unsafe content in images/video | **Amazon Rekognition** |
| Text, forms and tables from scanned documents | **Amazon Textract** |
| Chatbots and voice bots | **Amazon Lex** |
| Medical information and PHI in clinical text | **Amazon Comprehend Medical** |
| Personalized product recommendations | **Amazon Personalize** |
| Search across company documents | **Amazon Kendra** (no longer open to new customers) |
| Build, train and deploy your *own* models | **Amazon SageMaker AI** |
| Ingest video from cameras for analysis | **Amazon Kinesis Video Streams** |

Rule of thumb: if a managed AI service does the task, it beats training a model on SageMaker AI for "least effort".

## Compute that fits special shapes
- **AWS Batch**: runs large numbers of batch jobs on EC2 or Fargate (including Spot), managing queues and scaling. Long-running, compute-heavy jobs that don't fit Lambda.
- **AWS Elastic Beanstalk**: upload code, and it provisions EC2, load balancer and Auto Scaling for you — "deploy a web app quickly without managing infrastructure", while keeping access to the instances.
- **Amazon EMR**: managed Hadoop/Spark clusters for big-data processing (analytics lesson).

## Hybrid and edge compute
- **AWS Outposts**: AWS racks installed **in your data center**, running EC2, EBS, ECS, RDS locally — for low latency to on-premises systems or data that must stay on site.
- **AWS Wavelength**: AWS compute inside **5G telecom networks** for ultra-low-latency mobile apps.
- **AWS Local Zones**: AWS infrastructure near large cities for single-digit-millisecond latency.
- **VMware Cloud on AWS**: run existing VMware workloads on AWS without converting them.

| | Outposts | Local Zones | Wavelength |
|---|---|---|---|
| Where the hardware sits | **your** data center | an AWS site in a large city | inside a telecom provider's **5G network** |
| Who it's close to | your on-premises systems and data | users in that city | mobile devices on that 5G network |
| Pick it when | data must stay on site, or low latency to on-premises systems | single-digit-millisecond latency for users in a metro area | ultra-low latency for mobile/5G apps |

## Managed file transfer and app integration
- **AWS Transfer Family**: managed **SFTP, FTPS, FTP and AS2** endpoints that store files directly in S3 or EFS. "Partners upload files by SFTP; we don't want to run servers" → Transfer Family.
- **Amazon AppFlow**: move data between SaaS apps (Salesforce, ServiceNow...) and AWS without code.
- **AWS Amplify**: build and host full-stack web and mobile front ends.
- **AWS Data Exchange**: find and **subscribe to third-party data sets** and use them directly in AWS.
- **AWS Serverless Application Repository (SAR)**: find, deploy and **publish serverless applications**, shared publicly or privately within your organization.
- **AWS Data Pipeline** (an older data-movement scheduler) is **no longer available to new customers**; AWS recommends AWS Glue, Step Functions or Amazon MWAA instead.
- **AWS Device Farm**: test apps on real mobile devices and browsers.
- **Amazon SES**: send transactional and marketing email from applications. (Amazon Pinpoint, the older engagement service, reached end of support on October 30, 2026.)

## Making legacy apps more reliable without changing them
When code changes aren't possible:
- Put the app behind an **ALB** with health checks and an **Auto Scaling group** (even min=max=1 replaces a failed instance automatically).
- Move the database to **RDS Multi-AZ**; add **RDS Proxy** to survive failovers more smoothly.
- Use **Route 53 health checks** and failover records.
- Use **EFS** for shared files instead of a single server's disk.

## Exam traps
- Extract text and tables from invoices → Textract (Rekognition reads text in images but doesn't understand forms).
- Customer-call sentiment → Transcribe (speech to text) then Comprehend (sentiment).
- On-premises low latency with AWS APIs → Outposts; 5G edge → Wavelength.
- SFTP into S3 without servers → Transfer Family.

## Recap
- Prefer a purpose-built managed service over building it yourself.
- AI: Comprehend, Polly, Transcribe, Translate, Rekognition, Textract, Lex; SageMaker AI for custom models.
- Hybrid: Outposts (on-premises), Wavelength (5G), Local Zones (near cities).
