# Agent team

The Mona's Project Pulse dashboard will be built by a coordinated team of four custom agents, orchestrated through GitHub Copilot CLI in a Codespace:

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| **Orchestrator** | Claude Opus 5.5 (copilot) | Coordinates the specialist agents, breaks work into phases, manages dependencies and file ownership, and verifies the integrated result. | `.github/agents/orchestrator.agent.md` |
| **Planner** | Claude Opus 5.5 (copilot) | Researches the repository and requirements, identifies dependencies and edge cases, and produces an ordered implementation plan without writing code. | `.github/agents/planner.agent.md` |
| **Coder** | GPT-5.5 (copilot) | Implements the dashboard logic and runnable-app support within the assigned scope, using clear, deterministic, testable code and validating the changes. | `.github/agents/coder.agent.md` |
| **Designer** | Gemini 3.7 Flash (copilot) | Defines and implements the dashboard’s UI/UX direction, including accessibility, information hierarchy, responsive behavior, visual clarity, project cards, status badges, and priority treatment. | `.github/agents/designer.agent.md` |

The Orchestrator starts with the Planner, then assigns non-overlapping implementation and design work to the Coder and Designer, and finally checks that the completed dashboard works together as a cohesive result. All agents leave staging, commits, and pushes to the learner.