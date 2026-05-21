# MODULE SPEC — Practice Paper Generator

**Status:** Skeleton (owner to draft v1)
**Owner:** Member 4 — Practice Paper Generator
**Branch:** `feature/paper-generator`
**Aligns with:** `PROJECT_SPEC.md` §4.3, §6

> Skeleton: pre-filled with plan-derived facts. Owner must fill in TBD sections **before** writing code.

## 1. Purpose

Generate a practice paper from syllabus + question bank + RAG context, satisfying constraints on marks, difficulty, topic, and question type.

## 2. Scope (MVP)

CBSE Class 10 Mathematics, 2–3 chapters. Supports MCQ, short answer, long answer. Single demo target: 10-mark paper on Quadratic Equations.

## 3. Inputs

- Constraints: chapter(s), total marks, difficulty mix, question-type mix.
- Syllabus JSON (Member 2).
- Question bank (`data/question_bank/sample_questions.json` — owned here).
- RAG retrieval (Member 3).

## 4. Outputs

A paper = ordered list of question records. Each record follows `PROJECT_SPEC.md` §4.3:

- `question_id`, `topic`, `chapter`, `difficulty`, `marks`, `question_type`
- `source_context_id` — REQUIRED, comes from RAG response `sources_used`
- (Tagging fields `skill_tested`, `tagging_confidence` added by Member 5 downstream)

## 5. Dependencies

- Upstream: Syllabus (2), RAG (3), Tagger (5 — for re-tagging generated questions).
- Consumers: Evaluation (6), UI (9), Evaluation Harness (10).

## 6. Anti-hallucination obligations

- Invariants 1, 2, 4 from `PROJECT_SPEC.md` §6.
- Total marks must equal requested marks (verified by test, not hand-counted).
- Zero out-of-syllabus questions (verified by test against syllabus JSON).

## 7. Acceptance criteria (from plan §7)

- Generates paper for selected chapter/topic.
- Supports MCQ, short answer, and long answer.
- Each question has topic, difficulty, marks, and `source_context_id`.
- Total marks match requested value.
- No out-of-syllabus questions.

## 8. Deliverables (from plan §7)

- `src/generator/paper_generator.py`
- `src/generator/question_templates.py`
- `data/question_bank/sample_questions.json`
- `tests/test_paper_generator.py`
- `specs/MODULE_SPEC_GENERATOR.md` (this file, v1)
- `exports/member4.md`
- `agent_usage/member4_agent_usage.md`

## 9. Tests

TBD by owner. At minimum: total-marks match test, source-context-id presence test, out-of-syllabus rejection test, question-type-mix constraint test.

## 10. Open questions

- [ ] Generation strategy: template-driven, LLM-driven, or hybrid?
- [ ] If LLM-driven: which provider? token budget per paper?
- [ ] Question bank seed: how many curated questions per chapter?
- [ ] How are duplicate questions detected/avoided across generations?
