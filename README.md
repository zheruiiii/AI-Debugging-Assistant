# AI Debugging Assistant

**A constraint-aware, hypothesis-testing AI debugging assistant for developers.**

An interactive Human–AI Interaction (HAI) research prototype exploring how developers can understand, supervise, and steer AI-assisted debugging without giving an AI agent unrestricted authority over their codebase.

[AI Debugging Assistant — Live Demo](https://zheruiiii.github.io/AI-Debugging-Assistant/Prototype.html) · [🎬 Watch the Demo Video](https://youtu.be/dP41tc5W8a0)

## Demo Video

[![Watch the AI Debugging Assistant demo on YouTube](https://img.youtube.com/vi/dP41tc5W8a0/0.jpg)](https://youtu.be/dP41tc5W8a0)

[Watch the demo on YouTube](https://youtu.be/dP41tc5W8a0)

## Project Information

| | |
| --- | --- |
| Institution | The University of Melbourne |
| Course | INFO90005 Human–AI Interaction |
| Project | Final group project, 2026 |
| Team | 3 members |
| Target users | Experienced developers responsible for reviewing critical code changes |
| Deliverable | Interactive IDE-style web prototype and pilot evaluation |

## The Problem

AI coding assistants can propose convincing fixes without making their evidence, uncertainty, or potential impact on existing code sufficiently clear. In complex codebases, even a seemingly small patch can affect shared dependencies and introduce regressions.

Our project addresses two Human–AI Interaction challenges:

- **Explainability & uncertainty communication:** Help developers distinguish observed evidence from AI inference and understand what remains uncertain.
- **Human oversight & control:** Enable developers to define modification boundaries before the AI acts, intervene during debugging, and recover from incorrect changes.

## Design Approach

We position AI as a **constrained collaborator**, rather than an autonomous repair agent. The central principle is **investigate before modifying**: AI proposes and verifies possible causes, while developers retain authority over code changes.

```mermaid
flowchart LR
    A[Set modification boundaries] --> B[Generate hypotheses]
    B --> C[Test safe hypotheses]
    C --> D{Protected change needed?}
    D -->|Yes| E[Review evidence and authorise once]
    D -->|No| F[Review proposed change]
    E --> F
    F --> G[Verify, approve or roll back]
    G --> H[Restore constraints and summarise]
```

## Key Features

### 1. Multi-Level Code Locking
Developers can establish modification boundaries at the snippet, file, and architecture-layer levels before submitting a debugging request. Protected code remains readable for context, but modifications require permission.

### 2. Constraint-Aware Hypothesis Testing
Instead of immediately producing a final patch, the assistant presents a staged H1 → H2 → H3 workflow. In the demonstrated scenario, hypotheses within the permitted modification scope are investigated before escalating to a protected file.

### 3. Evidence-Based Explainability
The reasoning panel separates the candidate hypothesis, supporting evidence, inference, and confidence. Confidence is communicated as the AI's current assessment—not a guarantee that a hypothesis is correct.

### 4. Diff Review, Verification & Rollback
Developers inspect proposed code changes and review simulated runtime evidence and verification results. Incorrect hypotheses can be rejected or rolled back rather than automatically accepted.

### 5. Risk-Sensitive Authorisation
If accumulated evidence points to a protected file, the assistant requests one-time authorisation, presents the proposed change and its risks, and restores the lock after the verified fix.

### 6. Traceable Debugging Summary
The final summary records the identified root cause, modification location, verification outcome, and restored constraints, supporting accountability and review.

## Prototype Walkthrough

The interactive scenario simulates a regression in an authentication system: users log in successfully but are logged out approximately five seconds later.

1. Set snippet, file, and architecture-layer constraints.
2. Lock `sessionValidator.js` and submit the debugging request.
3. Inspect H1 and H2, their proposed diffs, confidence scores, and simulated results.
4. Review the evidence explaining why H3 requires protected-file access.
5. Grant one-time authorisation if appropriate, verify the fix, and approve or roll back the change.
6. Review the final summary and restored constraints.

## Pilot Evaluation

We conducted a formative pilot with **4 IT graduate students** using pre- and post-task questionnaires, a think-aloud prototype walkthrough, and a short critical-incident interview. Each session lasted approximately 25 minutes.

| Interaction stage | Perceived transparency (/5) | Perceived control (/5) |
| --- | ---: | ---: |
| Boundary setup | 4.00 | **4.25** |
| Hypothesis generation | 3.63 | 3.31 |
| H1 / H2 review and verification | 3.50 | 3.63 |
| Protected-file authorisation | **4.25** | **2.94** |

**Key findings**

- Locking helped participants understand and limit the AI's initial modification scope.
- Evidence, reasoning, and confidence supported trust calibration, but information distributed across panels reduced clarity.
- The H1–H3 sequence needs clearer signposting so that users distinguish sequential tests from independent solution options.
- High transparency during protected-file authorisation did not automatically translate into high perceived control. Participants wanted more active ways to steer the AI, such as editing proposed changes and asking follow-up questions.

These findings informed recommendations for closer integration of evidence and diffs, clearer workflow status, and more granular mixed-initiative controls. The study was exploratory: the small sample and scripted scenario do not establish effectiveness in production IDEs.

## My Contributions

- Contributed to the design of the constraint-aware debugging workflow and human oversight interactions.
- Built the interactive HTML prototype with Claude-assisted coding, translating the interaction concept into a testable IDE-like experience.
- Contributed to prototype evaluation, analysis of participant feedback, and documentation of the research findings in the final project report.

## Tools & Technologies

- **Front-end:** HTML, CSS and JavaScript
- **AI-assisted development:** Claude
- **Research & design:** Human–AI Interaction, interaction prototyping, think-aloud usability testing and questionnaire analysis
- **Deployment:** GitHub Pages

## Run Locally

Download or clone this repository and open [Prototype.html](./Prototype.html) in a modern desktop browser.

No package installation, build step, backend, or API key is required.

> **Prototype scope:** This is a scripted, front-end research prototype. Hypotheses, code diffs, confidence values, runtime logs, and verification outcomes are simulated. It does not connect to a real LLM, IDE, or production codebase, and its locking mechanism does not enforce actual codebase permissions.

## Credits

Developed collaboratively by a three-member team for INFO90005 Human–AI Interaction at the University of Melbourne. This repository presents the project as part of my portfolio and acknowledges the team's shared design and research work.
