# MODULE SPEC — Syllabus Ingestion

**Status:** Skeleton (owner to draft v1)
**Owner:** Member 2 — Curriculum / Syllabus Ingestion
**Branch:** `feature/syllabus-ingestion`
**Aligns with:** `PROJECT_SPEC.md` §3, §5

> Skeleton: pre-filled with plan-derived facts. Owner must fill in TBD sections **before** writing code. Do not write code against this spec until the SPEC review step is complete.

## 1. Purpose

Build the syllabus hierarchy and load it as source-tagged JSON so every downstream module (RAG, generator, evaluation, tutor) can resolve a topic to its board/grade/subject/chapter/learning-outcome context.

## 2. Scope (MVP)

- Board: CBSE • Grade: 10 • Subject: Mathematics • Chapters: 2–3 of {Quadratic Equations, Trigonometry / Applications of Trigonometry, Arithmetic Progressions}.
- Hierarchy: `Board → Grade → Subject → Chapter → Topic → Learning Outcome`.

## 3. Inputs

TBD by owner. Likely: raw syllabus text/PDF for the chosen chapters, manually structured into JSON.

## 4. Outputs

- `data/syllabus/cbse_class10_math.json` — source-tagged syllabus tree.
- Python loader returning typed objects.

**JSON shape (draft — owner to finalize):**

```json
{
  "board": "CBSE",
  "grade": "10",
  "subject": "Mathematics",
  "chapters": [
    {
      "chapter_id": "qe",
      "name": "Quadratic Equations",
      "topics": [
        {
          "topic_id": "qe.factorization",
          "name": "Solving by factorization",
          "learning_outcomes": ["..."],
          "source": "NCERT Class 10 Maths, Ch.4"
        }
      ]
    }
  ]
}
```

## 5. Dependencies

- Consumers: RAG (Member 3), Generator (Member 4), Tagger (Member 5), Tutor (Member 8), Evaluation Harness (Member 10).
- No upstream module dependencies.

## 6. Anti-hallucination obligations

- Every entry must be **source-tagged** (textbook/chapter reference).
- Schema validation must reject entries missing `board`, `grade`, `subject`, `chapter`, `topic`, or `learning_outcomes`.

## 7. Acceptance criteria (from plan §7)

- At least 2–3 chapters represented.
- Each topic has board, grade, subject, chapter, topic, and learning outcome.
- Syllabus entries are source-tagged.
- Tests validate schema.

## 8. Deliverables (from plan §7)

- `data/syllabus/cbse_class10_math.json`
- `src/ingestion/syllabus_loader.py`
- `tests/test_syllabus_loader.py`
- `specs/MODULE_SPEC_SYLLABUS.md` (this file, v1)
- `exports/member2.md`
- `agent_usage/member2_agent_usage.md`

## 9. Tests

TBD by owner. At minimum: schema validation test, chapter/topic count test, source-tag presence test.

## 10. Open questions

- [ ] Which 2 or 3 chapters? (coordinate with Member 1 + Member 3)
- [ ] Source citation format — page numbers? NCERT section IDs?
- [ ] Learning outcomes — verbatim from CBSE syllabus or paraphrased?
