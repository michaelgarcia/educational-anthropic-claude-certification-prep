# Educational AI generated content for Claude Certified Architect – Foundations Prep

> **⚠️ Disclaimer:** This generated exam is for educational and practice purposes only. It does not replace, nor supplement, nor is affiliated with official [Anthropic certification](https://anthropic.skilljar.com/) materials. It was created as a way to use Generative AI for creating educational content.

An interactive 42-question prep exam for the **Claude Certified Architect – Foundations** certification, built using [Claude Code](https://claude.ai/code)'s spec-driven development workflow and Claude Sonnet 4.6.

![Prep Exam Preview](educational-prep-exam-anthropic-claude-architect-foundations-screenshot.png)

## Usage

Open `educational-prep-exam-anthropic-claude-architect-foundations.html` in any modern browser. No build step, no dependencies, no server required. Works offline once loaded.

```bash
git clone https://github.com/michaelgarcia808/educational-anthropic-claude-certification-prep.git
open educational-anthropic-claude-certification-prep/educational-prep-exam-anthropic-claude-architect-foundations.html
```

The exam presents 42 scenario-based questions across 6 real-world scenarios and 5 certification domains with a 105-minute countdown timer. Select answers and click Validate to check your response with detailed justifications.

## Replicating This Approach

The primary value of this project is the methodology. See [`METHODOLOGY_GUIDE.md`](METHODOLOGY_GUIDE.md) for the step-by-step workflow, and the [`specs/`](specs/) directory for the actual spec artifacts (requirements, design, tasks) used to build this project. The current methodology was built using Claude Code's spec-driven development capabilities, as a rapid proof of concept. Feel free to repeat it so you can add more questions to the exam and continue to prep until you feel you are ready.

## Project Structure

```
educational-anthropic-claude-certification-prep/
├── inputs/                                                             # Reference materials (not committed — add your own)
│   ├── <exam-study-guide>.pdf                                          # Official certification exam guide (scope document)
│   ├── <sample-questions>.*                                            # Official sample Q&A pairs (style calibration)
│   └── <other-reference-materials>.*                                   # Any additional examples or notes
├── specs/                                                              # Spec-driven development artifacts
│   ├── requirements.md                                                 # What to build (user stories, acceptance criteria)
│   ├── design.md                                                       # How to build it (architecture, data models)
│   └── tasks.md                                                        # Incremental implementation plan
├── educational-prep-exam-anthropic-claude-architect-foundations.html   # The interactive prep exam (open in browser)
├── educational-prep-exam-anthropic-claude-architect-foundations-screenshot.png  # README thumbnail
├── METHODOLOGY_GUIDE.md                                                # Step-by-step guide to replicate this approach
└── LICENSE                                                             # MIT License
```

> **Note for replicators:** The `inputs/` folder is tracked as an empty placeholder. To replicate this approach, populate it with the official exam study guide and any sample Q&A pairs before starting. See [`METHODOLOGY_GUIDE.md`](METHODOLOGY_GUIDE.md) for details on what to place there and why.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
