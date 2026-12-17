# Advanced S3: access points, CORS, logs, batch jobs and analytics

**Why it matters:** S3 questions often hinge on a specific feature — sharing one bucket with many teams, browsers calling a bucket from another domain, or acting on billions of objects at once.

## Managing access at scale
- **S3 access points** are named network endpoints attached to a bucket, each with its **own access point policy**. Instead of one huge bucket policy for every team, give each team (or application) an access point limited to its prefix. An access point can be restricted to requests from a **specific VPC**.
- **Multi-Region Access Points** provide **one global endpoint** for buckets in several Regions: requests are routed to the closest bucket, and with replication between the buckets you get active-active or active-passive failover across Regions.
- **S3 Object Lambda** runs your Lambda code on GET, LIST and HEAD requests to change data as it's returned (redact PII, resize images). Note: since November 7, 2025 it is available only to existing customers and selected partners.

## Browsers and websites: CORS
**Cross-origin resource sharing (CORS)** lets a web page loaded from one domain call resources in another. If `www.example.com` loads fonts or images from a bucket served on a different domain, the bucket needs a **CORS configuration** allowing that origin — otherwise the browser blocks the requests.

## Protecting and auditing data
- **MFA Delete**: with versioning, the **bucket owner** must supply MFA to permanently delete a version or change the versioning state.
- **Server access logging** records detailed information about each request to a bucket, delivered to another bucket (never log a bucket into itself, or the logs loop and grow).
- **Glacier Vault Lock** applies a WORM policy to a vault of the original Amazon Glacier service; once locked it **can't be changed or deleted**. That standalone vault service no longer accepts new customers — for new designs use **S3 Object Lock** on S3 Glacier storage classes.

## Operating on many objects
- **S3 Batch Operations** performs one operation on a **list of objects** you specify (from an S3 Inventory report, for example): copy, replace tags or metadata, restore from Glacier, invoke Lambda, encrypt existing unencrypted objects, replicate existing objects. It tracks progress, retries and produces a completion report.
- **S3 Storage Lens** gives **organization-wide visibility** into storage use and activity across accounts and buckets, with recommendations to optimize cost and apply data-protection best practices.
- **S3 Inventory** lists objects and their metadata (encryption status, storage class) on a schedule.

## Exam traps
- Hundreds of teams sharing a data-lake bucket with different permissions → access points, one per team.
- Browser errors loading assets from a bucket on another domain → configure CORS on that bucket.
- Encrypt millions of existing unencrypted objects → S3 Inventory + Batch Operations (copy in place with encryption).
- Single global endpoint across Regional buckets with failover → Multi-Region Access Points.

## Recap
- Access points (per-team policies, VPC-only option); Multi-Region Access Points (global endpoint, failover).
- CORS for cross-domain browser access; MFA Delete and server access logs for protection and audit.
- Batch Operations acts on lists of objects; Storage Lens shows organization-wide usage.
