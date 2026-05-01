# Implementation Tasks: Claude Certified Architect – Foundations Prep Exam

## Overview

Builds a 30-question self-contained HTML prep exam covering all 6 scenarios of the Claude Certified Architect – Foundations certification. Questions are generated in 6 batches of 5 (one per scenario). Each phase is independently resumable — check this file at the start of each session to find the next unchecked task.

## Domain Distribution Target
- D1: Agentic Architecture & Orchestration (27%) → ~8 questions
- D2: Tool Design & MCP Integration (18%) → ~5 questions
- D3: Claude Code Configuration & Workflows (20%) → ~6 questions
- D4: Prompt Engineering & Structured Output (20%) → ~6 questions
- D5: Context Management & Reliability (15%) → ~5 questions

---

## Tasks

- [x] 0. Phase 0 — Specs + HTML Scaffold
  - [x] 0.1 Create specs/requirements.md
  - [x] 0.2 Create specs/design.md
  - [x] 0.3 Create specs/tasks.md (this file)
  - [x] 0.4 Create HTML scaffold: full CSS, full JS (timer 75 min, score 0/30), top banner, sticky bar, empty `<main>`, footer
  - [x] 0.5 Verified: timer shows 75:00, score shows 0/30 in HTML constants

- [x] 1. Phase 1 — Scenario 1: Customer Support Resolution Agent (Q1–Q5)
  - [x] 1.1 Q1 (D1): Tool prerequisite enforcement — correct: A
  - [x] 1.2 Q2 (D2): Tool description design — correct: B
  - [x] 1.3 Q3 (D5): Escalation criteria — correct: A
  - [x] 1.4 Q4 (D1): Session state resumption — correct: C
  - [x] 1.5 Q5 (D5): Error propagation — correct: B

- [x] 2. Phase 2 — Scenario 2: Code Generation with Claude Code (Q6–Q10)
  - [x] 2.1 Q6 (D3): Slash command placement — correct: A
  - [x] 2.2 Q7 (D3): Plan mode decision — correct: A
  - [x] 2.3 Q8 (D3): Path-specific rules — correct: A
  - [x] 2.4 Q9 (D5): Context management — correct: C
  - [x] 2.5 Q10 (D3): Iterative refinement — correct: B

- [x] 3. Phase 3 — Scenario 3: Multi-Agent Research System (Q11–Q15)
  - [x] 3.1 Q11 (D1): Task decomposition — correct: B
  - [x] 3.2 Q12 (D2): Structured error response — correct: A
  - [x] 3.3 Q13 (D1): Scoped tool access — correct: A
  - [x] 3.4 Q14 (D1): Context passing — correct: C
  - [x] 3.5 Q15 (D5): Information provenance — correct: D

- [x] 4. CHECKPOINT 1 — Review Q1–Q15 PASSED
  - [x] 4.1 All 15 questions scenario-appropriate and technically accurate
  - [x] 4.2 Domain distribution: D1=5, D2=2, D3=4, D5=4 — on track
  - [x] 4.3 All justifications complete and accurate
  - [x] 4.4 Q1, Q2, Q3 match 3 official S1 sample questions
  - [x] 4.5 Q11, Q12, Q13 match 3 official S3 sample questions

- [x] 5. Phase 4 — Scenario 4: Developer Productivity with Claude (Q16–Q20)
  - [x] 5.1 Q16 (D2): Built-in tool selection — correct: B
  - [x] 5.2 Q17 (D2): MCP server config — correct: C
  - [x] 5.3 Q18 (D3): CLAUDE.md hierarchy — correct: D
  - [x] 5.4 Q19 (D1): Agent SDK hooks — correct: A
  - [x] 5.5 Q20 (D1): Human-in-the-loop handoff — correct: C

- [x] 6. Phase 5 — Scenario 5: Claude Code for CI/CD (Q21–Q25)
  - [x] 6.1 Q21 (D3): Non-interactive pipeline — correct: A
  - [x] 6.2 Q22 (D4): Batches API trade-off — correct: A
  - [x] 6.3 Q23 (D4): Multi-pass review — correct: A
  - [x] 6.4 Q24 (D4): Prompt precision — correct: B
  - [x] 6.5 Q25 (D4): JSON schema output — correct: C

- [x] 7. Phase 6 — Scenario 6: Structured Data Extraction (Q26–Q30)
  - [x] 7.1 Q26 (D4): Few-shot prompting — correct: C
  - [x] 7.2 Q27 (D4): tool_use enforcement — correct: B
  - [x] 7.3 Q28 (D4): Validation and retry loop — correct: D
  - [x] 7.4 Q29 (D5): Confidence calibration — correct: A
  - [x] 7.5 Q30 (D5): Multi-source conflict resolution — correct: B

- [x] 8. CHECKPOINT 2 — Review Q16–Q30 PASSED
  - [x] 8.1 All 30 questions present: confirmed 30 `data-question` attributes
  - [x] 8.2 Domain distribution: D1=7, D2=4, D3=6, D4=7, D5=6 — all within ±1 of targets
  - [x] 8.3 No duplicate concepts across scenarios
  - [x] 8.4 Q21, Q22, Q23 match 3 official S5 sample questions
  - [x] 8.5 All justifications explain reasoning fully

- [x] 9. Phase 7 — Final Assembly & Verification COMPLETE
  - [x] 9.1 Validated count: "0/30" confirmed in HTML and JS
  - [x] 9.2 Timer: "75:00" confirmed in HTML; JS uses `75 * 60`
  - [x] 9.3 Header title/subtitle present (placeholder for user to finalize)
  - [x] 9.4–9.9 Structural verification complete; ready for browser test

---

## Extension — Round 2 (2 extra questions per scenario, Q31–Q42)

Goal: expand from 30 to 42 questions (7 per scenario). Insert new questions inside each scenario
block in the HTML, immediately before the next scenario divider comment. Update timer from
75 min → 105 min and counter from 0/30 → 0/42 in Phase 14.

**Resumability**: Read this file, find the first unchecked `[ ]` task below, start there.

- [x] 10. Phase 8 — Scenario 1 extensions (Q31–Q32)
  - [x] 10.1 Q31 (D2): tool_choice config — correct: C
  - [x] 10.2 Q32 (D1): Agentic loop stop condition — correct: D

- [x] 11. Phase 9 — Scenario 2 extensions (Q33–Q34)
  - [x] 11.1 Q33 (D3): CLAUDE.md @import — correct: B
  - [x] 11.2 Q34 (D5): Session resumption — correct: A

- [x] 12. Phase 10 — Scenario 3 extensions (Q35–Q36)
  - [x] 12.1 Q35 (D2): allowedTools — correct: C
  - [x] 12.2 Q36 (D1): stop_reason handling — correct: B

- [x] 13. Phase 11 — Scenario 4 extensions (Q37–Q38)
  - [x] 13.1 Q37 (D3): Skill creation — correct: A
  - [x] 13.2 Q38 (D1): Task decomposition — correct: D

- [x] 14. Phase 12 — Scenario 5 extensions (Q39–Q40)
  - [x] 14.1 Q39 (D4): Prompt chaining — correct: C
  - [x] 14.2 Q40 (D3): --output-format stream-json — correct: B

- [x] 15. Phase 13 — Scenario 6 extensions (Q41–Q42)
  - [x] 15.1 Q41 (D4): Batches API with custom_id — correct: B
  - [x] 15.2 Q42 (D5): Absent fields / nullable schema — correct: D

- [x] 16. Phase 14 — Update timer, counter, scenario comments COMPLETE
  - [x] 16.1 remainingSeconds = 105 * 60 ✓
  - [x] 16.2 Timer display 105:00 ✓
  - [x] 16.3 Validated count 0/42 ✓
  - [x] 16.4 updateScoreCounter writes ${validated}/42 ✓
  - [x] 16.5 Scenario comments updated with new question ranges ✓
  - [x] 16.6 Total data-question count = 42 ✓ (verified)

---

## Notes

- **Resumability**: At the start of each session, read this file and find the first unchecked `[ ]` task. That is where to resume.
- **Token budget**: Never generate more than one scenario's additions per session.
- **All single-select**: No multi-select questions. All `data-type="single"`, all `data-correct` is a single letter.
- **Question topic label**: Use `<span class="question-topic">Scenario N: [Name]</span>` in every question.
- **No duplicate topics**: Extension questions must not repeat the core concepts already covered in Q1–Q30.
