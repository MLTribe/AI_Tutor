# PROJECT_SPEC — AI Tutor & Exam Practice System

**Status:** Draft v0 (initial scaffold from `AI_Tutor_SDD_Project_Plan_10_Members_Full.html`)
**Owner:** Member 1 — Project Architect / SDD Lead
**Branch:** `feature/project-sdd-setup`

This is the single source of truth for cross-module contracts and project-wide rules. Module specs in `specs/MODULE_SPEC_*.md` must align with this document. If a module needs to diverge, update PROJECT_SPEC.md first.

---

## 1. Purpose

Build an AI-based personalized learning platform for school students that ingests syllabus, generates practice papers, evaluates student answers, identifies weak topics, and provides personalized remediation via a syllabus-grounded tutor chatbot.

## 2. MVP Scope

**In scope (implement fully):**

- Board: **CBSE**
- Grade: **Class 10**
- Subject: **Mathematics**
- Chapters: **2–3 of {Quadratic Equations, Trigonometry / Applications of Trigonometry, Arithmetic Progressions}**
- End-to-end vertical slice: syllabus → RAG → paper generation → evaluation → weakness detection → remediation → tutor chat → trust dashboard

**Extensible but NOT implemented (do not over-claim):** ICSE/CISCE, IGCSE, other grades/subjects, multilingual, video recommendations.

Safe public wording: *"The schema supports multiple boards; the MVP demonstrates a complete end-to-end flow for CBSE Class 10 Mathematics."*

## 3. High-level architecture

The system layers are (see section 4 of the plan HTML for the full mermaid diagram):

```
Student UI (Streamlit / API)
  └── Application Layer
        ├── Syllabus Service ── Syllabus Store + RAG Retriever ── Chunk Store / Vector Index
        ├── Practice Paper Generator ── Question Bank + Tagger + RAG
        ├── Answer Evaluation Service ── Objective Checker / Rubric Evaluator / Math Step Scorer
        ├── Weakness Detection Service ── Student Profile / Mastery Tracker / Mistake Patterns
        ├── Remediation & Tutor Chatbot ── Guardrails + Remediation Generator + RAG
        └── Trust & Evaluation Dashboard ── Evaluation Harness + Agentic Evidence Layer
```

**Cross-cutting feedback loops:**

- `evaluation` and `generator` both write into the Student Knowledge Profile.
- `tutor` reads from the Profile to personalize remediation.
- `evaluation_harness` reads from every module and feeds the Trust Dashboard.

## 4. Canonical data contracts

Every module that produces these outputs MUST use these field names exactly. Modules that *consume* them MUST treat unknown fields as errors during validation (anti-hallucination invariant: no untracked metadata).

### 4.1 RAG response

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

### 4.2 Out-of-syllabus / low-confidence refusal

```json
{
  "answer": "This appears to be outside the selected syllabus scope. Please select the correct board, grade, subject, or chapter.",
  "out_of_syllabus": true,
  "confidence": 0.0,
  "sources_used": []
}
```

### 4.3 Generated question record (Generator → Evaluation/UI)

Required fields (final shape to be finalized by Members 4 + 5 + 6 collectively):

- `question_id`
- `topic`, `chapter`
- `difficulty` ∈ {`easy`, `medium`, `hard`}
- `marks`
- `question_type` ∈ {`mcq`, `short_answer`, `long_answer`}
- `source_context_id` — REQUIRED, references a RAG chunk
- `skill_tested` ∈ {`recall`, `application`, `reasoning`} (added by tagging module)
- `tagging_confidence`

### 4.4 Evaluation result (Evaluation → Analytics/UI)

Required fields (final shape to be finalized by Member 6):

- `question_id`
- `score`, `max_score`
- `rubric_id` or `marking_scheme_id` — REQUIRED
- `reason` (free text, what was right/wrong)
- `confidence`
- `feedback` (missing concept, wrong step, etc.)

### 4.5 Student knowledge profile entry (Analytics)

To be specified by Member 7 in `MODULE_SPEC_ANALYTICS.md`. Must include at minimum: topic-wise accuracy, attempt count, time taken, mastery score, recommendation reason.

## 5. Module ownership matrix

| # | Module | Owner (Member) | Branch | Spec |
|---|--------|----------------|--------|------|
| 0 | Project SDD / Architecture / Final Report | 1 | `feature/project-sdd-setup`, `feature/final-report` | this file |
| 1 | Syllabus ingestion | 2 | `feature/syllabus-ingestion` | `specs/MODULE_SPEC_SYLLABUS.md` |
| 2 | RAG + Embedding retrieval | 3 | `feature/rag-retrieval` | `specs/MODULE_SPEC_RAG.md` |
| 3 | Practice paper generator | 4 | `feature/paper-generator` | `specs/MODULE_SPEC_GENERATOR.md` |
| 4 | Question tagging / difficulty | 5 | `feature/question-tagging` | `specs/MODULE_SPEC_TAGGING.md` |
| 5 | Automatic evaluation / rubric | 6 | `feature/answer-evaluation` | `specs/MODULE_SPEC_EVALUATION.md` |
| 6 | Weakness detection / mastery | 7 | `feature/weakness-detection` | `specs/MODULE_SPEC_ANALYTICS.md` |
| 7 | Remediation + tutor chatbot | 8 | `feature/tutor-chat` | `specs/MODULE_SPEC_TUTOR.md` |
| 8 | UI / integration / demo / QA | 9 | `feature/ui-integration` | `specs/MODULE_SPEC_UI.md` |
| 9 | Evaluation harness + Trust dashboard | 10 | `feature/evaluation-harness` | `specs/MODULE_SPEC_EVALUATION_HARNESS.md` |

## 6. Anti-hallucination invariants (system-wide)

These apply to **every** module and every generated artifact:

1. No answer is produced without retrieved context.
2. Every generated question carries a `source_context_id`.
3. Every evaluation carries a `rubric_id` or `marking_scheme_id`.
4. Out-of-syllabus queries return a controlled refusal (section 4.2 shape).
5. Low-confidence retrieval asks for clarification rather than guessing.
6. Numeric results are computed by tests/scripts. Never hand-write metric values. If a value isn't captured, write `Exact token count was not captured in export.` rather than fabricating.
7. Generated notes cite syllabus or source chunks.
8. Subjective scoring includes reasoning and a confidence value.

## 7. SDD workflow (per module)

Every module must follow this loop, documented in its spec and exports:

```
SPEC draft → SPEC review (human, ambiguity hunt) → SPEC freeze →
plan request → plan approval → implement ONE phase →
verify with tests/output → review → next phase →
acceptance check against SPEC → /export → agent_usage.md → commit
```

**Hard rules:**

- No code lands without a corresponding spec entry.
- No phase moves forward without verification of the previous phase.
- No SPEC is rewritten post-hoc to match achieved results.

## 8. Project structure (target)

Once modules are scaffolded, the repo will look like:

```
ai-tutor-sdd/
├── CLAUDE.md                  ✓ (initial)
├── PROJECT_SPEC.md            ✓ (this file)
├── ARCHITECTURE.md            (Member 1, later)
├── TEAM_WORKFLOW.md           (Member 1, later)
├── TOKEN_USAGE.md             (Member 1, later)
├── FINAL_REPORT.md            (Member 1, end of project)
├── README.md                  (Member 1)
├── results.md                 (auto-emitted by tests/eval scripts)
├── app.py                     (Member 9)
├── requirements.txt
├── data/{syllabus,question_bank,sample_answers}/
├── src/{ingestion,rag,generator,tagging,evaluation,analytics,tutor,api,evaluation_harness}/
├── tests/
├── specs/                     ✓ (skeleton)
├── exports/<member>.md        (per member)
├── agent_usage/<member>_agent_usage.md  (per member)
└── artifacts/{screenshots/, demo_outputs/, evaluation_dashboard.json,
              evaluation_summary.md, git_history_summary.md}
```

## 9. Evaluation metrics (computed, never hand-written)

See plan section 14 for the full list. Each module owner must wire at least one metric in `src/evaluation_harness/` so it appears on the Trust Dashboard:

- **RAG:** top-k accuracy, % grounded answers, # out-of-syllabus refusals, source coverage %.
- **Generator:** mark total match, topic coverage, % questions with valid `source_context_id`, zero out-of-syllabus questions.
- **Evaluator:** MCQ accuracy, rubric score consistency, feedback completeness, confidence availability.
- **Weakness detection:** weakest-topic correctness on simulated attempts, mastery update correctness, recommendation reason present.
- **Tutor:** % answers with retrieved context, % out-of-syllabus refusals, grade-level check, source citation availability.
- **Agentic process:** # module specs, # exports, # agent_usage files, commits per member, test pass count, token usage captured (or honestly marked unavailable).
- **System:** end-to-end demo success, test suite pass count, modules integrated, reproducibility.

## 10. Demo scenario (do not deviate during demo)

```
CBSE → Class 10 → Mathematics → Quadratic Equations
```

1. Student selects board/grade/subject/chapter.
2. System retrieves syllabus/topic chunks.
3. System generates a 10-mark practice paper.
4. Student submits answers.
5. Objective answers checked deterministically.
6. Subjective answer scored using rubric.
7. Weak topic detected.
8. Remediation notes generated.
9. Student asks a doubt.
10. Chatbot answers using retrieved syllabus/material only.

## 11. What not to do (grade-cost list)

- Claiming full CBSE/ICSE/IGCSE coverage unless implemented.
- Pasting full textbooks into Claude.
- Fabricating token counts or evaluation metrics.
- One person writing all files; identical exports across members.
- Writing `SPEC.md` post-hoc to match achieved results.
- Flashy UI without RAG/evaluation evidence.
- Vague prompts like "build the full project."

## 12. Open questions for owners to close before Day 2

- [ ] Which 2 vs 3 chapters? (drives data sizing for Members 2/3/4)
- [ ] Embedding model + vector store choice (Member 3) — local? hosted?
- [ ] LLM provider for generation/evaluation/tutor (Members 4/6/8) — shared instance?
- [ ] UI choice: Streamlit vs FastAPI + minimal React (Member 9)
- [ ] Storage for student profile: SQLite vs JSON file (Member 7)
- [ ] Token logging mechanism (Member 10) — `/cost` export vs wrapper
