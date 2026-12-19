# Embeddings and vector stores

**Why it matters:** search by meaning, RAG and recommendations all run on embeddings. You need to know how to create them and which store to keep them in.

<div class="dia"><svg viewBox="0 0 640 66" role="img" aria-label="A text passage goes through an embedding model, becomes a vector of 1,024 numbers, and is stored in a vector index that answers similarity searches."><rect class="b" x="10" y="8" width="136" height="46"/><text x="22" y="27">Text or image</text><line class="ln" x1="146" y1="31" x2="172" y2="31"/><path class="f" d="M164 27L172 31L164 35z"/><rect class="y" x="172" y="8" width="136" height="46"/><text x="184" y="27" class="ty">Embedding model</text><line class="ln" x1="307" y1="31" x2="333" y2="31"/><path class="f" d="M326 27L333 31L326 35z"/><rect class="b" x="333" y="8" width="136" height="46"/><text x="345" y="27">Vector</text><text x="345" y="45" class="m">1,024 numbers</text><line class="ln" x1="468" y1="31" x2="494" y2="31"/><path class="f" d="M488 27L494 31L488 35z"/><rect class="b" x="494" y="8" width="136" height="46"/><text x="506" y="27">Vector index</text><text x="506" y="45" class="m">nearest match</text></svg></div>

## Embeddings
An **embedding model** turns text or an image into a **vector**, a list of numbers. Things with similar meaning get vectors that point in similar directions, so "car won't start" finds "engine failure" without sharing a word. Similarity is usually measured with **cosine similarity**.

- **Amazon Titan Text Embeddings V2**: up to **8,192 tokens** of input; output size **1,024 (default), 512 or 256**.
- **Amazon Titan Multimodal Embeddings G1**: puts **text and images in the same space**, so a text query can find a picture.

Smaller vectors cost less to store and search, with slightly lower accuracy.

**Golden rule:** use the **same embedding model** for documents and queries. If you change the model, **re-embed everything**: vectors from different models can't be compared.

## Choosing a vector store
| Store | Choose it when |
|---|---|
| **OpenSearch Service / Serverless** | low latency, large scale, **hybrid** search (words + meaning), rich filters |
| **Aurora or RDS for PostgreSQL with pgvector** | your data is already in PostgreSQL and you want SQL joins with vectors |
| **Amazon S3 Vectors** | huge collections queried **infrequently**, at the lowest cost |
| **Neptune Analytics** | relationships between items matter (**GraphRAG**) |
| **DocumentDB**, **MemoryDB** | you already use MongoDB-style documents, or need in-memory speed |

**S3 Vectors** gives sub-second latency for infrequent queries and about 100 milliseconds for frequent ones, with no infrastructure. You can export an index to OpenSearch Serverless when you need more speed.

## Index basics
Comparing a query with every vector is exact but slow. An **approximate** index such as **HNSW** checks only promising neighbours: much faster, slightly less accurate, and it uses more memory.

**Metadata** (department, date, language) stored with each vector lets you **filter** before or during the search, which improves relevance and can enforce who sees what.

## Exam traps
- "Lowest cost, queries now and then, billions of vectors" → S3 Vectors.
- "Already on PostgreSQL" → pgvector, not a new database.
- Results turned to nonsense after an embedding model upgrade → old documents weren't re-embedded.

## Recap
- Embeddings turn meaning into distance.
- Same model for documents and queries, always.
- OpenSearch for speed and hybrid search, pgvector for PostgreSQL, S3 Vectors for low cost.
