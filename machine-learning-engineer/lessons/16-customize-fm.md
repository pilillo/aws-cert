# Prompting, RAG or fine-tuning?

**Why it matters:** this is the central generative AI decision of the exam: the cheapest change that solves the problem wins.

<div class="dia"><svg viewBox="0 0 640 66" role="img" aria-label="Order of customization effort: prompt engineering first, then retrieval augmented generation, then fine-tuning, then continued pre-training."><rect class="b" x="10" y="8" width="136" height="46"/><rect class="g" x="10" y="8" width="6" height="46"/><text x="22" y="27">Prompting</text><text x="22" y="45" class="m">minutes</text><line class="ln" x1="146" y1="31" x2="172" y2="31"/><path class="f" d="M164 27L172 31L164 35z"/><rect class="y" x="172" y="8" width="136" height="46"/><text x="184" y="27" class="ty">RAG</text><text x="184" y="45" class="ty">days</text><line class="ln" x1="307" y1="31" x2="333" y2="31"/><path class="f" d="M326 27L333 31L326 35z"/><rect class="y" x="333" y="8" width="136" height="46"/><text x="345" y="27" class="ty">Fine-tuning</text><text x="345" y="45" class="ty">weeks</text><line class="ln" x1="468" y1="31" x2="494" y2="31"/><path class="f" d="M488 27L494 31L488 35z"/><rect class="b" x="494" y="8" width="136" height="46"/><rect class="r" x="494" y="8" width="6" height="46"/><text x="506" y="27">Pre-training</text><text x="506" y="45" class="m">most costly</text></svg></div>

## Choose by what is missing
| The model lacks… | Use |
|---|---|
| clear instructions | **prompt engineering** |
| **facts**: private, recent or changing | **RAG** |
| a **behaviour**: style, format, specialised task | **fine-tuning** |
| a domain's **language** | **continued pre-training** |
| low cost at the same quality | **distillation** to a smaller model |

Fine-tuning is a poor way to add facts that change: you'd retrain each time, and it can't cite a source. RAG can be combined with fine-tuning.

## Prompt engineering
- **Zero-shot**: instructions only. **Few-shot**: add a few examples of input and output.
- **Chain-of-thought**: ask for step-by-step reasoning on complex problems.
- **System prompt**: role, rules and limits for the whole conversation.
- Separate instructions from data with clear markers, say what the output should look like, and put the **question at the end** of a long prompt.

## RAG patterns
**Retrieval Augmented Generation** finds relevant passages and adds them to the prompt.
- **Naive RAG**: search, then answer.
- **Hybrid search**: combines **keywords and meaning**. Helps with product codes, names and abbreviations.
- **Reranking**: a second model reorders the results so the best passages come first.
- **Query decomposition**: splits a complicated question into smaller ones.
- **GraphRAG**: follows relationships between entities across documents.
- **Agentic RAG**: an agent decides what to search, checks the results and searches again.
- **Structured data**: turn the question into **SQL** for numbers that live in tables.

## Tuning the retrieval
Too many irrelevant passages → fewer results, reranking, metadata filters. Relevant passage never found → better chunks, hybrid search, a better embedding model, more results. Test retrieval **separately** from the answer, so you know which half is failing.

## Fine-tuning methods
- **Supervised fine-tuning**: labeled prompt–completion pairs.
- **LoRA / QLoRA** (parameter-efficient): trains small extra matrices and freezes the rest. Much less memory, less forgetting.
- **Reinforcement fine-tuning**: learns from a **reward** that grades answers, through a Lambda function or a judge model.
- **Distillation**: a large **teacher** produces the training answers for a small **student**.

## Exam traps
- "Policies change every week" → RAG, not fine-tuning.
- "Always answer in our JSON style and tone" and prompts aren't enough → fine-tuning.
- Product code `XK-4471` isn't found by semantic search → hybrid search.

## Recap
- Prompt first, then RAG for facts, then fine-tuning for behaviour.
- Hybrid search and reranking are the first retrieval upgrades.
- LoRA makes fine-tuning cheaper and forgets less.
