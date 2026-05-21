# MODULE SPEC — Question Tagging + Difficulty Classifier

**Status:** Skeleton (owner to draft v1)
**Owner:** Member 5 — Question Tagging + Difficulty Classifier
**Branch:** `feature/question-tagging`
**Aligns with:** `PROJECT_SPEC.md` §4.3, §6

> Skeleton: pre-filled with plan-derived facts. Owner must fill in TBD sections **before** writing code.

## 1. Purpose

Tag every question (from the bank and from the generator) with topic, difficulty, marks, and skill tested, plus a confidence score. Provides the labels downstream modules use to filter and personalize.

## 2. Scope (MVP)

Rule-based + embedding-similarity baseline. No trained classifier required unless owner chooses to.

## 3. Inputs

- Question record from generator (`PROJECT_SPEC.md` §4.3).
- Syllabus JSON for topic lookup.

## 4. Outputs

Augments a question record with:

- `topic` (resolved to syllabus topic_id), `chapter`
- `difficulty` ∈ {`easy`, `medium`, `hard`}
- `skill_tested` ∈ {`recall`, `application`, `reasoning`}
- `tagging_confidence` ∈ [0, 1]

## 5. Dependencies

- Upstream: Syllabus (2), Generator (4).
- Consumers: Generator (4 — for constraint satisfaction), Evaluation (6), Analytics (7), UI (9).

## 6. Anti-hallucination obligations

- Confidence must reflect actual classifier output (no hard-coded 1.0).
- Topic must resolve to a syllabus `topic_id`; unknown topic → low confidence + flag.

## 7. Acceptance criteria (from plan §7)

- Tags question to chapter/topic.
- Assigns difficulty: easy / medium / hard.
- Assigns skill tested: recall / application / reasoning.
- Provides confidence score.

## 8. Deliverables (from plan §7)

- `src/tagging/question_tagger.py`
- `src/tagging/difficulty_rules.py`
- `tests/test_question_tagger.py`
- `specs/MODULE_SPEC_TAGGING.md` (this file, v1)
- `exports/member5.md`
- `agent_usage/member5_agent_usage.md`

## 9. Tests

TBD by owner. At minimum: topic-resolution test on labeled questions, difficulty rule coverage test, confidence distribution sanity test.

## 10. Open questions

- [ ] Embedding source — reuse Member 3's embedder or independent?
- [ ] Difficulty rule heuristics — which signals (keyword, marks, length, depth)?
- [ ] How does the tagger interact with the generator — pre- or post-generation?
