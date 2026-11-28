# RepoRAG baseline snapshot

Captured: 2026-11-24

## Source snapshot

- Git HEAD: `4780357c504f22050abb29b039aa83e35cd60dd4` (commit date: 2026-06-06).
- The working tree was dirty at capture time. In particular, `backend/rag/query_engine.py` in HEAD configures `llama-3.3-70b-versatile`, while the working tree configures `openai/gpt-oss-120b`. The current README edits and the uncommitted application changes are not represented by the HEAD hash.
- Metrics below are copied from the README; they are not reproduced by a checked-in evaluation run.

## Implemented pipeline configuration

| Component | Observed configuration |
|---|---|
| Generator (working tree) | `openai/gpt-oss-120b` via Groq |
| Generator (HEAD) | `llama-3.3-70b-versatile` via Groq |
| Embeddings | `all-MiniLM-L6-v2`, CPU, normalized embeddings |
| Chunk size | Standard files: 256 estimated tokens × 4 characters = 1,024 characters. Notebooks: 350 × 4 = 1,400 characters. |
| Chunk overlap | Standard files: 0 characters when cleaned content is under 2,048 characters; otherwise 40 × 4 = 160 characters. Notebooks: 160 characters. |
| Retriever | Chroma vector MMR only. No BM25 retriever is implemented in the inspected source. |
| Adaptive retrieval | `k`: 4/6/8 and `fetch_k`: 12/16/24 for short/medium/long questions; `lambda_mult`: 0.65. |
| RRF | Not implemented in the inspected source; weights/constant: TODO. |
| Reranker | No cross-encoder reranker is implemented in the inspected source. README claims `ms-marco-MiniLM-L-6-v2` and top 5; actual implementation top-n: N/A. |
| Prompt | `SYSTEM_PROMPT` in `backend/rag/query_engine.py`. |

## README-reported baseline metrics

The README says evaluation used 10 questions against `pranavjhaprof/Red-wine`.

| Metric | README-reported value | Reproducible evidence |
|---|---:|---|
| Faithfulness | 0.38 | TODO: evaluation script, question set, RAGAS configuration, and raw result artifact are not checked in. |
| Context recall | 0.10 | TODO: evaluation script, question set, RAGAS configuration, and raw result artifact are not checked in. |
| Context precision | 0.00 | TODO: evaluation script, question set, RAGAS configuration, and raw result artifact are not checked in. |
| Total latency | ~1.85 s (README also reports ~45 ms index load and ~1,800 ms retrieval/rerank/LLM) | TODO: benchmark script, hardware, sample count, warm/cold protocol, and raw timings are not checked in. |

The README attributes low context scores to 120-character chunk previews. The source and evaluation artifacts needed to verify that explanation were not found in the tracked tree. The README's hybrid retrieval and reranking claims also do not match the inspected implementation, which currently performs vector MMR retrieval without BM25, RRF, or a reranker.
