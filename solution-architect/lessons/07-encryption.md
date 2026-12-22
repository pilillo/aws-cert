# Encryption and secrets: KMS, CloudHSM, ACM, Secrets Manager

**Why it matters:** "encrypt at rest", "encrypt in transit", "rotate the credentials" and "who controls the keys" appear in a large share of security questions.

<div class="dia"><svg viewBox="0 0 640 190" role="img" aria-label="Envelope encryption: a KMS key, which never leaves KMS, encrypts a data key; the data key encrypts the data; the encrypted data key is stored next to the encrypted data."><rect class="y" x="10" y="70" width="170" height="50"/><text x="22" y="92" class="ty">KMS key</text><text x="22" y="110" class="ty">(never leaves KMS)</text><line class="ln" x1="180" y1="95" x2="230" y2="95"/><rect class="b" x="230" y="70" width="130" height="50"/><text x="246" y="100">data key</text><line class="ln" x1="360" y1="95" x2="440" y2="95"/><rect class="b" x="440" y="40" width="190" height="44"/><rect class="g" x="440" y="40" width="6" height="44"/><text x="452" y="67">encrypted data</text><rect class="b" x="440" y="100" width="190" height="44"/><text x="452" y="127">encrypted data key</text><text x="160" y="160" class="m">KMS encrypts the data key; the data key encrypts your data</text></svg></div>

## AWS KMS
**AWS Key Management Service** creates and controls encryption keys and is integrated with most services (S3, EBS, RDS, DynamoDB, Lambda...). Services use **envelope encryption**: KMS encrypts a small **data key**, the data key encrypts the data.

Key types by who manages them:
- **AWS owned keys**: used by a service behind the scenes; you don't see them.
- **AWS managed keys** (`aws/s3`, `aws/ebs`): created for you per service; AWS rotates them every year; you can't change their policy.
- **Customer managed keys**: you create them, control the **key policy**, enable/disable, rotate and schedule deletion. Choose these when the question says "control who can use the key", "audit key use", or "rotate on our schedule".

| | AWS owned key | AWS managed key | Customer managed key |
|---|---|---|---|
| Who creates it | AWS, inside the service | AWS, one per service in your account (`aws/s3`) | you |
| Can you see it in your account? | no | yes | yes |
| Who controls the key policy | AWS | AWS (you can't change it) | **you** |
| Rotation | AWS | AWS, every year | you: optional, yearly by default or a custom period |
| Share across accounts (AMIs, snapshots) | no | no | yes, through the key policy |
| Pick it when | you don't care about the key | "encrypt it", nothing more | "control", "audit", "share", "disable", "our schedule" |

Facts to know:
- **Key policy** is the primary access control for a KMS key; every key has one. IAM policies only work if the key policy allows the account to use IAM. **Cross-account use needs both sides**: the key policy (in the key's account) must allow the other account, and principals in the other account also need IAM policies that allow using the key.
- **Automatic rotation** (optional for customer managed keys) creates new key material every year by default (365 days), or on a custom period. Old material is kept so old data still decrypts; rotation does not re-encrypt data.
- **Deletion** requires a **waiting period of 7–30 days; the default is 30 days**. Deleted keys make data unrecoverable, so disabling is the safer first step.
- KMS keys are **Regional**. To use encrypted data in another Region (copying a snapshot, replicating S3), re-encrypt with a key in that Region, or use **multi-Region keys**.
- Every use of a KMS key is logged in **CloudTrail**.

- **Multi-Region keys** are related keys in different Regions with the **same key ID and key material**, so data encrypted in one Region can be decrypted in another without re-encrypting — useful with DynamoDB global tables or Aurora Global Database client-side encryption.
- **Sharing encrypted AMIs or snapshots** with another account requires a **customer managed key** whose key policy lets that account use it; resources encrypted with an AWS managed key can't be shared.

- **KMS request quotas**: every SSE-KMS upload calls KMS (GenerateDataKey) and every download calls Decrypt. These calls share a per-Region requests-per-second quota (for example 10,000 per second for symmetric operations in many Regions), so very high S3 request rates with SSE-KMS can be throttled. Fixes: **S3 Bucket Keys**, which reduce the number of KMS requests (and cost), or a quota increase.

## AWS CloudHSM
**CloudHSM** gives you **dedicated, single-tenant hardware security modules** in your VPC. You manage users and keys; AWS can't access them. Pick it for "keys in a dedicated HSM under our exclusive control" or strict FIPS requirements. KMS can also use a CloudHSM cluster as a **custom key store**.

| | AWS KMS | AWS CloudHSM |
|---|---|---|
| What it is | a managed key service shared by many customers, behind an API | **your own dedicated HSM appliances** in your VPC |
| Who manages the keys | you set policies; AWS runs the service | you manage HSM users and keys; AWS can't access them |
| Works with AWS services | natively with most of them (S3, EBS, RDS…) | through your own applications, or as a KMS custom key store |
| Pick it when | almost always: the default | "dedicated", "single-tenant", "exclusive control", strict FIPS |

## Encryption in transit: AWS Certificate Manager
**ACM** issues public TLS certificates and provides **managed renewal** when they are used with integrated services (ELB, CloudFront, API Gateway) — attach the certificate by ARN and terminate TLS there. ACM now also offers **exportable public certificates** for servers such as EC2, but the classic exam design is still TLS on the load balancer or CloudFront.
- **To use an ACM certificate with CloudFront, request or import it in US East (N. Virginia), `us-east-1`** — whatever Region your origin is in.

## Secrets: Secrets Manager vs Parameter Store
- **AWS Secrets Manager** stores database passwords, API keys and tokens, encrypted with KMS, and supports **automatic rotation** (managed rotation for services such as RDS, or rotation by a Lambda function). Pick it when the question says **rotate**. Secrets can also be **replicated to other Regions** for multi-Region apps and DR.
- **Systems Manager Parameter Store** stores configuration and secrets as `SecureString`. Cheaper (standard parameters have no storage charge) but **no built-in rotation**.

| | Secrets Manager | Parameter Store |
|---|---|---|
| Made for | secrets: passwords, API keys, tokens | configuration values, plus secrets as `SecureString` |
| Automatic rotation | **yes** (managed rotation or a Lambda function) | no |
| Copies in other Regions | yes, secret replication | not built in |
| Cost | charged per secret | standard parameters have no storage charge |
| Pick it when | "rotate", database credentials | configuration and simple secrets, lowest cost |

## Exam traps
- "Company must control and audit the key" → customer managed KMS key; "AWS must never be able to access the key" → CloudHSM.
- CloudFront + custom certificate → the certificate must be in `us-east-1`.
- Rotating credentials automatically → Secrets Manager, not Parameter Store.
- Rotating a KMS key doesn't re-encrypt existing data and doesn't change the key ID.
- Encrypted snapshots copied to another Region must use a key from that Region.

## Recap
- KMS: envelope encryption, key policies, yearly rotation by default, 7–30 day deletion wait (default 30).
- CloudHSM: dedicated single-tenant HSMs you control.
- ACM for TLS (CloudFront → us-east-1); Secrets Manager rotates secrets.
