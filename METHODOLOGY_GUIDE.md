# Process Guide: Generating Educational Content with Claude Code

This guide walks through the end-to-end process of using [Claude Code](https://claude.ai/code) and Claude models to generate high-quality educational content. The approach described here was used to build a 42-question interactive prep exam for the Claude Certified Architect – Foundations certification, but the methodology applies to any certification or educational topic.

## Prerequisites

Before starting, make sure you have:

- **Claude Code** — Available as a CLI, desktop app, or IDE extension (VS Code, JetBrains). Claude Code provides the conversational development environment and session management used throughout this process.
- **An exam guide or curriculum document** — A scope-defining document that outlines the topics, domains, and weightings for the content you want to generate.
- **Example Q&A pairs** (recommended) — A small set of sample questions and answers from official materials or learning resources that demonstrate the style, complexity, and format you want to achieve.
- **Access to official documentation** — For validating generated content against authoritative sources (e.g., the Anthropic documentation for Claude certifications).

## Step 1: Define Content Scope

Start by identifying the boundaries of what you want to generate. A well-defined scope prevents the content from drifting off-topic and ensures comprehensive coverage.

**Use an exam guide as your scope document.** For this project, we used the Claude Certified Architect – Foundations exam guide, which defines:

- **Domains** — The major topic areas (e.g., "Domain 1: Agentic Architecture & Orchestration" with a specific weighting like 27%)
- **Tasks within each domain** — Specific skills and knowledge areas tested
- **Scenarios** — Real-world system design contexts used to frame exam questions (e.g., Customer Support Agent, Multi-Agent Research System)
- **Weightings** — The percentage of the exam devoted to each domain

Extract this structure into a reference document. This becomes your content spectrum — the map that tells you what topics to cover and in what proportion.

**For non-certification content**, you can define your own scope document with:
- Topic categories and their relative importance
- Learning objectives for each category
- Depth expectations (introductory, intermediate, advanced)

## Step 2: Prepare Input Materials

The quality of generated content depends heavily on the inputs you provide. Two types of input materials work together:

### Exam Guide (Content Spectrum)

The exam guide defines *what* to cover. Extract:
- The complete list of domains and their weightings
- Task statements within each domain
- Knowledge and skill statements
- Any provided scenarios that frame the exam questions

This ensures your generated content covers the full breadth of the subject matter in the right proportions.

### Example Q&A Pairs (Style and Complexity Calibration)

Example questions and answers define *how* the content should look. The Anthropic exam guide includes 12 official sample questions — these are ideal calibration material. Gather examples that demonstrate:
- **Question format** — Scenario-based, one-best-answer format with three plausible distractors
- **Complexity level** — How deep the questions go, how many concepts they combine
- **Answer structure** — How correct answers are justified, how distractors are constructed
- **Justification style** — How explanations reference specific APIs, features, or architectural decisions

These examples act as a style guide for the AI. Without them, generated content tends to be either too generic or inconsistently formatted.

**Tip:** Include a mix of easy, medium, and hard examples so the AI calibrates to the full difficulty range.

## Step 3: Create Specs

The spec-driven development approach structures the generation process into three artifacts. Each plays a distinct role. In Claude Code, these are plain Markdown files stored in a `specs/` directory at the project root.

### requirements.md — What to Build

The requirements document defines the desired outcome using user stories and acceptance criteria. For educational content generation, this includes:

- What type of content to produce (e.g., scenario-based multiple-choice questions with per-option justifications)
- How many items to generate and in what distribution across domains and scenarios
- Format and structure requirements (e.g., 4 answer options per question, detailed justifications for each option)
- Quality criteria (e.g., questions must reference specific Claude APIs or SDK features, distractors must be plausible)

Start a Claude Code session and describe what you want to build. Work with Claude to structure the output into formal acceptance criteria — this conversation becomes the foundation for the requirements document.

### design.md — How to Build It

The design document translates requirements into a technical plan. For content generation, this covers:

- The generation strategy (e.g., batch generation of one scenario at a time — 5–7 questions per batch)
- Data models (e.g., the HTML structure for questions, answer options, and embedded justifications)
- Content architecture (e.g., how scenarios map to domains, how questions are organized)
- Correctness properties (e.g., every question must have exactly one correct answer, justifications must reference the relevant Claude feature or API)
- Component design for the delivery artifact (HTML structure, CSS, JavaScript behavior)

The design document is where you make decisions about *how* the AI will generate content — batch strategy, iteration approach, and validation rules.

### tasks.md — Incremental Implementation Steps

The tasks document breaks the design into small, ordered, checkable steps. For content generation, tasks look like:

1. Generate questions for Scenario 1 (Customer Support Agent)
2. Checkpoint review: validate Scenario 1 questions against official documentation
3. Generate questions for Scenario 2 (Code Generation with Claude Code)
4. ...and so on through all scenarios
5. Review domain distribution and fill gaps
6. Build the delivery format (HTML exam)

Each task is checkable (`[x]`) and scoped to be independently completable. This is critical for **resumability** — if a Claude Code session ends, reading `tasks.md` at the start of the next session immediately shows where to resume.

**Resumability is a first-class concern.** Claude Code sessions have a context window, and generating 30–85 questions requires multiple sessions. The `tasks.md` checkpoint file is your authoritative progress tracker across sessions.

## Step 4: Generate Content Iteratively

With specs in place, work through the tasks one at a time. For each batch of content:

1. **Provide context** — Give Claude the exam guide excerpt for the target scenario/domain, plus your official sample Q&A pairs as style reference
2. **Generate a small batch** — Ask for one scenario (5–7 questions) at a time rather than dozens. Smaller batches produce more focused, higher-quality output
3. **Review immediately** — Check each batch before moving on. Look for:
   - Factual accuracy (does the question align with current Anthropic documentation?)
   - Appropriate difficulty (not too easy, not impossibly obscure)
   - Plausible distractors (wrong answers should be believable, not obviously wrong)
   - Clear justifications (explanations should teach, not just state the answer)
4. **Mark tasks complete** — After each batch passes review, check off the corresponding tasks in `tasks.md`. This creates a durable record across sessions.
5. **Iterate and refine** — If a batch has issues, provide feedback and regenerate. Reference specific acceptance criteria when giving feedback (e.g., "This question doesn't meet requirement 3.3 — all four options must be technically plausible")

**Batch size matters.** This project generated questions one scenario at a time (5 questions per batch for the original 30, then 2 extensions per scenario). This balanced quality with throughput. Larger batches (10+) tend to produce repetitive or lower-quality items.

**Version your content.** The question set went through multiple iterations as questions were refined, replaced, and extended (from 30 to 42). Treat content generation as iterative, not one-shot. The specs capture the evolution — update them as you raise the quality bar.

## Step 5: Quality Control and Validation

After generating all content, perform a systematic quality review.

### Review Against Official Documentation

- Cross-reference each question's subject matter with the official Anthropic documentation (docs.anthropic.com)
- Verify that API names, SDK method signatures, feature descriptions, and technical details are accurate and current
- Check that justifications correctly explain *why* an answer is right or wrong
- Flag any content that references deprecated features or outdated information

### Validate Answer Justifications

- Every correct answer justification should clearly explain the reasoning
- Every incorrect answer justification should explain why it's wrong *and* when it might be partially applicable
- Justifications should be educational — a learner reading them should understand the underlying concept better

### Check Domain Distribution

- Tally the number of questions per domain
- Compare against the target weightings from the exam guide
- Fill gaps where domains are underrepresented
- Trim or replace questions in overrepresented domains

For this project, the target distribution across 5 domains was verified after the initial 30 questions and again after extending to 42. The `design.md` contains the exact domain assignment by question number, making distribution audits straightforward.

### Additional Quality Checks

- **No duplicate concepts** — Ensure questions test different aspects across scenarios, not the same concept rephrased
- **Consistent formatting** — All questions should follow the same HTML structure and styling
- **Appropriate difficulty curve** — Mix of configuration/recall, design decision, troubleshooting, and trade-off analysis questions

## Tips and Best Practices

- **Start small, then scale.** Generate one scenario first to calibrate the style and quality before committing to the full set. It's much easier to adjust the approach early.

- **Use the exam guide as your north star.** Every question should trace back to a specific domain and task in the exam guide. If you can't map a question to the guide, it's probably off-scope.

- **Official sample questions are your most powerful input.** The difference between generic AI-generated questions and professional-quality ones often comes down to the examples you provide. If the exam guide includes sample questions, use all of them as style calibration.

- **Keep `tasks.md` current.** This file is your resumability anchor across Claude Code sessions. Mark tasks complete immediately after review passes — don't batch up completions at the end of a session.

- **Review in context, not in isolation.** Read questions in sequence as a learner would. This reveals issues like repetitive phrasing, uneven difficulty, or gaps in topic coverage that aren't visible when reviewing one question at a time.

- **Don't skip the justification review.** Justifications are where most factual errors hide. A question might have the right answer but a misleading or incorrect explanation. These are the hardest to catch and the most important to fix.

- **Plan for multiple iterations.** Expect to revise your content at least 2–3 times. Each pass catches different types of issues — factual accuracy first, then style consistency, then coverage balance.

- **Keep your scope document updated.** If the exam guide or curriculum changes, update your requirements and regenerate affected content. The spec-driven approach makes this straightforward since you can identify exactly which tasks need to be re-executed.

- **Update the granularity of the requirements.** As you go through quality reviews, update the requirements to close quality gaps for the next batches, defining and improving the quality bar over time.

- **Extend iteratively.** This project started at 30 questions and was extended to 42 by adding 2 questions per scenario. The spec-driven structure made this extension straightforward — new phases were added to `tasks.md` and the HTML counter/timer were updated as a final step.
