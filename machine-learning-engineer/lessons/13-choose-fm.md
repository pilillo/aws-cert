# Choosing a foundation model on Amazon Bedrock

**Why it matters:** the biggest model is rarely the right answer. The exam rewards choosing the cheapest, fastest model that still passes your tests.

<div class="dia"><svg viewBox="0 0 640 66" role="img" aria-label="Choosing a foundation model: filter by hard requirements, test a few candidates on your own prompts, and choose the cheapest one that passes."><rect class="b" x="10" y="8" width="136" height="46"/><text x="22" y="27">Requirements</text><text x="22" y="45" class="m">modality, data</text><line class="ln" x1="146" y1="31" x2="172" y2="31"/><path class="f" d="M164 27L172 31L164 35z"/><rect class="b" x="172" y="8" width="136" height="46"/><text x="184" y="27">Shortlist</text><text x="184" y="45" class="m">2 to 4 models</text><line class="ln" x1="307" y1="31" x2="333" y2="31"/><path class="f" d="M326 27L333 31L326 35z"/><rect class="y" x="333" y="8" width="136" height="46"/><text x="345" y="27" class="ty">Evaluate</text><text x="345" y="45" class="ty">own prompts</text><line class="ln" x1="468" y1="31" x2="494" y2="31"/><path class="f" d="M488 27L494 31L488 35z"/><rect class="b" x="494" y="8" width="136" height="46"/><rect class="g" x="494" y="8" width="6" height="46"/><text x="506" y="27">Cheapest pass</text></svg></div>

## What to compare
- **Modality**: text, images, audio, embeddings.
- **Context window**: how many tokens fit in prompt plus answer.
- **Quality on your task**: your own test prompts, not only public leaderboards.
- **Latency**: time to the first token, and tokens per second.
- **Price**: per input and output token; output usually costs more.
- **Customization**: can it be fine-tuned?
- **Region, licence, data rules**.

A common pattern: start with a large model to prove that the idea works, then step down in size until quality drops below what you need.

## Bedrock or SageMaker JumpStart?
| | Amazon Bedrock | SageMaker JumpStart |
|---|---|---|
| You manage | nothing, it's an API | endpoints and instances |
| Pay for | tokens (or reserved capacity) | instance hours |
| Choose for | speed, least operations | open models, full control, own VPC endpoint |

The **Converse API** uses one request format for all chat models, so switching models needs little code.

## Inference parameters
- **Temperature**: randomness. Low for facts, extraction and code; higher for creative text.
- **Top P**: consider only the most likely tokens that together reach probability P.
- **Top K**: consider only the K most likely tokens.
- **Max tokens** and **stop sequences**: limit the length.

Even at temperature 0, don't promise identical answers every time.

**Structured outputs** make a model follow a JSON schema, so your code doesn't have to repair the text.

## Saving with routing
**Intelligent prompt routing** gives one endpoint that sends each request to a smaller or larger model **of the same family**, depending on the predicted quality.

## Model lifecycle
Bedrock models move from **Active** to **Legacy** to **End-of-Life**. After end of life, calls fail. Keep the model ID in configuration and your evaluation set ready, so a replacement is a test run, not a project.

## Exam traps
- "Consistent, factual answers" → lower temperature, not a larger model.
- "Least operational overhead" → Bedrock, not a self-hosted endpoint.
- Better public benchmark scores don't prove better results on your data.

## Recap
- Filter by requirements, test on your prompts, take the cheapest that passes.
- Bedrock = API and tokens; JumpStart = instances and control.
- Temperature controls randomness, not knowledge.
