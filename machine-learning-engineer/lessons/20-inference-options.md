# Four ways to serve predictions

**Why it matters:** choosing between real-time, serverless, asynchronous and batch is one of the most predictable questions on this exam.

<div class="dia"><svg viewBox="0 0 640 124" role="img" aria-label="Decision guide: steady low-latency traffic goes to real-time, occasional traffic to serverless, large or slow requests to asynchronous, and whole datasets to batch transform."><rect class="y" x="10" y="8" width="297" height="46"/><text x="22" y="27" class="ty">Real-time</text><text x="22" y="45" class="ty">steady, fast</text><rect class="y" x="333" y="8" width="297" height="46"/><text x="345" y="27" class="ty">Serverless</text><text x="345" y="45" class="ty">on and off</text><rect class="y" x="10" y="66" width="297" height="46"/><text x="22" y="85" class="ty">Asynchronous</text><text x="22" y="103" class="ty">big or slow</text><rect class="y" x="333" y="66" width="297" height="46"/><text x="345" y="85" class="ty">Batch transform</text><text x="345" y="103" class="ty">whole dataset</text></svg></div>

## Compare them
| | Real-time | Serverless | Asynchronous | Batch transform |
|---|---|---|---|---|
| Traffic | steady, low latency | **intermittent** | queued, can wait | no live traffic |
| Max payload | **25 MB** | **4 MB** | **1 GB** | large datasets |
| Max time | **60 s** (8 min streaming) | **60 s** | **1 hour** | days |
| Scales to zero | with extra setup | **yes** | **yes** | nothing stays running |
| GPU | yes | **no** | yes | yes |

Older study material gives 6 MB for real-time payloads; one AWS comparison page still shows it. Either way, "hundreds of megabytes" means asynchronous.

## Real-time
A persistent HTTPS endpoint. You choose the instance type and pay for every hour it runs, even without requests.

## Serverless
You choose only **memory (1 to 6 GB)** and maximum concurrency. After idle time the first request has a **cold start**. **Provisioned Concurrency** keeps capacity warm for predictable bursts. Not supported: GPUs, multi-model endpoints, VPC configuration, data capture.

## Asynchronous
The client puts the input in S3 and calls `InvokeEndpointAsync`. SageMaker queues it, processes it, writes the result to S3 and can notify through **Amazon SNS**. Instances can scale **to zero** when the queue is empty.

## Batch transform
Give it an S3 folder; it starts instances, predicts everything and stops them. Set `SplitType` to `Line` to cut a large file into mini-batches. It can also **join** inputs with predictions. One file with many instances doesn't go faster: only one instance works on it, so split the input into several files.

## Exam traps
- "Predictions for all customers once a night" → batch transform, not an endpoint.
- "A few requests per hour, some delay is fine" → serverless.
- "500 MB videos, 10 minutes each" → asynchronous.
- GPU needed and traffic is rare → asynchronous scaled to zero, since serverless has no GPU.

## Recap
- Real-time: steady. Serverless: occasional. Async: large or slow. Batch: whole datasets.
- 25 MB / 4 MB / 1 GB payload limits; 60 s / 60 s / 1 h time limits.
- Only real-time keeps costing money while idle by default.
