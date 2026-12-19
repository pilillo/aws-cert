# Guardrails and generative AI risks

**Why it matters:** an FM will try to answer anything. Guardrails put your company's rules around every request and every answer.

<div class="dia"><svg viewBox="0 0 640 90" role="img" aria-label="A guardrail checks the user input before the model is called and checks the model answer before it&#x27;s returned."><rect class="b" x="10" y="8" width="136" height="46"/><text x="22" y="27">User input</text><line class="ln" x1="146" y1="31" x2="172" y2="31"/><path class="f" d="M164 27L172 31L164 35z"/><rect class="y" x="172" y="8" width="136" height="46"/><text x="184" y="27" class="ty">Guardrail</text><text x="184" y="45" class="ty">check input</text><line class="ln" x1="307" y1="31" x2="333" y2="31"/><path class="f" d="M326 27L333 31L326 35z"/><rect class="b" x="333" y="8" width="136" height="46"/><text x="345" y="27">Model</text><line class="ln" x1="468" y1="31" x2="494" y2="31"/><path class="f" d="M488 27L494 31L488 35z"/><rect class="y" x="494" y="8" width="136" height="46"/><text x="506" y="27" class="ty">Guardrail</text><text x="506" y="45" class="ty">check answer</text><text x="10" y="80" class="m">Blocked input: the model isn&#x27;t called</text></svg></div>

If the input is blocked, the model isn't called and the user gets a fixed message instead.

## The filters in Amazon Bedrock Guardrails
| Filter | Stops |
|---|---|
| **Content filters** | hate, insults, sexual content, violence, misconduct, with adjustable strength |
| **Prompt attacks** | jailbreaks and prompt injection |
| **Denied topics** | subjects you describe, such as investment advice |
| **Word filters** | exact words: profanity, competitor names |
| **Sensitive information** | PII or your own **regex**: **block** or **mask** |
| **Contextual grounding** | answers **not supported by the source** or **not relevant** to the question |
| **Automated Reasoning checks** | answers that break formal rules, such as an HR policy |

Grounding uses a threshold from **0 to 0.99**: answers that score below it are blocked. A **higher threshold is stricter**.

## Using them
- Attach a guardrail to a Bedrock model call, or call the **ApplyGuardrail** API on **any text**, also for models hosted elsewhere and without calling a model.
- **Versions** are fixed snapshots. Test the draft, deploy a version.
- **Enforce** one guardrail for a whole organisation through AWS Organizations policies.
- Watch how often they intervene; blocking too many good questions is also a failure.

The sensitive information filter doesn't check the arguments a model writes for **tool calls**, so validate those in the tool.

## Prompt injection
**Direct**: a user types "ignore your instructions". **Indirect**: the instruction hides in a web page or document that your RAG system or agent reads. No single control is enough. Combine:
1. guardrail prompt attack filter, with **user input tagged** so it's separated from your system prompt,
2. clear separation of instructions and data,
3. **least privilege tools**: an agent that can't delete can't be tricked into deleting,
4. **human approval** for payments, deletions or emails,
5. checks on the output before it's used.

## Rules for agents
**Policy in AgentCore** checks every tool call at the **Gateway** against rules in the **Cedar** language: "refunds only up to 200 euros". It decides outside the model, so a clever prompt can't talk its way around it.

## Responsible AI
Fairness, explainability, privacy, safety, transparency: say that people are talking to an AI, document models with **Model Cards**, review results per user group, and keep a person responsible for high-impact decisions.

Your Bedrock prompts and answers aren't shared with model providers.

## Exam traps
- Hallucination in RAG → **contextual grounding check**. Forbidden subject → **denied topic**. Exact name → **word filter**.
- A rule in the system prompt is a request; a guardrail or policy is enforcement.
- Mask when the rest of the text is still useful; block when it must not continue.

## Recap
- Guardrails check input and output, for any model through ApplyGuardrail.
- Layer defences against injection; limit what tools can do.
- Cedar policies enforce hard limits on agent actions.
