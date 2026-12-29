# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate Mona's Project Pulse dashboard.

## Custom agent team

- **Orchestrator** - Coordinates the Planner, Coder, and Designer from GitHub Copilot CLI. It turns the request into phased work, delegates tasks with explicit file scopes, resolves dependencies, and verifies the integrated result. Uses **Claude Opus 5.5 (copilot)**. Definition: [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md).
- **Planner** - Researches the repository and requirements, identifies dependencies and edge cases, and produces a practical implementation plan for the Orchestrator. Uses **Claude Opus 5.5 (copilot)**. Definition: [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md).
- **Designer** - Owns UI/UX, accessibility, information hierarchy, responsive behavior, and the polished visual implementation of the Project Pulse dashboard. Uses **Gemini 3.7 Flash (copilot)**. Definition: [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md).
- **Coder** - Implements the dashboard code and required support configuration, follows repository patterns, and validates behavior and testability. Uses **GPT-5.5 (copilot)**. Definition: [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md).

## How the team builds Project Pulse

The Orchestrator starts with a plan from the Planner, breaks it into phases, and assigns each specialist an explicit file scope. The Designer develops the dashboard's UI/UX and visual structure, while the Coder implements the application and any required launch configuration. The Orchestrator runs work in parallel only when file scopes do not overlap, sequences dependent work, and verifies that the Designer and Coder outputs integrate into one cohesive Project Pulse dashboard.
