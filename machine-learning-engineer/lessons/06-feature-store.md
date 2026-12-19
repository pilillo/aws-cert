# SageMaker Feature Store: one source of features

**Why it matters:** when training computes a feature one way and the live app computes it another, predictions go wrong quietly. Feature Store is the AWS answer to this **training-serving skew**.

<div class="dia"><svg viewBox="0 0 640 124" role="img" aria-label="One PutRecord call writes a feature record to the online store for real-time lookups and to the offline store in S3 for training."><rect class="b" x="10" y="8" width="189" height="46"/><text x="22" y="27">Pipeline</text><text x="22" y="45" class="m">batch or stream</text><line class="ln" x1="199" y1="31" x2="225" y2="31"/><path class="f" d="M218 27L225 31L218 35z"/><rect class="y" x="225" y="8" width="189" height="46"/><text x="237" y="27" class="ty">Feature group</text><text x="237" y="45" class="ty">PutRecord</text><line class="ln" x1="415" y1="31" x2="441" y2="31"/><path class="f" d="M434 27L441 31L434 35z"/><rect class="b" x="441" y="8" width="189" height="46"/><text x="453" y="27">Online store</text><text x="453" y="45" class="m">latest, fast read</text><rect class="b" x="10" y="66" width="297" height="46"/><rect class="g" x="10" y="66" width="6" height="46"/><text x="22" y="85">Offline store</text><text x="22" y="103" class="m">S3, all versions</text><line class="ln" x1="307" y1="89" x2="333" y2="89"/><path class="f" d="M326 85L333 89L326 93z"/><rect class="b" x="333" y="66" width="297" height="46"/><text x="345" y="85">Training job</text><text x="345" y="103" class="m">reads history</text></svg></div>

## How it is organised
A **feature group** is like a table. Every record has:
- a **record identifier** (such as `customer_id`), and
- an **event time**: when the values became true.

## Two stores
| | Online store | Offline store |
|---|---|---|
| Holds | the **latest** record per identifier | the **full history** |
| Read with | `GetRecord`, low latency | Athena queries over S3 |
| Use for | real-time inference | training, batch inference, analysis |

You can enable either or both. The online store has an **in-memory** tier for the lowest latency. The offline store can use the **Apache Iceberg** table format, which lets you compact many small files so queries stay fast.

## Putting data in
- **`PutRecord`**: one synchronous call, for streaming or small batches.
- **Data Wrangler**: export prepared features.
- **Spark connector** on EMR or Glue: big batch loads and backfills.

## Point-in-time correctness
To train a fraud model on a purchase made on 3 March, use the customer's features **as they were on 3 March**, not today's. A **point-in-time accurate join** on event time does this and prevents leakage from the future.

## Time to live
Set a **TTL** and records are deleted from the **online** store after event time plus that duration. Useful for features that go stale, such as "pages viewed in the last hour".

## Exam traps
- "Millisecond feature lookup during inference" → online store. "Build a training set from history" → offline store.
- "Several teams recompute the same features differently" → share feature groups in Feature Store.
- A late record with an older event time doesn't replace the newer one in the online store.

## Recap
- Online = latest and fast; offline = history in S3.
- Every record needs an identifier and an event time.
- Point-in-time joins stop future data leaking into training.
