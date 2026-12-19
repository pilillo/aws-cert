# Preparing documents for RAG and data for fine-tuning

**Why it matters:** bad answers from a RAG system usually start with bad chunks, and bad fine-tuned models with bad examples. Both are data preparation questions.

<div class="dia"><svg viewBox="0 0 640 100" role="img" aria-label="Documents are parsed, split into chunks, embedded and stored. Fine-tuning data is cleaned, formatted as JSON Lines and split into training and validation files."><rect class="b" x="10" y="8" width="136" height="34"/><text x="22" y="30">RAG:  Parse</text><line class="ln" x1="146" y1="25" x2="172" y2="25"/><path class="f" d="M164 21L172 25L164 29z"/><rect class="y" x="172" y="8" width="136" height="34"/><text x="184" y="30" class="ty">Chunk</text><line class="ln" x1="307" y1="25" x2="333" y2="25"/><path class="f" d="M326 21L333 25L326 29z"/><rect class="b" x="333" y="8" width="136" height="34"/><text x="345" y="30">Embed</text><line class="ln" x1="468" y1="25" x2="494" y2="25"/><path class="f" d="M488 21L494 25L488 29z"/><rect class="b" x="494" y="8" width="136" height="34"/><text x="506" y="30">Store</text><rect class="b" x="10" y="54" width="136" height="34"/><text x="22" y="76">Tune:  Clean</text><line class="ln" x1="146" y1="71" x2="172" y2="71"/><path class="f" d="M164 67L172 71L164 75z"/><rect class="y" x="172" y="54" width="136" height="34"/><text x="184" y="76" class="ty">JSONL pairs</text><line class="ln" x1="307" y1="71" x2="333" y2="71"/><path class="f" d="M326 67L333 71L326 75z"/><rect class="b" x="333" y="54" width="136" height="34"/><text x="345" y="76">Split</text><line class="ln" x1="468" y1="71" x2="494" y2="71"/><path class="f" d="M488 67L494 71L488 75z"/><rect class="b" x="494" y="54" width="136" height="34"/><text x="506" y="76">Train job</text></svg></div>

## Chunking
Documents are cut into **chunks** before embedding. Small chunks match precisely but lose context; big chunks keep context but blur the match. Amazon Bedrock Knowledge Bases offers:

| Strategy | What it does | Good for |
|---|---|---|
| **Default** | about **300 tokens**, keeps sentences whole | a first try |
| **Fixed-size** | you set tokens and **overlap** | uniform text |
| **Hierarchical** | searches small **child** chunks, returns the larger **parent** | long, structured manuals |
| **Semantic** | splits where the meaning changes | mixed topics |
| **None** | each file is one chunk | files you already split |
| **Custom Lambda** | your own logic | special formats |

**Overlap** repeats a little text between neighbours so a sentence cut at the border isn't lost.

## Parsing and metadata
The **default parser** reads **text only**. For tables, charts and images in PDFs, use **Bedrock Data Automation** or a **foundation model as parser**. **Amazon Textract** extracts text, forms and tables from scans.

Add **metadata** (product, year, access level) in a `.metadata.json` file next to each document in S3. Queries can then filter: *only 2026 policies*.

## Data for customizing models
- **Supervised fine-tuning**: labeled **prompt–completion pairs** in a **.jsonl** file, one JSON object per line. Teaches a task, format or tone.
- **Continued pre-training**: large amounts of **unlabeled** text. Teaches a domain's vocabulary.
- **Distillation**: you supply **prompts**; a big **teacher** model writes the answers that train a small **student** model.
- **Reinforcement fine-tuning**: prompts plus a **reward function** that scores the answers.

## Checking the data
Quality beats quantity. Remove duplicates and contradictions, check that each completion really answers its prompt, screen for harmful content and personal data, and keep a **validation set** that never appears in training. Use the same prompt format you'll use in production.

## Exam traps
- Answers cut off mid-procedure → bigger chunks, more overlap or hierarchical chunking.
- "Answers miss figures that are in tables" → advanced parsing, not a bigger model.
- Unlabeled domain text → continued pre-training, not supervised fine-tuning.

## Recap
- Chunk size trades precision for context; hierarchical chunking gives both.
- Default parsing is text only.
- Fine-tuning needs clean prompt–completion pairs in JSON Lines.
