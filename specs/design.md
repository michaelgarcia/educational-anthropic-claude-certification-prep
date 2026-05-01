# Design Document: Claude Certified Architect – Foundations Prep Exam

## Overview

This design describes a self-contained prep exam for the Anthropic "Claude Certified Architect – Foundations" certification. The system produces a single artifact:

- **Prep Exam (HTML)**: A single HTML file with embedded CSS and JavaScript that renders 30 scenario-based multiple-choice questions, each with 4 options (A–D), one correct answer, and per-option justifications. Includes a 75-minute countdown timer and real-time score counter in a sticky header.

The design replicates the exact HTML/CSS/JS structure and component patterns from the AWS GenAI prep exam project, updating only content, question count, timer duration, and scenario labels.

## Architecture

```
┌────────────────────────────────────────────────────────────────┐
│                   Prep Exam Project                            │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  educational-prep-exam-anthropic-claude-architect-       │  │
│  │  foundations.html  (self-contained)                      │  │
│  │                                                          │  │
│  │  - Embedded CSS                                          │  │
│  │  - Embedded JavaScript                                   │  │
│  │  - 30 Question Components (5 per scenario)               │  │
│  │  - Top Banner (title, subtitle, disclaimer)              │  │
│  │  - Sticky Bar                                            │  │
│  │    ├─ Score Counter (correct/incorrect/validated)        │  │
│  │    └─ Countdown Timer (75 min)                           │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

## Components

### Component 1: HTML Quiz Interface

**File**: `educational-prep-exam-anthropic-claude-architect-foundations.html`

**Structure**:
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Claude Certified Architect – Foundations Prep Exam</title>
    <style>/* Embedded CSS — identical to AWS project */</style>
</head>
<body>
    <header class="top-banner">
        <h1>Educational content generation powered by AI (Claude Code)</h1>
        <p>30 Questions · Educational prep for Claude Certified Architect – Foundations</p>
        <p class="disclaimer">...</p>
    </header>
    <div class="sticky-bar">
        <div class="header-info-row">
            <div class="header-timer">⏱ <span id="countdownTimer">75:00</span></div>
            <div class="header-score-counter">
                Correct: <span id="correctCount">0</span>
                Incorrect: <span id="incorrectCount">0</span>
                Validated: <span id="validatedCount">0/30</span>
            </div>
        </div>
    </div>
    <main><!-- 30 Question Components --></main>
    <footer>...</footer>
    <script>/* Embedded JavaScript */</script>
</body>
</html>
```

### Component 2: Question Component (HTML Pattern)

All 30 questions use the same HTML pattern. All are `data-type="single"` (no multi-select).

```html
<div class="question" data-question="N" data-type="single" data-correct="X">
    <div class="question-header">
        <span class="question-number">Question N</span>
        <span class="question-topic">Scenario K: [Scenario Name]</span>
    </div>
    <div class="question-text">
        <p>Question stem describing the situation...</p>
        <p>What should the architect do?</p>
    </div>
    <div class="options">
        <div class="option" data-option="A" onclick="selectOption(N, 'A')">
            <div class="option-content">
                <span class="option-letter">A)</span>
                <span class="option-text">Option A text</span>
                <div class="justification hidden incorrect-just">
                    <strong>Incorrect</strong> - Explanation...
                </div>
            </div>
        </div>
        <!-- Options B, C, D -->
    </div>
    <button class="validate-btn" onclick="validateQuestion(N)">Validate</button>
</div>
```

### Component 3: Countdown Timer (JavaScript)

```javascript
let timerStarted = false;
let timerInterval = null;
let remainingSeconds = 75 * 60; // 4,500 seconds

function startTimer() {
    if (timerStarted) return;
    timerStarted = true;
    timerInterval = setInterval(() => {
        remainingSeconds--;
        if (remainingSeconds <= 0) {
            remainingSeconds = 0;
            clearInterval(timerInterval);
        }
        updateTimerDisplay();
    }, 1000);
}

function updateTimerDisplay() {
    const minutes = Math.floor(remainingSeconds / 60);
    const seconds = remainingSeconds % 60;
    document.getElementById('countdownTimer').textContent =
        `${minutes}:${seconds.toString().padStart(2, '0')}`;
}
```

### Component 4: Score Counter (JavaScript)

```javascript
function updateScoreCounter() {
    let correct = 0, incorrect = 0, validated = 0;
    document.querySelectorAll('.question.validated').forEach(question => {
        validated++;
        const correctAnswers = question.dataset.correct.split(',');
        const userSelections = selections[question.dataset.question] || [];
        const isCorrect = correctAnswers.length === userSelections.length &&
            correctAnswers.every(ans => userSelections.includes(ans));
        if (isCorrect) correct++; else incorrect++;
    });
    document.getElementById('correctCount').textContent = correct;
    document.getElementById('incorrectCount').textContent = incorrect;
    document.getElementById('validatedCount').textContent = `${validated}/30`;
}
```

## Data Models

### Question Data Model

```
{
    questionNumber: number,       // 1–30
    scenario: string,             // e.g. "Scenario 1: Customer Support Resolution Agent"
    domain: string,               // e.g. "D1: Agentic Architecture & Orchestration"
    taskStatement: string,        // e.g. "1.1 Design and implement agentic loops"
    type: "single",               // Always single-select for this exam
    correctAnswer: string,        // One of: "A", "B", "C", "D"
    stem: string,                 // The question text
    options: [
        { letter: "A", text: string, isCorrect: boolean, justification: string },
        { letter: "B", text: string, isCorrect: boolean, justification: string },
        { letter: "C", text: string, isCorrect: boolean, justification: string },
        { letter: "D", text: string, isCorrect: boolean, justification: string }
    ]
}
```

### Scenario-to-Domain Mapping

| Scenario | Questions | Primary Domains |
|---|---|---|
| S1: Customer Support Resolution Agent | Q1–Q5 | D1, D2, D5 |
| S2: Code Generation with Claude Code | Q6–Q10 | D3, D5 |
| S3: Multi-Agent Research System | Q11–Q15 | D1, D2, D5 |
| S4: Developer Productivity with Claude | Q16–Q20 | D1, D2, D3 |
| S5: Claude Code for CI/CD | Q21–Q25 | D3, D4 |
| S6: Structured Data Extraction | Q26–Q30 | D4, D5 |

### Domain Distribution (30 questions)

| Domain | Weight | Target Questions |
|---|---|---|
| D1: Agentic Architecture & Orchestration | 27% | ~8 |
| D2: Tool Design & MCP Integration | 18% | ~5 |
| D3: Claude Code Configuration & Workflows | 20% | ~6 |
| D4: Prompt Engineering & Structured Output | 20% | ~6 |
| D5: Context Management & Reliability | 15% | ~5 |

### Specific Domain Assignment by Question

| Q# | Scenario | Domain |
|---|---|---|
| 1 | S1 | D1 |
| 2 | S1 | D2 |
| 3 | S1 | D5 |
| 4 | S1 | D1 |
| 5 | S1 | D5 |
| 6 | S2 | D3 |
| 7 | S2 | D3 |
| 8 | S2 | D3 |
| 9 | S2 | D5 |
| 10 | S2 | D3 |
| 11 | S3 | D1 |
| 12 | S3 | D2 |
| 13 | S3 | D1 |
| 14 | S3 | D1 |
| 15 | S3 | D5 |
| 16 | S4 | D2 |
| 17 | S4 | D2 |
| 18 | S4 | D3 |
| 19 | S4 | D1 |
| 20 | S4 | D1 |
| 21 | S5 | D3 |
| 22 | S5 | D4 |
| 23 | S5 | D4 |
| 24 | S5 | D4 |
| 25 | S5 | D4 |
| 26 | S6 | D4 |
| 27 | S6 | D4 |
| 28 | S6 | D4 |
| 29 | S6 | D5 |
| 30 | S6 | D5 |

## Question Complexity Patterns

### Pattern 1: Symptom → Root Cause (Troubleshooting)
Describes observable failure behavior and asks for the most effective fix. Mirrors sample Q1 (tool skipping), Q7 (research coverage gap), Q12 (multi-pass review issues).

### Pattern 2: Design Decision (Most Effective Approach)
Presents a design requirement and asks which approach best satisfies it. Mirrors sample Q2 (tool description), Q3 (escalation), Q9 (synthesis verification).

### Pattern 3: Configuration/Placement
Asks where or how to configure something (CLAUDE.md placement, command location, rule scope). Mirrors sample Q4, Q6.

### Pattern 4: Workflow/Mode Selection
Asks which mode or workflow best suits the scenario complexity. Mirrors sample Q5 (plan mode).

### Pattern 5: API/Cost Trade-off
Asks which API or approach optimizes cost/latency/reliability. Mirrors sample Q11 (Batch API).

## Answer Option Design Principles

1. **One unambiguously best answer** — not merely "correct," but most effective, most direct, or least overhead
2. **Three plausible distractors** — each addresses a real concern but misses the key requirement
3. **Distractors reflect common mistakes** — overly broad solutions, incomplete approaches, wrong tool selection
4. **No trick answers** — options differ in architectural merit, not on technicalities

## Correctness Properties

### P1: Question Count
The Prep_Exam SHALL contain exactly 30 `<div class="question">` elements.

### P2: Option Count
Every question SHALL have exactly 4 options with letters A, B, C, D.

### P3: Single Correct Answer
Every question SHALL have `data-type="single"` and `data-correct` SHALL be a single letter (A, B, C, or D).

### P4: Justification Completeness
Every option SHALL have a non-empty `.justification` div with an explanation.

### P5: Timer Initial Value
The timer SHALL display `75:00` on page load and start on first Validate click.

### P6: Score Counter Initial Value
The score counter SHALL display `0/30` on page load.

### P7: Validate Button Idempotence
After clicking Validate, the button SHALL be disabled and the question SHALL not be re-validatable.

### P8: Timer Start Idempotence
`startTimer()` SHALL start the interval exactly once regardless of how many times it is called.

### P9: Domain Distribution
Domain counts SHALL be within ±1 of targets: D1:8, D2:5, D3:6, D4:6, D5:5.

### P10: No Duplicate Question Stems
No two questions SHALL share the same core scenario/decision premise.

## CSS — Identical to AWS Reference

Reuse the full CSS from `educational-prep-exam-aws-genai-pro.html` verbatim. Color constants:
- `#232f3e` / `#37475a` — dark header gradient
- `#ff9900` — accent color (buttons, timer, selected state)
- `#28a745` — correct answer green
- `#dc3545` — incorrect answer red

## Error Handling

- **Missing `data-correct` attribute**: JavaScript returns empty array, all selections marked incorrect — question is invalid; catch during review
- **Duplicate question numbers**: Each `data-question` must be unique 1–30; catch during final assembly
- **Missing justification**: Flagged during checkpoint reviews
