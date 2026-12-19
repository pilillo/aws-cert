# Securing access, networks and pipelines

**Why it matters:** security questions have a pattern: use a role, give it only what it needs, keep traffic private, encrypt, and log.

<div class="dia"><svg viewBox="0 0 640 124" role="img" aria-label="A user passes an execution role to SageMaker, and SageMaker uses that role to read one S3 bucket and decrypt with one KMS key."><rect class="b" x="10" y="8" width="189" height="46"/><text x="22" y="27">Data scientist</text><text x="22" y="45" class="m">iam:PassRole</text><line class="ln" x1="199" y1="31" x2="225" y2="31"/><path class="f" d="M218 27L225 31L218 35z"/><rect class="y" x="225" y="8" width="189" height="46"/><text x="237" y="27" class="ty">Execution role</text><line class="ln" x1="415" y1="31" x2="441" y2="31"/><path class="f" d="M434 27L441 31L434 35z"/><rect class="b" x="441" y="8" width="189" height="46"/><text x="453" y="27">S3 bucket</text><text x="453" y="45" class="m">one prefix</text><rect class="y" x="10" y="66" width="189" height="46"/><text x="22" y="85" class="ty">Execution role</text><line class="ln" x1="199" y1="89" x2="225" y2="89"/><path class="f" d="M218 85L225 89L218 93z"/><rect class="b" x="225" y="66" width="189" height="46"/><text x="237" y="85">KMS key</text><text x="237" y="103" class="m">decrypt</text><rect class="b" x="441" y="66" width="189" height="46"/><text x="453" y="85">CloudTrail</text><text x="453" y="103" class="m">records calls</text></svg></div>

## Who may do what
- The **execution role** is what a SageMaker job or endpoint uses to reach S3, ECR and logs. The **user's** permissions are separate.
- To start a job with a role, the user needs **`iam:PassRole`** for it. Limit which roles can be passed.
- **Least privilege**: one role per workload, with named buckets and actions, not `s3:*`.
- **IAM Access Analyzer** finds resources shared outside and permissions nobody uses.

## Which credentials for Bedrock?
| Caller | Use |
|---|---|
| App on AWS (Lambda, ECS, EC2) | its **IAM role**: temporary, automatic |
| Tool that only accepts a bearer token, production | **short-term** Bedrock API key: **up to 12 hours** |
| Quick exploration | **long-term** Bedrock API key |
| Password or key for an outside service | **AWS Secrets Manager**, with rotation |

## Keep traffic private
- **Interface endpoints (PrivateLink)** for Bedrock and SageMaker APIs, **gateway endpoint** for S3.
- **Network isolation**: the container gets **no outbound network access** at all, not even to S3. SageMaker itself still moves the data in and out.
- **Security groups** limit who can connect.

## Encrypt
At rest with **AWS KMS** (customer managed keys when you must control or audit the key), in transit with TLS. For distributed training, **inter-container traffic encryption** protects traffic between nodes; it can make training slower.

## Protect the pipeline
- **Amazon Inspector**: continuous scans for known vulnerabilities in **ECR images, Lambda functions, EC2 instances** and, with Code Security, source code.
- **Amazon CodeGuru Reviewer**: code review. No new repository associations since **7 November 2025**; AWS points to Amazon Q Developer and Inspector. The exam guide still names it.
- **ECR tag immutability** stops someone replacing a tested image.

## Record and check
- **CloudTrail**: who called which API and when. **Data events** (such as S3 object reads) must be switched on.
- **AWS Config**: is the resource configured correctly, and what changed? Rules such as "endpoint must use a KMS key".

## Fixing AccessDenied
Check in this order: which **principal** was denied → its IAM policy → an **explicit deny** or SCP → the bucket or endpoint policy → the **KMS key policy**. Reading S3 objects encrypted with a customer key also needs `kms:Decrypt`.

## Exam traps
- `not authorized to perform: iam:PassRole` → fix the **user's** policy, not the execution role.
- CloudTrail = who did it; Config = what state is it in.
- Network isolation is stricter than a VPC.

## Recap
- Roles, not keys. Short-term, not long-term.
- PrivateLink for APIs, gateway endpoint for S3, KMS for data.
- Inspector scans, CloudTrail records, Config checks.
