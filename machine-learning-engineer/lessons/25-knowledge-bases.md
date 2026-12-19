# Bedrock Knowledge Bases and retrieval pipelines

**Why it matters:** Knowledge Bases are AWS's ready-made RAG. Know the parts, the two APIs and what to change when answers are poor.

<div class="dia"><svg viewBox="0 0 640 124" role="img" aria-label="Ingestion: documents in S3 are parsed, chunked, embedded and stored. Query: the question is embedded, matching chunks are retrieved, reranked and passed to the model."><rect class="b" x="10" y="8" width="189" height="46"/><text x="22" y="27">S3 documents</text><line class="ln" x1="199" y1="31" x2="225" y2="31"/><path class="f" d="M218 27L225 31L218 35z"/><rect class="y" x="225" y="8" width="189" height="46"/><text x="237" y="27" class="ty">Sync</text><text x="237" y="45" class="ty">chunk, embed</text><line class="ln" x1="415" y1="31" x2="441" y2="31"/><path class="f" d="M434 27L441 31L434 35z"/><rect class="b" x="441" y="8" width="189" height="46"/><text x="453" y="27">Vector store</text><rect class="b" x="10" y="66" width="136" height="46"/><text x="22" y="85">Question</text><line class="ln" x1="146" y1="89" x2="172" y2="89"/><path class="f" d="M164 85L172 89L164 93z"/><rect class="y" x="172" y="66" width="136" height="46"/><text x="184" y="85" class="ty">Retrieve</text><text x="184" y="103" class="ty">top matches</text><line class="ln" x1="307" y1="89" x2="333" y2="89"/><path class="f" d="M326 85L333 89L326 93z"/><rect class="b" x="333" y="66" width="136" height="46"/><text x="345" y="85">Rerank</text><line class="ln" x1="468" y1="89" x2="494" y2="89"/><path class="f" d="M488 85L494 89L488 93z"/><rect class="b" x="494" y="66" width="136" height="46"/><rect class="g" x="494" y="66" width="6" height="46"/><text x="506" y="85">Answer</text><text x="506" y="103" class="m">with citations</text></svg></div>

## Two ways to build one
- **Managed knowledge base** (recommended by AWS): Bedrock runs ingestion, storage, indexing, retrieval and reranking for you.
- **Customer-managed**: you choose the vector store (OpenSearch, Aurora, S3 Vectors, Neptune Analytics and others), embedding model and settings, and you can access the store directly.

You can also connect a **structured** source such as Amazon Redshift: Bedrock turns the question into **SQL**. No embeddings needed.

## The two APIs
| API | Returns | Use when |
|---|---|---|
| **Retrieve** | the matching chunks | you build the prompt yourself or use another model |
| **RetrieveAndGenerate** | a finished answer **with citations** | you want the whole RAG flow in one call |

## Keeping it fresh
Changes in S3 **aren't visible until you sync** the data source. Syncing is **incremental**: only added, changed or deleted documents are processed. To automate it: S3 event → **EventBridge** → Lambda or Step Functions → `StartIngestionJob`. For changes that can't wait, **direct ingestion** adds or removes documents in one step.

Changed the **chunking or embedding model**? You need to ingest everything again: create a new data source or knowledge base, test it, then switch.

## Tuning retrieval
| Setting | Effect |
|---|---|
| **Number of results** | default **up to 5**; more context, more tokens and noise |
| **Search type** | **hybrid** (words + meaning) or **semantic** |
| **Metadata filter** | only documents that match, such as department or year |
| **Reranking model** | reorders results by relevance to the question |
| **Query decomposition** | splits complex questions |

Hybrid search depends on the vector store: it's supported for RDS, OpenSearch Serverless and MongoDB.

With **hierarchical chunking** you may get fewer results than requested, because child chunks with the same parent are merged.

## Access per user
Store an access level or tenant as metadata and apply a **filter taken from the user's verified identity**, never from the prompt text.

## Exam traps
- "New documents aren't in the answers" → the data source wasn't synced.
- "Users must see sources" → RetrieveAndGenerate returns citations.
- Totals and averages from a warehouse → structured knowledge base (SQL), not vector search.

## Recap
- Managed for least effort, customer-managed for control.
- Retrieve gives chunks, RetrieveAndGenerate gives a cited answer.
- Sync after every change; filter with metadata; rerank for precision.
