# Evaluating generative AI and RAG

**Why it matters:** there is no single right answer for a summary or a chat reply. The exam wants the evaluation method that fits the task.

<div class="dia"><svg viewBox="0 0 640 66" role="img" aria-label="Three evaluation methods from cheap to expensive: automatic metrics, a language model as judge, and human reviewers."><rect class="b" x="10" y="8" width="189" height="46"/><rect class="g" x="10" y="8" width="6" height="46"/><text x="22" y="27">Automatic metrics</text><text x="22" y="45" class="m">fast, shallow</text><line class="ln" x1="199" y1="31" x2="225" y2="31"/><path class="f" d="M218 27L225 31L218 35z"/><rect class="y" x="225" y="8" width="189" height="46"/><text x="237" y="27" class="ty">LLM as judge</text><text x="237" y="45" class="ty">scales, nuanced</text><line class="ln" x1="415" y1="31" x2="441" y2="31"/><path class="f" d="M434 27L441 31L434 35z"/><rect class="b" x="441" y="8" width="189" height="46"/><rect class="r" x="441" y="8" width="6" height="46"/><text x="453" y="27">Human review</text><text x="453" y="45" class="m">slow, trusted</text></svg></div>

## Text metrics
| Metric | Compares | Typical use |
|---|---|---|
| **BLEU** | word sequences, **precision**-oriented | **translation** |
| **ROUGE** | word overlap, **recall**-oriented | **summarization** |
| **BERTScore** | **meaning**, using embeddings | paraphrases, summaries |
| **Semantic similarity** | embedding distance of whole texts | question answering |
| **Exact match / F1** | the words of short answers | extraction, Q&A |
| **Perplexity** | how surprised the model is; lower is better | language modelling |

BLEU and ROUGE need a **reference answer** and punish correct answers that use different words. BERTScore doesn't mind different wording.

## Amazon Bedrock evaluations
- **Programmatic (automatic)**: computed scores for **accuracy, robustness and toxicity** on built-in or your own datasets. Robustness tests small changes to the input, such as typos.
- **LLM-as-a-judge**: a second **evaluator model** scores answers for correctness, helpfulness, harmfulness and more, with an explanation. You can write custom metrics.
- **Human evaluation**: your own team or experts rate answers for tone, brand voice and subtle quality.

You can also bring answers produced elsewhere and have only those scored.

Check the judge now and then against human ratings; judges can favour longer answers or their own family's style.

## Evaluating RAG: two halves
| Half | Metrics | Low score means |
|---|---|---|
| **Retrieval** | **context relevance**, **context coverage** | fix chunks, search, filters |
| **Generation** | **faithfulness**, correctness, completeness, citation precision | fix prompt or model |

**Faithfulness** asks: is the answer supported by the retrieved text? Low faithfulness = **hallucination**. Bedrock has **retrieve-only** jobs for the first half and **retrieve-and-generate** jobs for both.

## Human in the loop
Send **low-confidence** or high-risk outputs to a person, and use their corrections as new training data. Amazon A2I provided this workflow but is closed to new customers; you can build the same idea with Step Functions waiting for a human answer.

## A useful routine
Keep a **golden dataset**: real questions with approved answers. Run it on every change of prompt, model or retrieval setting, and compare.

## Exam traps
- Translation → BLEU; summary → ROUGE; same meaning in other words → BERTScore.
- Right passages retrieved but wrong answer → generation problem, not chunking.
- "Thousands of answers, nuanced quality, low cost" → LLM-as-a-judge.

## Recap
- Automatic for speed, judge for scale and nuance, humans for trust.
- Measure retrieval and generation separately.
- Faithfulness catches hallucinations.
