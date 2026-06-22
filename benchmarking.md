# Benchmarking — Vector Search / pgvector

Reference for the industry-standard benchmarks, datasets, and metrics used to
evaluate vector-search performance, with focus on what's relevant to pgvector
and LLM/RAG workloads.

Key distinction up front: **vector-search performance** benchmarks (speed/recall
of the index) are separate from **embedding-quality** benchmarks (relevance of
the model). pgvector work lives in the first bucket but is driven by datasets
from the LLM world.

## 1. Performance benchmarks (where pgvector appears)

Universal axis: **recall@k vs. throughput (QPS)** at fixed recall, plus build
time and index size.

| Benchmark | What it is | Why it's standard |
|---|---|---|
| **ANN-Benchmarks** (ann-benchmarks.com) | De-facto reference harness (Aumüller/Bernhardsson). Plots recall@10 vs QPS. pgvector is a first-class entry. | Most pgvector blog posts reproduce its methodology; pgvector author maintains a fork. |
| **VectorDBBench** (Zilliz/Milvus) | Apples-to-apples across vector DBs incl. pgvector: QPS, p99 latency, recall, load time, **$/QPS**. | Most-cited "pgvector vs Pinecone/Milvus/Qdrant/Weaviate" source. |
| **Big ANN Benchmarks** (NeurIPS) | Billion-scale, with filtered / out-of-distribution / streaming / sparse tracks. | Academic/competition standard; where DiskANN-style methods (cf. pgvectorscale) are evaluated. |

## 2. Datasets

### LLM / embedding datasets (the "AI-relevant" ones)
- **OpenAI `text-embedding-ada-002` / `-3`** — 1536-dim (or 3072), often on
  DBpedia. The common "realistic RAG" config.
- **Cohere Wikipedia embeddings** — 768-dim multilingual, 1M–50M scale (used in
  Timescale pgvector / pgvectorscale posts).
- **LAION** — text-to-image; used for the **out-of-distribution** track (query
  embeddings from a different model than the corpus — realistic for RAG).

### Classic ANN datasets (ubiquitous, not LLM-specific)
- **SIFT1M / SIFT1B (BIGANN)** — 128-dim
- **GIST1M** — 960-dim
- **GloVe** — word vectors (angular/cosine)
- **Deep1B** — 96-dim
- **Fashion-MNIST**, **NYTimes**

## 3. Metrics reported for pgvector

- **Recall@10 / Recall@100** at target QPS (headline tradeoff curve)
- **QPS** and **latency p50/p95/p99**
- **Index build time** and **index size / memory footprint**
- **Insert / update throughput** (streaming / incremental)

Swept against pgvector tunables:
- **HNSW**: `m`, `ef_construction`, `ef_search`
- **IVFFlat**: `lists`, `probes`

## 4. NOT performance — embedding/RAG quality (orthogonal)

Sometimes cited alongside pgvector numbers but measure different things:
- **MTEB**, **BEIR** — retrieval relevance of the *embedding model* (nDCG, MAP).
  Tells you which embedding to use, not how fast pgvector serves it.
- **RAGAS** and similar — end-to-end RAG answer quality (a higher layer still).

## 5. Plan for this project

- Primary harness: **ANN-Benchmarks** (pgvector built in) for tuning HNSW/IVFFlat.
- Competitive comparisons: **VectorDBBench**.
- Disk/streaming/filtered work: **Big ANN** tracks + **pgvectorscale** setup as
  references.

### TODO / open items
- [ ] Pick a baseline dataset (SIFT1M for quick iteration vs. OpenAI-1536 for realism).
- [ ] Stand up a reproducible ANN-Benchmarks run against the local build.
- [ ] Record baseline recall@10 / QPS before any code changes.
- [ ] Decide index params sweep ranges (HNSW m / ef_*, IVFFlat lists / probes).

_Last updated: 2026-06-21_
