# Observing foundation models and agents

**Why it matters:** a normal dashboard shows that an agent answered in four seconds with no errors. It doesn't show that it called the wrong tool twice and invented the answer.

<div class="dia"><svg viewBox="0 0 640 90" role="img" aria-label="Agent observability has three levels: a session holds several traces, one for each request, and a trace holds spans, one for each step."><rect class="y" x="10" y="8" width="189" height="46"/><text x="22" y="27" class="ty">Session</text><text x="22" y="45" class="ty">whole chat</text><line class="ln" x1="199" y1="31" x2="225" y2="31"/><path class="f" d="M218 27L225 31L218 35z"/><rect class="y" x="225" y="8" width="189" height="46"/><text x="237" y="27" class="ty">Trace</text><text x="237" y="45" class="ty">one request</text><line class="ln" x1="415" y1="31" x2="441" y2="31"/><path class="f" d="M434 27L441 31L434 35z"/><rect class="y" x="441" y="8" width="189" height="46"/><text x="453" y="27" class="ty">Span</text><text x="453" y="45" class="ty">one step</text><text x="10" y="80" class="m">Spans: model call, tool call, retrieval, guardrail check</text></svg></div>

## What to turn on
| Need | Tool |
|---|---|
| Tokens, latency, throttles, errors | **CloudWatch metrics** for Bedrock |
| Full prompts and answers | **model invocation logging** to S3 or CloudWatch Logs; **off by default** |
| Who called which API | **AWS CloudTrail** |
| End-to-end view of models and agents | **CloudWatch generative AI observability** |
| Steps inside an agent | **AgentCore Observability** |
| Requests through many services | **AWS X-Ray** |

AgentCore sends telemetry in **OpenTelemetry (OTEL)** format. Agents running elsewhere can send the same data with the **AWS Distro for OpenTelemetry (ADOT)**.

## Sessions, traces, spans
A **session** is the whole conversation, a **trace** is one request with its answer, a **span** is a single step with start, end and details. To debug, open the trace and find the slow or failed span.

## Reading the symptoms
| Symptom | Look for |
|---|---|
| Answer stops mid-sentence | stop reason **max_tokens** → raise the limit or ask for shorter output |
| Stream breaks off | client or proxy **timeout**, network |
| Same tool called again and again | unclear tool description or error message → add a step limit |
| Wrong tool | overlapping tool descriptions, too many tools |
| Agents wait for each other or repeat work | coordination failure → clear roles, timeouts, shared state |
| Slow start of the answer | long prompt → trim it, cache it |
| Rising cost per conversation | growing history, loops |

**Tool failures**: retry temporary errors with growing pauses, use timeouts, and return a clear error text so the model can choose another way. Stop after a fixed number of steps.

## Quality, not only uptime
- **AgentCore Evaluations**: **online** evaluation scores a sample of live traffic; **on-demand** evaluation scores chosen sessions, for example in CI/CD. Built-in evaluators or your own.
- **Bedrock evaluations** on a schedule with your golden dataset show slow decline.
- User signals: thumbs down, rephrased questions, handovers to a person.

## Exam traps
- Invocation logging must be **enabled**; without it there's no prompt text to inspect later.
- CloudTrail records the **API call**, not the quality of the answer.
- Prompts in logs can hold personal data: encrypt, limit access, mask, set retention.

## Recap
- Metrics for health, logs for content, traces for steps, evaluations for quality.
- Session > trace > span.
- Limit steps, time and tokens for every agent.
