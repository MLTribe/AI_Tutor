# MODULE SPEC — UI / Integration / Demo / QA

**Status:** Skeleton (owner to draft v1)
**Owner:** Member 9 — UI / Integration / Demo / QA
**Branch:** `feature/ui-integration`
**Aligns with:** `PROJECT_SPEC.md` §10

> Skeleton: pre-filled with plan-derived facts. Owner must fill in TBD sections **before** writing code.

## 1. Purpose

Surface every module behind one UI/API. Wire the modules into the end-to-end student journey. Produce a reproducible demo and integration tests.

## 2. Scope (MVP)

Streamlit or simple API + minimal frontend. One complete journey: chapter selection → paper → submit → score → weakness → remediation → doubt chat. Do NOT expose features not implemented behind the UI.

## 3. Inputs

- All module APIs from Members 2–8.
- Student knowledge profile (Member 7).

## 4. Outputs

- `app.py` or `src/api/main.py`.
- `DEMO_SCRIPT.md` — step-by-step demo run-through.
- `INTEGRATION_TESTS.md` — manual + automated coverage.
- `tests/test_end_to_end.py` — golden-path automated test.
- Demo screenshots into `artifacts/screenshots/`.

## 5. Dependencies

- Consumes: all of 2–8.
- Consumers: Evaluation Harness (10 — reads demo outputs).

## 6. Anti-hallucination obligations

- UI must not expose unsupported features (no "ICSE" toggle if not implemented).
- Refusal messages must surface verbatim from Tutor/RAG, not paraphrased.

## 7. Acceptance criteria (from plan §7)

- Demo runs locally.
- One complete student journey works.
- UI does not expose unsupported features.
- Final output is reproducible.

## 8. Deliverables (from plan §7)

- `app.py` or `src/api/main.py`
- `DEMO_SCRIPT.md`
- `INTEGRATION_TESTS.md`
- `tests/test_end_to_end.py`
- `specs/MODULE_SPEC_UI.md` (this file, v1)
- `exports/member9.md`
- `agent_usage/member9_agent_usage.md`

## 9. Tests

TBD by owner. At minimum: golden-path E2E test, refusal-surface test, reproducibility test (same seed → same demo output).

## 10. Open questions

- [ ] Streamlit vs FastAPI + lightweight frontend?
- [ ] How is the demo seed pinned (LLM + retrieval determinism)?
- [ ] What "time taken" signal is captured for Member 7's analytics?
