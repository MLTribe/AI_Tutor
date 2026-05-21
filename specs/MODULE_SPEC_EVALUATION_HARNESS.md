# MODULE SPEC — Evaluation Harness + Trust & Evaluation Dashboard

**Status:** Skeleton (owner to draft v1)
**Owner:** Member 10 — Evaluation, Guardrails & Evidence Dashboard Lead
**Branch:** `feature/evaluation-harness`
**Aligns with:** `PROJECT_SPEC.md` §6, §9

> Skeleton: pre-filled with plan-derived facts. Owner must fill in TBD sections **before** writing code. This module is a real project feature, not just documentation — it ships code (`src/evaluation_harness/`) and a dashboard artifact.

## 1. Purpose

Prove the system is grounded, tested, and built with disciplined agentic coding. Owns the Trust & Evaluation Dashboard that surfaces grounding stats, hallucination flags, test results, export completeness, token discipline, and git history.

## 2. Scope (MVP)

Audit every module for: source IDs on questions, rubric IDs on evaluations, out-of-syllabus refusals, test pass/fail, per-member exports, per-member token logs, git commits per branch. Produce `artifacts/evaluation_dashboard.json` + `artifacts/evaluation_summary.md` + `artifacts/git_history_summary.md`.

## 3. Inputs

- Outputs from all modules (questions, evaluation results, tutor responses).
- `exports/` and `agent_usage/` directories.
- Git history.
- Test results.

## 4. Outputs

- `artifacts/evaluation_dashboard.json` — structured metrics for the dashboard UI.
- `artifacts/evaluation_summary.md` — human-readable summary for `FINAL_REPORT.md`.
- `artifacts/git_history_summary.md` — commits per member / branch.

## 5. Dependencies

- Reads from: every module (2–9).
- Consumers: `FINAL_REPORT.md` (Member 1), demo (Member 9).

## 6. Anti-hallucination obligations

- **All metrics are computed, never hand-written.** This is the module that enforces invariant 6 across the project.
- Missing data (e.g. uncaptured tokens) must be reported honestly as "not captured," never fabricated.

## 7. Acceptance criteria (from plan §7)

- Detects whether generated questions have valid `source_context_id`.
- Detects whether tutor answers include source chunks.
- Flags out-of-syllabus queries correctly.
- Summarizes test pass/fail status.
- Summarizes whether each member has an export file.
- Summarizes whether each member has an agent usage file.
- Summarizes Git commits per member or branch.
- Produces `evaluation_summary.md` for the final report.

## 8. Deliverables (from plan §7)

- `src/evaluation_harness/grounding_eval.py`
- `src/evaluation_harness/generation_eval.py`
- `src/evaluation_harness/rubric_eval_check.py`
- `src/evaluation_harness/export_audit.py`
- `src/evaluation_harness/token_usage_collector.py`
- `src/evaluation_harness/git_history_summary.py`
- `tests/test_evaluation_harness.py`
- `specs/MODULE_SPEC_EVALUATION_HARNESS.md` (this file, v1)
- `artifacts/evaluation_dashboard.json`
- `artifacts/evaluation_summary.md`
- `artifacts/git_history_summary.md`
- `exports/member10.md`
- `agent_usage/member10_agent_usage.md`

## 9. Tests

TBD by owner. At minimum: grounding-check unit tests on synthetic questions, export-audit on a mock exports directory, git-history summary on a tagged set of commits.

## 10. Open questions

- [ ] Token logging mechanism — `/cost` export, wrapper, or honest "not captured"?
- [ ] Dashboard UI — surface inside Member 9's Streamlit app or standalone HTML?
- [ ] How is "out-of-syllabus refusal correctness" verified — labeled query set?
- [ ] What's the run cadence — once at submission, or every commit?
