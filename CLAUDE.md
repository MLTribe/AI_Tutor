# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository status

This repo currently contains only the project planning document `AI_Tutor_SDD_Project_Plan_10_Members_Full.html` and an empty `.git` (no commits, no code, no tests). The HTML is the **authoritative source of scope, architecture, workflow, and grading criteria** — read it before answering structural questions or scaffolding modules. There is no build/lint/test tooling yet; do not invent commands.

## What this project is

A 10-member IISc DeepLearning course project for an "AI Tutor & Exam Practice System" — a RAG-grounded platform that ingests syllabus, generates practice papers, evaluates student answers, detects weak topics, and provides remediation via a tutor chatbot.

**MVP scope is deliberately narrow:** CBSE → Class 10 → Mathematics → 2–3 chapters (Quadratic Equations, Trigonometry / Applications of Trigonometry, Arithmetic Progressions). The data model should remain extensible to other boards/grades/subjects, but **do not implement or claim coverage beyond the MVP**. Safe phrasing: "The schema supports multiple boards; the MVP demonstrates an end-to-end flow for CBSE Class 10 Mathematics."

Explicitly out of scope for the MVP (keep extensible, do not implement): ICSE/CISCE, IGCSE, multiple grades/subjects, multilingual support, video recommendation pipeline.

## Spec-Driven Development workflow (mandatory)

The professor grades on visible SDD process, not just final code. The required loop per module is:

```
Read SPEC → review SPEC for ambiguity → fix SPEC → ask for plan →
human approves plan → implement ONE phase → verify with tests/output →
review results → next phase → final acceptance → /export → agent_usage.md
```

Rules that follow from this:

- **Never "build everything" from a single prompt.** If a module SPEC is missing or ambiguous, stop and write/clarify the spec first. Do not silently invent requirements.
- **Plan before code.** When asked to implement something, first produce a plan and wait for approval. Then implement one file/phase at a time.
- **Verify each phase** with tests or runnable command output before moving on. Don't stack unverified phases.
- Specs live under `specs/` (e.g. `MODULE_SPEC_RAG.md`). Per-member exports go to `exports/<member>.md` and token/usage notes to `agent_usage/<member>_agent_usage.md`.

## Anti-hallucination rules (apply to every generated artifact)

These are project-level invariants, not stylistic suggestions:

1. **No answer without retrieved context.** Tutor/chatbot responses must come from RAG hits.
2. Every generated question must carry a `source_context_id`.
3. Every evaluation must carry a `rubric_id` or `marking_scheme_id`.
4. Out-of-syllabus queries return a controlled refusal (do not attempt to answer).
5. Low-confidence retrieval asks for clarification rather than guessing.
6. Metrics and results are computed by tests/scripts — **never hand-write numbers** into `results.md`, evaluation summaries, or token usage files. If a value isn't captured, write `Exact token count was not captured in export.` rather than fabricating.
7. Generated notes must cite syllabus or source chunks.
8. Subjective scoring must include reasoning and a confidence value.

Canonical RAG response shape (use these exact field names):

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

## Token discipline

The professor evaluates "minimal and responsible token usage." When working in this repo:

- Do not paste large documents (textbook chapters, full syllabi) into prompts — reference the SPEC file path instead.
- Ask for short summaries; prefer test/command output over prose explanations.
- Implement one file or phase per turn.
- Run lightweight checks before full evaluation harness runs.
- Avoid re-explaining completed phases; use `/compact` when context grows.

## Planned architecture (for when scaffolding begins)

Top-level layout once code lands (see section 8 of the HTML plan for the full tree):

```
src/
  ingestion/           # syllabus + study-material ingestion
  rag/                 # chunking, embedding index, retriever
  generator/           # practice paper generator
  tagging/             # topic / difficulty / marks / skill tagger
  evaluation/          # objective checker, rubric evaluator, math step scorer
  analytics/           # student knowledge profile, mastery tracker, mistake patterns
  tutor/               # remediation + chatbot (with guardrails)
  api/                 # Streamlit or API surface
  evaluation_harness/  # cross-module eval scripts (Member 10)
specs/                 # one MODULE_SPEC_*.md per module
tests/
exports/               # per-member /export logs
agent_usage/           # per-member token/agent-usage notes
artifacts/             # screenshots, evaluation_dashboard.json, evaluation_summary.md, git_history_summary.md
data/                  # syllabus/, question_bank/, sample_answers/
```

Cross-cutting concerns to keep in mind when touching any module:

- **Trust & Evaluation Dashboard** (Member 10) reads grounding stats, hallucination flags, test results, export completeness, token discipline, and git history. New modules should emit the metadata it needs (source IDs, confidence, rubric IDs).
- **Evaluation Harness** runs across `rag`, `generator`, `evaluation`, `analytics`, `tutor` — module changes should keep harness scripts runnable.
- Student profile flows: `evaluation` and `generator` both write into the student knowledge profile; `tutor` reads from it. Don't bypass this loop.

## Git workflow

One branch per member/feature: `feature/syllabus-ingestion`, `feature/rag-retrieval`, `feature/paper-generator`, `feature/question-tagging`, `feature/answer-evaluation`, `feature/weakness-detection`, `feature/tutor-chat`, `feature/ui-integration`, `feature/evaluation-harness`, `feature/final-report`.

Commit style is conventional and small — target **5–8 meaningful commits per member**, not one giant commit. Examples from the plan:

```
docs(spec): add module spec for RAG retrieval
feat(rag): implement chunking and embedding index
test(rag): add retrieval relevance tests
fix(rag): handle out-of-syllabus queries
docs(results): add retrieval evaluation summary
```

## What not to do

From the plan's explicit "What Not To Do" list — these will cost grades:

- Don't claim full CBSE/ICSE/IGCSE coverage unless implemented.
- Don't paste full textbooks into prompts.
- Don't fabricate token counts or evaluation metrics.
- Don't let one person produce all files; don't submit identical exports across members.
- Don't write `SPEC.md` post-hoc to match achieved results.
- Don't build a flashy UI without RAG/evaluation evidence behind it.
- Don't act on vague prompts like "build the full project" — fall back to the SDD loop.
