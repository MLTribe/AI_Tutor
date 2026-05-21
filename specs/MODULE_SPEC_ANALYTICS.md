# MODULE SPEC — Weakness Detection / Student Mastery Model

**Status:** Skeleton (owner to draft v1)
**Owner:** Member 7 — Weakness Detection / Student Mastery Model
**Branch:** `feature/weakness-detection`
**Aligns with:** `PROJECT_SPEC.md` §4.5, §6

> Skeleton: pre-filled with plan-derived facts. Owner must fill in TBD sections **before** writing code.

## 1. Purpose

Maintain the student knowledge profile. Track per-topic accuracy, attempts, time, and confidence; compute mastery scores; surface weakest topics with recommendation reasons.

## 2. Scope (MVP)

Single-student profile (no multi-tenant). Topic-level granularity within the 2–3 chosen chapters.

## 3. Inputs

- Evaluation results (Member 6, `PROJECT_SPEC.md` §4.4).
- Question metadata (topic, difficulty) from Generator + Tagger.

## 4. Outputs

Student knowledge profile entries (TBD shape — owner to finalize). At minimum:

- per-topic accuracy
- per-topic attempt count
- per-topic time taken
- mastery score
- weakest-topic list with recommendation reason

Storage choice TBD (open question 1 below).

## 5. Dependencies

- Upstream: Evaluation (6), Generator (4), Tagger (5).
- Consumers: Tutor (8 — for remediation personalization), UI (9), Evaluation Harness (10).

## 6. Anti-hallucination obligations

- Recommendation reason must be derived from logged attempts (not invented).
- Mastery scores computed by code, never hand-written.

## 7. Acceptance criteria (from plan §7)

- Tracks topic-wise accuracy.
- Tracks attempts and time taken.
- Computes mastery score per topic.
- Identifies weakest topics.
- Produces recommendation reason.

## 8. Deliverables (from plan §7)

- `src/analytics/student_profile.py`
- `src/analytics/mastery_tracker.py`
- `src/analytics/weakness_detector.py`
- `tests/test_weakness_detector.py`
- `specs/MODULE_SPEC_ANALYTICS.md` (this file, v1)
- `exports/member7.md`
- `agent_usage/member7_agent_usage.md`

## 9. Tests

TBD by owner. At minimum: simulated-attempt weakest-topic test, mastery monotonicity test, recommendation-reason presence test.

## 10. Open questions

- [ ] Storage: SQLite, JSON file, in-memory dict?
- [ ] Mastery formula: rolling accuracy, IRT-style, Bayesian, weighted by difficulty?
- [ ] Time-taken signal: collected by UI (Member 9) — what's the shape?
- [ ] Cold-start behavior with zero attempts?
