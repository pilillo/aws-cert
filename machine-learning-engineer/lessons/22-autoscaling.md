# Auto scaling, GPUs and instance choice

**Why it matters:** the guide asks you to pick the **metric** to scale on. The right one depends on what the endpoint is short of.

<div class="dia"><svg viewBox="0 0 640 66" role="img" aria-label="Target tracking: CloudWatch measures invocations per instance, the policy compares it with the target, and Application Auto Scaling adds or removes instances."><rect class="b" x="10" y="8" width="189" height="46"/><text x="22" y="27">CloudWatch metric</text><line class="ln" x1="199" y1="31" x2="225" y2="31"/><path class="f" d="M218 27L225 31L218 35z"/><rect class="y" x="225" y="8" width="189" height="46"/><text x="237" y="27" class="ty">Target tracking</text><text x="237" y="45" class="ty">keep near 70</text><line class="ln" x1="415" y1="31" x2="441" y2="31"/><path class="f" d="M434 27L441 31L434 35z"/><rect class="b" x="441" y="8" width="189" height="46"/><text x="453" y="27">Add or remove</text><text x="453" y="45" class="m">instances</text></svg></div>

## Policies
- **Target tracking** (recommended): "keep this metric near this value", like a thermostat.
- **Step scaling**: different reactions for different alarm sizes; also used to scale up **from zero**.
- **Scheduled**: known peaks, such as 8:00 on weekdays.

A **cooldown** period stops the endpoint from scaling up and down too quickly. Set minimum and maximum instance counts.

## Which metric?
| Situation | Metric |
|---|---|
| Requests of similar cost | `SageMakerVariantInvocationsPerInstance` |
| LLMs: few, long, streaming requests | **concurrent requests** per model |
| GPU is the limit | GPU utilisation (custom metric) |
| Asynchronous endpoint | `ApproximateBacklogSizePerInstance` |

Find the target with a **load test**. AWS's formula:

```
target = (MAX_RPS × SAFETY_FACTOR) × 60
```

Max 20 requests per second with a safety factor of 0.5 gives a target of 600 invocations per minute per instance.

## Picking hardware
| Family | Use |
|---|---|
| **C, M** | CPU inference, small and tabular models |
| **R** | models or data that need a lot of memory |
| **G** (NVIDIA GPU) | inference and lighter training |
| **P** (NVIDIA GPU) | large-scale training, large models |
| **Trn** (AWS **Trainium**) | training deep learning models at lower cost |
| **Inf** (AWS **Inferentia**) | deep learning **inference** at lower cost |

Inferentia and Trainium need the model compiled with the AWS Neuron SDK.

**Inference Recommender** load-tests your model on several instance types and reports latency and cost.

## Sharing and scaling GPUs
- **GPU partitioning** (NVIDIA MIG) runs several small models on one GPU.
- Loading a big model takes minutes, so scale **early**: lower target, scheduled scaling, or a higher minimum.
- Inference components can scale copies of a model separately from instances.

## Exam traps
- CPU is low but latency is high on a GPU endpoint → watch GPU metrics.
- Invocations per instance misleads when one request takes 50 times longer than another.
- The first request after scaling to zero waits for an instance to start.

## Recap
- Target tracking on invocations per instance is the default; concurrency for LLMs; backlog for async.
- Find targets by load testing, not guessing.
- Inf for inference, Trn for training.
