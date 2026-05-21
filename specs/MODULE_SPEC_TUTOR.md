# MODULE SPEC — Remediation + Tutor Chatbot

**Status:** Skeleton (owner to draft v1)
**Owner:** Member 8 — Remediation + Tutor Chatbot
**Branch:** `feature/tutor-chat`
**Aligns with:** `PROJECT_SPEC.md` §4.1, §4.2, §6

> Skeleton: pre-filled with plan-derived facts. Owner must fill in TBD sections **before** writing code.

## 1. Purpose

Generate explanations, short notes, revision cards, and doubt-solving responses. All output grounded in retrieved context; guardrails refuse out-of-syllabus or low-confidence queries.

## 2. Scope (MVP)

- Doubt-solving chat at board/grade level for the 2–3 chosen chapters.
- Short notes + revision cards + extra-practice generation triggered from weakest-topic signal.

## 3. Inputs

- Student query (free text).
- (board, grade, subject, chapter) filter.
- Student knowledge profile (Member 7).
- RAG retrieval (Member 3).

## 4. Outputs

- Tutor response in `PROJECT_SPEC.md` §4.1 shape (must include `sources_used`).
- Refusal in §4.2 shape for out-of-syllabus / low-confidence queries.
- Remediation bundles: notes, revision cards, extra-practice question references.

## 5. Dependencies

- Upstream: RAG (3), Analytics (7).
- Consumers: UI (9), Evaluation Harness (10).

## 6. Anti-hallucination obligations

- Invariants 1, 4, 5, 7 from `PROJECT_SPEC.md` §6.
- Guardrails are a first-class submodule (`guardrails.py`), not inline checks.

## 7. Acceptance criteria (from plan §7)

- Explains answer at board/grade level.
- Uses retrieved syllabus/material context.
- Refuses or redirects out-of-syllabus queries.
- Generates short notes / revision cards / extra questions.
- Does not hallucinate unsupported facts.

## 8. Deliverables (from plan §7)

- `src/tutor/tutor_chat.py`
- `src/tutor/remediation.py`
- `src/tutor/guardrails.py`
- `tests/test_tutor_guardrails.py`
- `specs/MODULE_SPEC_TUTOR.md` (this file, v1)
- `exports/member8.md`
- `agent_usage/member8_agent_usage.md`

## 9. Tests

TBD by owner. At minimum: in-syllabus answer cites context test, out-of-syllabus refusal test, low-confidence redirect test, no-hallucination spot-check on curated prompts.

## 10. Open questions

- [ ] LLM provider — same as Generator/Evaluator? Shared cost budget?
- [ ] Grade-level register check — how is "Class 10 appropriate" verified?
- [ ] Revision card format — flashcard JSON? Markdown?
- [ ] How does extra-practice generation interact with Member 4's generator?
