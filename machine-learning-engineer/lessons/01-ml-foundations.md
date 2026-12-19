# Machine learning and foundation models in 5 minutes

**Why it matters:** every MLA-C02 question sits somewhere on the ML lifecycle. Knowing the steps, and which AWS service owns each one, tells you what the question is really about.

<div class="dia"><svg viewBox="0 0 640 90" role="img" aria-label="The machine learning lifecycle: prepare data, then build or choose a model, then deploy it, then monitor it, and go back to the data when quality drops."><rect class="b" x="10" y="8" width="136" height="46"/><text x="22" y="27">Prepare data</text><text x="22" y="45" class="m">S3, Glue</text><line class="ln" x1="146" y1="31" x2="172" y2="31"/><path class="f" d="M164 27L172 31L164 35z"/><rect class="b" x="172" y="8" width="136" height="46"/><text x="184" y="27">Build model</text><text x="184" y="45" class="m">train or pick</text><line class="ln" x1="307" y1="31" x2="333" y2="31"/><path class="f" d="M326 27L333 31L326 35z"/><rect class="y" x="333" y="8" width="136" height="46"/><text x="345" y="27" class="ty">Deploy</text><text x="345" y="45" class="ty">endpoint</text><line class="ln" x1="468" y1="31" x2="494" y2="31"/><path class="f" d="M488 27L494 31L488 35z"/><rect class="b" x="494" y="8" width="136" height="46"/><text x="506" y="27">Monitor</text><text x="506" y="45" class="m">drift, cost</text><text x="10" y="80" class="m">When quality drops: collect new data, retrain, redeploy</text></svg></div>

## The exam in short
MLA-C02 has **50 scored and 15 unscored questions**, and you can't tell which is which. Questions are multiple choice or multiple response. Unanswered questions count as wrong, so **always answer**. The result is a score from 100 to 1,000, and **720** passes. The domains count 28% (data), 24% (models), 24% (deployment) and 24% (operations and security).

## Two kinds of models
- **Traditional ML**: you train a model on your own table of examples to answer one question: *will this customer leave?*, *what will sales be?* You usually need **labels** (the known answer for past examples).
- **Foundation models (FMs)**: huge models already trained by someone else on broad data. You steer one with a **prompt**, give it your documents (**RAG**) or **fine-tune** it. Large language models (LLMs) are FMs for text.

The exam covers both. A prediction from a table of numbers usually points to traditional ML; understanding or generating free text usually points to an FM.

## Words you'll meet everywhere
| Term | Meaning |
|---|---|
| **Feature** | an input column the model learns from (age, price) |
| **Label / target** | the answer to predict |
| **Training** | finding the model's internal numbers (parameters) from data |
| **Inference** | using the trained model to get predictions |
| **Hyperparameter** | a setting you choose before training (learning rate) |
| **Token** | a piece of a word; LLM limits and prices are counted in tokens |
| **Embedding** | a list of numbers that captures meaning, so similar things sit close together |

## The AWS services at the centre
- **Amazon SageMaker AI**: build, train, tune and host your own models. Training and hosting run on managed instances that you choose.
- **Amazon Bedrock**: call FMs from several providers through an API, with knowledge bases, guardrails and evaluations around them. Nothing to host.
- **Amazon Bedrock AgentCore**: run AI **agents** (programs where a model decides which tools to call) in production.
- **Amazon S3**: the usual home for training data, model files and logs. Almost every ML service reads from it and writes to it.

## AWS basics you need
A **Region** is a geographic area; it has several isolated **Availability Zones**. A **VPC** is your private network. An **IAM role** is a set of permissions that a service or person borrows temporarily. If any of these are new, the Solutions Architect trainer in this repository explains them from scratch.

## Exam traps
- "No infrastructure to manage" and "call a model through an API" → Bedrock. "Full control over the algorithm, container or instance" → SageMaker AI.
- Training happens now and then; inference runs all day. Cost questions usually hide in inference.
- A parameter is learned; a hyperparameter is chosen by you.

## Recap
- Lifecycle: prepare data → build → deploy → monitor → repeat.
- SageMaker AI for your own models, Bedrock for foundation models, AgentCore for agents.
- S3 is the common storage layer.
