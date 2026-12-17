# Protecting data: S3 security, Object Lock, backups and detective services

**Why it matters:** data-protection questions ask how to keep data private, immutable, recoverable and compliant — and which service *finds* problems.

<div class="dia"><svg viewBox="0 0 640 180" role="img" aria-label="Layers that protect an S3 object: Block Public Access, bucket policy, encryption, versioning and Object Lock, with Macie scanning for sensitive data."><rect class="b" x="10" y="20" width="620" height="30"/><rect class="r" x="10" y="20" width="6" height="30"/><text x="22" y="40">Block Public Access (account / bucket)</text><rect class="b" x="40" y="56" width="560" height="30"/><text x="52" y="76">Bucket policy + IAM (who), conditions: TLS, VPC endpoint, org</text><rect class="b" x="70" y="92" width="500" height="30"/><text x="82" y="112">Encryption: SSE-S3 (default) / SSE-KMS / DSSE-KMS / SSE-C</text><rect class="y" x="100" y="128" width="440" height="30"/><text x="112" y="148" class="ty">Versioning + Object Lock (WORM) + replication</text></svg></div>

## Keeping S3 data private
- **S3 Block Public Access** overrides any policy or ACL that would make data public. Turn it on at account level unless a bucket must be public.
- **Bucket policies** (resource-based) decide who can access the bucket. Useful conditions: `aws:SecureTransport` (deny non-TLS requests), `aws:SourceVpce` (only through a VPC endpoint), `aws:PrincipalOrgID` (only your organization).
- **Presigned URLs** give temporary access to one object to someone with no AWS credentials, signed with the creator's permissions and valid until they expire.
- For websites, serve S3 through **CloudFront with origin access control (OAC)** so the bucket stays private.

## Encryption at rest in S3
All new objects are encrypted: **SSE-S3** is the default. Choose **SSE-KMS** to control and audit key use with KMS, **DSSE-KMS** for two layers of encryption, **SSE-C** when you supply the key with each request, or **client-side encryption** when data must be encrypted before it leaves your application.

**Resource policies on the receiving side**: S3 can only publish event notifications to an SQS queue, SNS topic or Lambda function if that destination's resource policy (queue policy, topic policy, function policy) grants S3 permission. The same pattern applies when SNS writes to SQS or another account sends messages: the **SQS access policy** must allow it. SQS encrypts messages at rest with SQS-managed keys (SSE-SQS) or KMS keys (SSE-KMS).

## Immutability: versioning and Object Lock
- **Versioning** keeps every version of an object; a delete adds a *delete marker* instead of removing data. Protects against accidental deletes and overwrites. **MFA Delete** adds a second factor for permanently deleting versions.
- **S3 Object Lock** stores objects in a **write-once-read-many (WORM)** model (requires versioning):
  - **Governance mode**: users with a special permission can still delete or shorten retention.
  - **Compliance mode**: **nobody**, including the root user, can delete the version or shorten retention until it expires.
  - **Legal hold**: no expiry; stays until removed.

## Replication and backups
- **S3 replication**: **Cross-Region Replication (CRR)** for DR, latency or compliance copies in another Region; **Same-Region Replication (SRR)** to aggregate logs or keep a copy in another account. Both require **versioning on source and destination**, and replicate new objects (use S3 Batch Replication for existing ones).
- **AWS Backup** centralizes backup policies (plans, schedules, retention, cross-Region and cross-account copies) for EBS, RDS, Aurora, DynamoDB, EFS, FSx, S3 and more. **Backup Vault Lock** makes backups immutable.

## Services that find problems
| Service | Finds |
|---|---|
| **Amazon Macie** | sensitive data (PII, credentials) in **S3** |
| **Amazon GuardDuty** | threats from logs: compromised instances, unusual API calls |
| **Amazon Inspector** | software vulnerabilities in EC2, containers, Lambda |
| **AWS Config** | resource configuration history and non-compliant settings |
| **AWS CloudTrail** | who made which API call, when, from where |
| **VPC Flow Logs** | IP traffic to and from network interfaces, accepted or rejected |
| **AWS Security Hub** | aggregated security findings and best-practice checks |
| **Amazon Detective** | root-cause investigation of findings |
| **AWS Artifact** | AWS compliance reports (SOC, PCI) to download |

## Exam traps
- "Must not be deleted by anyone, even root, for 7 years" → Object Lock **compliance** mode.
- Replication needs versioning on both buckets; existing objects need Batch Replication.
- Find PII in S3 → Macie. Who deleted the bucket → CloudTrail. Is encryption enabled on every volume → Config rule.
- Temporary download link for an outside user → presigned URL, not a public bucket.

## Recap
- Block Public Access + bucket policies with conditions keep S3 private.
- Versioning + Object Lock (compliance mode) give true immutability; replication and AWS Backup give recoverability.
- Macie (sensitive data), GuardDuty (threats), Inspector (vulnerabilities), Config (configuration), CloudTrail (API activity).
