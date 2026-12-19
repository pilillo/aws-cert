# Cost of tokens, agents and vectors

**Why it matters:** FM cost grows with every token and every agent step. The exam asks for the change that saves most without losing quality.

<div class="dia"><svg viewBox="0 0 640 54" role="img" aria-label="Cost levers for foundation model inference, in order: shorter prompts, caching, a smaller model, and batch or flex processing."><rect class="b" x="10" y="8" width="136" height="34"/><rect class="g" x="10" y="8" width="6" height="34"/><text x="22" y="30">Fewer tokens</text><line class="ln" x1="146" y1="25" x2="172" y2="25"/><path class="f" d="M164 21L172 25L164 29z"/><rect class="b" x="172" y="8" width="136" height="34"/><rect class="g" x="172" y="8" width="6" height="34"/><text x="184" y="30">Cache prefix</text><line class="ln" x1="307" y1="25" x2="333" y2="25"/><path class="f" d="M326 21L333 25L326 29z"/><rect class="b" x="333" y="8" width="136" height="34"/><rect class="g" x="333" y="8" width="6" height="34"/><text x="345" y="30">Smaller model</text><line class="ln" x1="468" y1="25" x2="494" y2="25"/><path class="f" d="M488 21L494 25L488 29z"/><rect class="b" x="494" y="8" width="136" height="34"/><rect class="g" x="494" y="8" width="6" height="34"/><text x="506" y="30">Batch or Flex</text></svg></div>

## The formula
```
cost = input tokens × input price + output tokens × output price
```
Example: 1,000 requests with 3,000 input tokens each are 3 million input tokens. Cutting the retrieved context from 10 to 4 passages can halve that.

## Levers
| Lever | When |
|---|---|
| **Shorter prompt and context** | always; fewer, better passages |
| **Limit output** (`max_tokens`, "answer in two sentences") | output tokens usually cost more |
| **Prompt caching** | a long **identical beginning** is sent again and again |
| **Smaller model** | easy tasks: classification, extraction |
| **Intelligent prompt routing** | mixed easy and hard questions |
| **Batch inference** or **Flex tier** | nobody is waiting |
| **Distillation** | high volume of one narrow task |
| **Cache whole answers** in ElastiCache | many identical questions |

**Prompt caching**: put **static content first** (instructions, documents) and the changing question **last**. One changed word near the start breaks the match. Cached content expires after a time to live, **5 minutes** for many models, and each hit resets it.

## Know where it goes
- **`CountTokens`** tells you the size of a request **before** you send it.
- **Application inference profiles** with tags split Bedrock cost by application or team.
- **IAM principal attribution** shows cost by user or role, without code changes.
- CloudWatch token metrics show trends; alarm on sudden jumps.

**Quotas** are counted in tokens per minute, and for some models one output token uses up several tokens of quota (the **burndown rate**). A huge `max_tokens` value can cause throttling even if the answers are short.

## Agents
One user request can cause ten model calls, each with the whole history. Limit the steps, summarise the history, give the agent fewer tools, and use a small model for simple sub-tasks. Compare **cost per completed task**, not cost per call.

## Embeddings and vectors
- Embed only **new or changed** documents.
- **Fewer dimensions** (512 instead of 1,024) halve vector storage.
- Rarely searched data → **S3 Vectors** instead of an always-on cluster.

## Exam traps
- Caching doesn't help when the variable part comes first.
- Provisioned capacity is wasted on low or uneven traffic.
- A cheaper model that needs three retries isn't cheaper.

## Recap
- Fewer tokens, cached prefix, smaller model, batch when possible.
- Tag with application inference profiles to see who spends.
- For agents, limit steps and history.
