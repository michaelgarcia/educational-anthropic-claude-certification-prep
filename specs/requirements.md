# Requirements Document

## Introduction

This specification defines a prep exam for the Anthropic "Claude Certified Architect – Foundations" certification. The system produces a single self-contained HTML file containing 30 scenario-based multiple-choice questions, one per topic area across all 6 possible exam scenarios. The questions are grounded in the official exam study guide and calibrated to the style and difficulty of the 12 sample questions included in that guide.

## Glossary

- **Prep_Exam**: An interactive, self-contained HTML-based quiz containing 30 questions with multiple-choice answers, justifications, and all embedded CSS/JS
- **Question_Component**: A reusable HTML/CSS/JS component that displays a question, answer options, and validation functionality
- **Exam_Guide**: The Anthropic certification exam guide that defines the 5 domains, 6 scenarios, and task statements covered
- **Scenario**: One of 6 real-world system design contexts used to frame exam questions (Customer Support Agent, Code Generation, Multi-Agent Research, Developer Productivity, CI/CD, Structured Data Extraction)
- **Justification**: An explanation of why each answer option is correct or incorrect
- **Validation_Button**: A UI element that reveals correct answers and justifications when clicked
- **Score_Counter**: A UI component displaying the running count of correct and incorrect answers
- **Countdown_Timer**: A UI component that counts down from 75 minutes, triggered by the first Validate click
- **Fixed_Header**: The dark header component that remains visible at the top of the viewport during scrolling
- **Disclaimer_Text**: An informational notice clarifying the prep exam is for practice purposes only

## Requirements

### Requirement 1: Question Content

**User Story:** As a certification candidate, I want a comprehensive set of 30 professional-level questions covering all 6 exam scenarios, so that I can practice for every scenario that might appear on the real exam.

#### Acceptance Criteria

1. THE Prep_Exam SHALL contain exactly 30 questions: 5 questions per scenario across all 6 scenarios
2. WHEN creating questions, THE Prep_Exam SHALL cover all 5 exam domains proportionally:
   - Domain 1: Agentic Architecture & Orchestration (27%) — ~8 questions
   - Domain 2: Tool Design & MCP Integration (18%) — ~5 questions
   - Domain 3: Claude Code Configuration & Workflows (20%) — ~6 questions
   - Domain 4: Prompt Engineering & Structured Output (20%) — ~6 questions
   - Domain 5: Context Management & Reliability (15%) — ~5 questions
3. THE Prep_Exam SHALL incorporate the 12 sample questions from the official study guide (3 per applicable scenario), supplemented with 2 additional questions per such scenario

### Requirement 2: Scenario Structure

**User Story:** As a certification candidate, I want questions organized by scenario so that I can practice the full decision-making context for each real-world system.

#### Acceptance Criteria

1. THE Prep_Exam SHALL group questions by scenario with a visible scenario label on each question
2. THE six scenarios SHALL be:
   - Scenario 1 (Q1–Q5): Customer Support Resolution Agent
   - Scenario 2 (Q6–Q10): Code Generation with Claude Code
   - Scenario 3 (Q11–Q15): Multi-Agent Research System
   - Scenario 4 (Q16–Q20): Developer Productivity with Claude
   - Scenario 5 (Q21–Q25): Claude Code for Continuous Integration
   - Scenario 6 (Q26–Q30): Structured Data Extraction

### Requirement 3: Question Complexity Standards

**User Story:** As a certification candidate, I want questions that match the complexity of the actual certification exam.

#### Acceptance Criteria

1. THE Prep_Exam SHALL include at least 70% scenario-based questions grounded in the system context
2. WHEN creating questions, THE Prep_Exam SHALL mirror the style of the 12 official sample questions: precise, one-best-answer format, with three plausible distractors
3. THE Prep_Exam SHALL include trade-off questions requiring selection of the MOST effective or appropriate solution
4. THE Prep_Exam SHALL include troubleshooting questions where a symptom is described and the root cause or fix must be identified
5. WHEN creating answer options, all four options SHALL be technically plausible but differ in effectiveness or appropriateness

### Requirement 4: Answer Structure

**User Story:** As a certification candidate, I want each question to have clearly defined answer options so that I can select my response.

#### Acceptance Criteria

1. THE Prep_Exam SHALL provide exactly 4 answer options per question (A–D)
2. WHEN a question requires selection, THE Prep_Exam SHALL indicate exactly one correct answer
3. THE Prep_Exam SHALL include a justification for each answer option explaining why it is correct or incorrect

### Requirement 5: HTML Quiz Interface

**User Story:** As a certification candidate, I want a simple HTML interface so that I can practice without complex setup.

#### Acceptance Criteria

1. THE Prep_Exam SHALL be a single HTML file that works in any modern browser
2. THE Prep_Exam SHALL display all 30 questions sequentially on a single page
3. WHEN displaying a question, THE Prep_Exam SHALL show the question text and all answer options
4. THE Prep_Exam SHALL allow users to select answers by clicking on the options

### Requirement 6: Question Component

**User Story:** As a developer, I want a reusable question component pattern so that all 30 questions have consistent behavior and appearance.

#### Acceptance Criteria

1. THE Question_Component SHALL display the question number, scenario label, and text
2. THE Question_Component SHALL display all answer options as clickable elements
3. WHEN an answer option is clicked, THE Question_Component SHALL visually indicate the selection
4. THE Question_Component SHALL include a "Validate" button
5. WHEN the Validate button is clicked, THE Question_Component SHALL reveal the correct answer
6. WHEN the Validate button is clicked, THE Question_Component SHALL display justifications for all answer options

### Requirement 7: Validation Feedback

**User Story:** As a certification candidate, I want to see detailed feedback after validating my answer so that I can learn from my mistakes.

#### Acceptance Criteria

1. WHEN validation is triggered, THE Question_Component SHALL highlight the correct answer in green
2. WHEN validation is triggered, THE Question_Component SHALL highlight incorrect selected answers in red
3. WHEN validation is triggered, THE Question_Component SHALL display the justification text for each answer option

### Requirement 8: Score Counter

**User Story:** As a certification candidate, I want to see a running count of my correct and incorrect answers so that I can track my progress.

#### Acceptance Criteria

1. THE Prep_Exam SHALL display a Score_Counter in the Fixed_Header
2. THE Score_Counter SHALL show the count of questions answered correctly
3. THE Score_Counter SHALL show the count of questions answered incorrectly
4. WHEN a Validate button is clicked, THE Score_Counter SHALL recalculate and update
5. THE Score_Counter SHALL be visible at all times via the Fixed_Header
6. THE Score_Counter SHALL use green for correct and red for incorrect

### Requirement 9: Countdown Timer

**User Story:** As a certification candidate, I want a countdown timer that simulates exam time pressure.

#### Acceptance Criteria

1. THE Prep_Exam SHALL display a Countdown_Timer showing a countdown from 75 minutes
2. WHEN the first Validation_Button on the page is clicked, THE Countdown_Timer SHALL start counting down
3. WHILE running, THE Countdown_Timer SHALL display remaining time in M:SS format (e.g., "74:59")
4. WHEN subsequent Validation_Buttons are clicked, THE Countdown_Timer SHALL continue without restarting
5. WHEN the timer reaches zero, THE Countdown_Timer SHALL stop and display "0:00"
6. WHEN the page is refreshed, THE Countdown_Timer SHALL reset to 75:00 and remain stopped

### Requirement 10: Fixed Header

**User Story:** As a certification candidate, I want the exam title, timer, score counter, and disclaimer always visible while scrolling.

#### Acceptance Criteria

1. THE Fixed_Header SHALL contain the exam title, subtitle, Countdown_Timer, Score_Counter, and Disclaimer_Text
2. THE Fixed_Header SHALL use CSS sticky positioning so it remains visible at the top during scrolling
3. THE Disclaimer_Text SHALL read: "This prep exam is for educational and practice purposes only. It does not replace, nor supplement, nor is affiliated with official Anthropic certification materials."
4. THE Fixed_Header SHALL maintain the dark gradient background styling
5. THE Prep_Exam main content SHALL include adequate top padding to prevent content from being hidden behind the Fixed_Header

### Requirement 11: Minimal Design

**User Story:** As a certification candidate, I want a clean and simple interface.

#### Acceptance Criteria

1. THE Prep_Exam SHALL use basic CSS styling without external dependencies
2. THE Prep_Exam SHALL be functional without any external JavaScript libraries
3. THE Prep_Exam SHALL work without requiring a web server

### Requirement 12: Incremental Content Generation

**User Story:** As a developer, I want to generate questions in batches of 5 (one scenario at a time) so that execution can be interrupted and resumed at any scenario boundary.

#### Acceptance Criteria

1. THE Prep_Exam content SHALL be created in 6 batches of 5 questions each (one batch per scenario)
2. WHEN generating a batch, questions SHALL cover the domain task statements associated with that scenario
3. WHEN all batches are complete, THE Prep_Exam SHALL contain exactly 30 questions
4. THE tasks.md checkpoint file SHALL serve as the authoritative progress tracker for resuming interrupted generation
