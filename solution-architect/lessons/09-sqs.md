# Decoupling with queues: Amazon SQS

**Why it matters:** "the front end must keep accepting orders even when processing is slow or down" is the signature SAA-C03 scenario, and the answer is almost always a queue.

<div class="dia"><svg viewBox="0 0 640 190" role="img" aria-label="Producers send messages into an SQS queue. Consumers in an Auto Scaling group poll the queue and delete each message after processing. Messages that fail too many times move to a dead-letter queue."><rect class="b" x="10" y="70" width="110" height="44"/><text x="26" y="97">Producers</text><line class="ln" x1="120" y1="92" x2="180" y2="92"/><rect class="y" x="180" y="60" width="180" height="64"/><text x="200" y="88" class="ty">SQS queue</text><text x="200" y="108" class="ty">buffer, retries</text><line class="ln" x1="360" y1="92" x2="420" y2="92"/><rect class="b" x="420" y="50" width="200" height="84"/><rect class="g" x="420" y="50" width="6" height="84"/><text x="436" y="78">Consumers (ASG)</text><text x="436" y="100" class="m">scale on queue depth</text><text x="436" y="120" class="m">delete after success</text><line class="ln" x1="270" y1="124" x2="270" y2="160"/><rect class="b" x="200" y="160" width="160" height="26"/><rect class="r" x="200" y="160" width="6" height="26"/><text x="212" y="178">dead-letter queue</text></svg></div>

## Why a queue
**Amazon SQS** is a fully managed message queue. Producers send messages; consumers **poll** for them, process them and **delete** them. The queue absorbs bursts, lets each side scale and fail independently, and retries work automatically. This is **loose coupling**.

## Standard vs FIFO queues
| | Standard | FIFO |
|---|---|---|
| Ordering | best-effort | strict, per **message group ID** |
| Delivery | **at-least-once** (rare duplicates) | **exactly-once processing** (deduplication) |
| Throughput | nearly unlimited | lower; high-throughput mode raises it |
| Name | any | must end in `.fifo` |

Consumers of a standard queue must be **idempotent** (handle the same message twice safely). Choose FIFO when order or no-duplicates is a stated requirement, for example bank transactions per account (account ID as message group ID).

## The settings that decide behaviour
- **Visibility timeout**: after a consumer receives a message it is hidden for this time. If the consumer doesn't delete it in time, the message **becomes visible again** and another consumer may process it. **Default 30 seconds, maximum 12 hours.** Set it longer than your processing time, or call `ChangeMessageVisibility` to extend it.
- **Message retention**: **default 4 days**, from 1 minute up to **14 days**.
- **Maximum message size**: **1 MiB** (older study material and exam questions may still say 256 KiB, the previous limit; the design answer is the same). For bigger payloads, store the object in S3 and send a pointer (the Extended Client Library does this).
- **Long polling**: `ReceiveMessage` waits up to **20 seconds** for a message instead of returning empty at once — fewer empty responses, lower cost. Prefer it over short polling.
- **Delay queue / message timer**: hide new messages for **0 seconds (default) up to 15 minutes**.
- **Dead-letter queue (DLQ)**: after a message has been received **maxReceiveCount** times without being deleted, it moves to the DLQ so one "poison" message doesn't block or loop forever.

**SQS as a write buffer**: when bursts of writes overwhelm a database, have the app enqueue writes and let workers insert them at a rate the database can sustain — nothing is lost during spikes.

## Scaling consumers
Scale an Auto Scaling group (or ECS service) on the queue's backlog — the `ApproximateNumberOfMessagesVisible` metric, ideally divided by the number of instances ("backlog per instance") with target tracking. Lambda can consume SQS directly through an **event source mapping** and scales automatically.

## SQS vs other messaging services
- **SNS**: push to many subscribers (fan-out), no storage for later polling.
- **EventBridge**: routes events by content to many targets.
- **Kinesis Data Streams**: ordered stream that several consumers can **replay**; SQS deletes a message once processed.
- **Amazon MQ**: managed ActiveMQ/RabbitMQ for apps that already use JMS, AMQP, MQTT or STOMP — "migrate without rewriting the messaging code".

| | SQS | SNS | EventBridge | Kinesis Data Streams | Amazon MQ |
|---|---|---|---|---|---|
| How it works | a **queue**: consumers **pull** messages | a **topic**: **pushes** each message to all subscribers | an **event bus**: rules route events by content to targets | a **stream**: an ordered log that consumers read | a managed **message broker** (ActiveMQ, RabbitMQ) |
| What happens to a message | stays until a consumer deletes it | delivered, then gone (nothing to poll later) | delivered to every matching target | stays for the retention period, whoever reads it | as in the broker you already use |
| Who reads it | one group of workers; each message handled once | every subscriber gets its own copy | the targets of each matching rule | several consumers, each reading everything, and they can **replay** | apps speaking JMS, AMQP, MQTT, STOMP |
| Pick it when | buffer work, decouple, absorb bursts | fan-out, notifications | react to AWS, app or SaaS events | real-time analytics, ordered replayable data | migrate a broker-based app unchanged |

## Exam traps
- Messages processed twice → visibility timeout shorter than the processing time (or a standard queue's at-least-once delivery).
- Strict order + no duplicates → FIFO, with the right message group ID.
- Payload larger than 1 MiB → S3 + pointer in the message.
- Too many empty receives and high cost → long polling (`WaitTimeSeconds` up to 20).
- Legacy app speaks AMQP/JMS → Amazon MQ, not SQS.

## Recap
- SQS buffers work so producers and consumers scale and fail independently.
- Visibility timeout 30 s default (max 12 h); retention 4 days default (max 14 days); message ≤ 1 MiB.
- Standard = at-least-once, best-effort order; FIFO = ordered, exactly-once processing.
