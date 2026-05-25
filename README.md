# retrieval-engine

**Retrieval Engine — Hybrid Search (Dense + BM25)**

Implements the full retrieval pipeline:
1. **Embed User Question** — local sentence-transformers embeddings (no cloud)
2. **Query Creator Agent** — Claude reformulates the user query into 3 academic search queries
3. **Hybrid Search** — Reciprocal Rank Fusion of dense (ChromaDB) + sparse (BM25) retrieval

## Components
- `embedder.py` — Local sentence-transformers encoder (`all-MiniLM-L6-v2`)
- `bm25.py` — BM25Okapi sparse index with pickle persistence
- `hybrid_search.py` — RRF fusion of dense + sparse results
- `query_agent.py` — Claude-powered query classification and reformulation

## Part of
[joseph-isaac-kaggle](https://github.com/joseph-isaac-kaggle) — multi-agent Kaggle RAG system
