# Deploying foundation models

**Why it matters:** Bedrock has several ways to buy the same model. The wording of the question (steady, bursty, overnight, customized) picks one.

<div class="dia"><svg viewBox="0 0 640 124" role="img" aria-label="Options for running a foundation model: Bedrock on demand, Bedrock batch, reserved or provisioned capacity, or your own endpoint on SageMaker AI."><rect class="y" x="10" y="8" width="297" height="46"/><text x="22" y="27" class="ty">On-demand</text><text x="22" y="45" class="ty">start here</text><rect class="y" x="333" y="8" width="297" height="46"/><text x="345" y="27" class="ty">Batch</text><text x="345" y="45" class="ty">can wait hours</text><rect class="y" x="10" y="66" width="297" height="46"/><text x="22" y="85" class="ty">Reserved</text><text x="22" y="103" class="ty">steady, critical</text><rect class="y" x="333" y="66" width="297" height="46"/><text x="345" y="85" class="ty">Own endpoint</text><text x="345" y="103" class="ty">full control</text></svg></div>

## Capacity options on Bedrock
| Option | Use when |
|---|---|
| **On-demand, Standard tier** | default; variable traffic, pay per token |
| **Priority tier** | customer-facing, fastest answers, price premium, no reservation |
| **Flex tier** | can be slower, at a **discount**: evaluations, summaries |
| **Reserved tier** | critical, steady load; tokens per minute reserved for **1 or 3 months** |
| **Batch inference** | thousands of prompts in S3, results later, not interactive |
| **Provisioned Throughput** | dedicated **model units**, billed hourly |

**Cross-Region inference** uses an **inference profile** to spread requests over several Regions and absorb bursts. Choose a **geographic** profile (EU, US) when data must stay in an area, or a **global** one for the most capacity and about **10% lower token prices**.

## Custom and imported models
A model customized in Bedrock runs on **Provisioned Throughput** or, where supported, a **custom model deployment on demand**. **Custom Model Import** brings open-weight models you tuned elsewhere (such as Llama or Mistral families), stored in S3, and serves them through the same API on demand.

## Hosting an FM yourself
Choose a SageMaker AI endpoint for a model that Bedrock doesn't offer, special hardware, or complete control. **JumpStart** deploys popular open models in a few clicks. **Large model inference (LMI)** containers add:
- **tensor parallelism**: one model over several GPUs,
- **continuous batching**: new requests join a running batch,
- **quantization**: smaller numbers (8-bit, 4-bit), so less memory and lower cost, with a small quality loss.

Rough memory rule: **parameters × bytes per parameter**. 7 billion at 16 bits (2 bytes) ≈ 14 GB, plus space for the context.

## Streaming
Return tokens as they're produced (`ConverseStream`). Total time is the same, but users see the first words quickly.

## Exam traps
- Nightly summaries of 100,000 documents → batch inference, not a bigger quota.
- Throttling during short bursts → cross-Region inference before buying capacity.
- EU data must stay in the EU → a geographic profile, not a global one.

## Recap
- On-demand first, batch when it can wait, reserved or provisioned for steady load.
- Inference profiles route across Regions.
- Host it yourself only when Bedrock can't meet the need.
