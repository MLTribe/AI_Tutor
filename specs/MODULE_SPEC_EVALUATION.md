# MODULE SPEC — Automatic Evaluation / Rubric Scoring

**Status:** Skeleton (owner to draft v1)
**Owner:** Member 6 — Automatic Evaluation / Rubric Scoring
**Branch:** `feature/answer-evaluation`
**Aligns with:** `PROJECT_SPEC.md` §4.4, §6

> Skeleton: pre-filled with plan-derived facts. Owner must fill in TBD sections **before** writing code.

## 1. Purpose

Score student answers. Objective questions deterministically; subjective answers via rubric/context with reasoning and confidence. Produces feedback usable by Analytics (Member 7) and Tutor (Member 8).

## 2. Scope (MVP)

- MCQ → deterministic check.
- Short-answer + long-answer → rubric evaluation with explicit `rubric_id`.
- Math step scoring for at least one chapter's solution flow.

## 3. Inputs

- Question record (with `source_context_id`).
- Student answer (string / option index).
- Rubric / marking scheme keyed by `rubric_id` (TBD: where are rubrics stored?).

## 4. Outputs

Evaluation result per `PROJECT_SPEC.md` §4.4:

- `question_id`, `score`, `max_score`
- `rubric_id` or `marking_scheme_id` — REQUIRED
- `reason`, `confidence`, `feedback`

## 5. Dependencies

- Upstream: Generator (4), Tagger (5), RAG (3 — for rubric context).
- Consumers: Analytics (7), Tutor (8), UI (9), Evaluation Harness (10).

## 6. Anti-hallucination obligations

- Invariants 3, 6, 8 from `PROJECT_SPEC.md` §6.
- No score generated without a rubric/context reference.
- Subjective scoring must include `reason` and `confidence`.

## 7. Acceptance criteria (from plan §7)

- MCQ answers checked deterministically.
- Subjective answer scored against rubric.
- Feedback includes missing concept or wrong step.
- Evaluation output includes score, reason, and confidence.
- No score generated without rubric/context.

## 8. Deliverables (from plan §7)

- `src/evaluation/objective_checker.py`
- `src/evaluation/rubric_evaluator.py`
- `src/evaluation/math_step_scorer.py`
- `tests/test_evaluator.py`
- `specs/MODULE_SPEC_EVALUATION.md` (this file, v1)
- `exports/member6.md`
- `agent_usage/member6_agent_usage.md`

## 9. Tests

TBD by owner. At minimum: MCQ accuracy test, rubric consistency on labeled answers, missing-rubric rejection test, math-step partial-credit test.

## 10. Open questions

- [ ] Rubric storage format and location?
- [ ] LLM provider for subjective scoring? Token budget per evaluation?
- [ ] How is consistency measured (re-run variance)?
- [ ] Math step scoring — symbolic (SymPy) or LLM-based?
