# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate the custom agent team that will build Mona's Project Pulse dashboard.

| Agent | Target model | Responsibility | Agent definition |
| --- | --- | --- | --- |
| **Orchestrator** | Claude Opus 5.5 (copilot) | Breaks the dashboard work into phases, delegates tasks to specialist agents, manages dependencies and file scope, and verifies the integrated result without implementing it directly. | [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md) |
| **Planner** | Claude Opus 5.5 (copilot) | Researches the repository and requirements, identifies implementation dependencies and edge cases, and produces a practical, file-specific plan for the orchestrator. | [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md) |
| **Designer** | Gemini 3.7 Flash (copilot) | Defines the dashboard's UI/UX, accessibility, responsive layout, information hierarchy, visual styling, and Project Pulse design direction. | [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md) |
| **Coder** | GPT-5.5 (copilot) | Implements the assigned application code and support configuration, follows repository patterns, and validates the runnable dashboard behavior. | [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md) |
