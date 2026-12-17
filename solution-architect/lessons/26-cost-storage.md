# Cost-optimized storage: S3 classes, lifecycle rules, EBS and backups

**Why it matters:** Task 4.1 is the largest cost task. Most questions give an access pattern and ask for the cheapest storage that still meets retrieval and durability needs.

<div class="dia"><svg viewBox="0 0 640 200" role="img" aria-label="S3 storage classes ordered from frequent access to archive: Standard, Standard-IA, One Zone-IA, Glacier Instant Retrieval, Glacier Flexible Retrieval, Glacier Deep Archive. Storage price falls and retrieval cost or time rises from left to right."><rect class="b" x="10" y="40" width="95" height="60"/><rect class="g" x="10" y="40" width="6" height="60"/><text x="18" y="66">Standard</text><text x="18" y="88" class="m">no min</text><rect class="b" x="112" y="40" width="95" height="60"/><text x="118" y="66">Std-IA</text><text x="118" y="88" class="m">30 d</text><rect class="b" x="214" y="40" width="95" height="60"/><text x="220" y="66">1Z-IA</text><text x="220" y="88" class="m">30 d, 1 AZ</text><rect class="b" x="316" y="40" width="95" height="60"/><text x="322" y="66">Glacier IR</text><text x="322" y="88" class="m">90 d, ms</text><rect class="y" x="418" y="40" width="95" height="60"/><text x="424" y="66" class="ty">Glacier FR</text><text x="424" y="88" class="ty">90 d</text><rect class="y" x="520" y="40" width="110" height="60"/><text x="526" y="66" class="ty">Deep Archive</text><text x="526" y="88" class="ty">180 d</text><line class="ln" x1="10" y1="130" x2="630" y2="130"/><text x="10" y="155" class="m">storage price falls →</text><text x="400" y="155" class="m">retrieval cost / time rises →</text></svg></div>

## S3 storage classes
| Class | Access pattern | Min. storage duration | Retrieval |
|---|---|---|---|
| **Standard** | frequent | none | ms |
| **Intelligent-Tiering** | unknown or changing | none | ms (archive tiers optional) |
| **Standard-IA** | infrequent (about monthly), needs fast access | 30 days | ms, per-GB fee |
| **One Zone-IA** | infrequent, **re-creatable** data | 30 days | ms, one AZ only |
| **Glacier Instant Retrieval** | about once a quarter, needs ms access | 90 days | ms, per-GB fee |
| **Glacier Flexible Retrieval** | about once a year | 90 days | minutes to hours, restore first |
| **Glacier Deep Archive** | less than once a year | 180 days | within 12 hours (Standard), 48 hours (Bulk) |

- IA classes and Glacier Instant Retrieval bill a **minimum object size of 128 KB** — tiny objects cost more there.
- Deleting or transitioning an object **before its minimum duration** is billed as if it stayed.
- **Glacier Flexible Retrieval** restores: **Expedited 1–5 minutes, Standard 3–5 hours, Bulk 5–12 hours**. **Deep Archive**: Standard within 12 hours, Bulk within 48 hours; no Expedited.
- **Intelligent-Tiering** moves objects to its Infrequent Access tier after **30 consecutive days** without access and to Archive Instant Access after **90 days**, for a small monitoring fee per object and **no retrieval fees**. Best when access is unpredictable. Objects under 128 KB aren't monitored.

## Lifecycle rules
**S3 Lifecycle** rules **transition** objects to cheaper classes after N days and **expire** (delete) them later — by prefix or tag. Also expire **noncurrent versions** in versioned buckets and **abort incomplete multipart uploads** (hidden storage cost). Use **S3 Storage Lens** and **Storage Class Analysis** to find the right thresholds.

Example: logs → Standard-IA after 30 days → Glacier Flexible Retrieval after 90 → delete after 7 years.

## Other S3 cost levers
- **Requester Pays** buckets shift request and transfer costs to the requester.
- Batch small files into larger objects before upload to cut per-request costs.
- Serve popular content through CloudFront to reduce S3 GET and data-transfer charges.

## EBS and file storage costs
- Move **gp2 → gp3**: same or better performance, lower price per GB, IOPS/throughput bought separately.
- Use **st1/sc1** for large sequential or cold data instead of SSD.
- Delete unattached volumes and old snapshots; **EBS Snapshots Archive** cuts storage costs up to 75% for snapshots kept 90 days or more and rarely restored.
- **EFS** lifecycle management to Infrequent Access and Archive; **One Zone** file systems when multi-AZ resilience isn't needed.
- **Right-size** volumes — EBS bills provisioned size, not used space.

## Backup and archive choices
- **AWS Backup** with lifecycle to cold storage, and retention policies matching compliance (not longer).
- Long-term compliance archives → Glacier Deep Archive (with Object Lock if immutability is required).
- Tape replacement → Tape Gateway into Glacier/Deep Archive.

## Exam traps
- Unknown access pattern → Intelligent-Tiering, not a guessed lifecycle rule.
- Re-creatable thumbnails accessed rarely → One Zone-IA; irreplaceable data → not One Zone.
- Millions of tiny objects → IA classes may cost *more* (128 KB minimum billing) and lifecycle transitions have per-object fees.
- Archive retrieved within minutes occasionally → Glacier Flexible Retrieval with Expedited, or Glacier Instant Retrieval if milliseconds are needed.

## Recap
- Match class to access frequency and retrieval time; mind minimum durations (30/90/180 days) and the 128 KB minimum.
- Lifecycle rules transition and expire automatically; Intelligent-Tiering for unknown patterns.
- gp3, HDD volumes, snapshot archive and EFS lifecycle cut block/file costs.
