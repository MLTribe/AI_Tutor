# MODULE SPEC — RAG + Embedding Retrieval

**Status:** Skeleton (owner to draft v1)
**Owner:** Member 3 — RAG + Embedding Retrieval
**Branch:** `feature/rag-retrieval`
**Aligns with:** `PROJECT_SPEC.md` §3, §4.1, §4.2, §6

> Skeleton: pre-filled with plan-derived facts. Owner must fill in TBD sections **before** writing code.

## 1. Purpose

Provide grounded context for every downstream consumer (generator, tutor, evaluator). Returns top-k syllabus/study-material chunks with metadata; detects out-of-syllabus and low-confidence queries.

## 2. Scope (MVP)

Chunking + embedding + retrieval over the chosen 2–3 chapters of CBSE Class 10 Mathematics. No multi-board indexing.

## 3. Inputs

- Syllabus JSON from Member 2 (`data/syllabus/cbse_class10_math.json`).
- Source study material (TBD: NCERT chapter text? supplementary notes?).
- Query string + (board, grade, subject, chapter) filter.

## 4. Outputs

Canonical RAG response (see `PROJECT_SPEC.md` §4.1):

```json
{
  "answer": "...",
  "board": "CBSE",
  "grade": "10",
  "subject": "Mathematics",
  "chapter": "Quadratic Equations",
  "sources_used": ["chunk_12", "chunk_19"],
  "confidence": 0.84,
  "out_of_syllabus": false
}
```

Out-of-syllabus / low-confidence: use refusal shape in `PROJECT_SPEC.md` §4.2.

## 5. Dependencies

- Upstream: Syllabus ingestion (Member 2).
- Consumers: Generator (4), Tutor (8), Evaluation Harness (10).

## 6. Anti-hallucination obligations

- Invariants 1, 4, 5 from `PROJECT_SPEC.md` §6.
- Every retrieval response includes `sources_used` (may be empty only on refusal).
- Confidence threshold for "low confidence" — TBD by owner, must be documented here before code.

## 7. Acceptance criteria (from plan §7)

- Query retrieves relevant syllabus/topic chunks.
- Retrieval returns source metadata.
- Out-of-syllabus query returns low-confidence/refusal flag.
- No generated answer is allowed without retrieved context.

## 8. Deliverables (from plan §7)

- `src/rag/chunker.py`
- `src/rag/embedder.py`
- `src/rag/retriever.py`
- `tests/test_retriever.py`
- `specs/MODULE_SPEC_RAG.md` (this file, v1)
- `exports/member3.md`
- `agent_usage/member3_agent_usage.md`

## 9. Tests

TBD by owner. At minimum: curated query → expected top-k chunk test, out-of-syllabus refusal test, low-confidence threshold test.

## 10. Open questions

- [ ] Embedding model: local (e.g. sentence-transformers) vs hosted (OpenAI, Cohere)?
- [ ] Vector store: FAISS / Chroma / in-memory?
- [ ] Chunk size + overlap?
- [ ] Confidence scoring: similarity threshold vs reranker?
- [ ] What counts as "study material" beyond the syllabus JSON?
