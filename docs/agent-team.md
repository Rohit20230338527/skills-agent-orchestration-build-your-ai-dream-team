# Agent team

I will use four custom agents to build Mona's Project Pulse dashboard. GitHub Copilot CLI in a Codespace will orchestrate the work, with the Orchestrator delegating scoped tasks to the specialist agents.

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Coordinates the Planner, Coder, and Designer; turns the plan into phases; assigns explicit file scopes; runs independent work in parallel; sequences dependent work; and verifies the integrated result. | [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md) |
| Planner | Claude Opus 5.5 (copilot) | Researches the repository and requirements, identifies dependencies and edge cases, and produces an ordered implementation plan with file assignments and validation expectations. | [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md) |
| Coder | GPT-5.5 (copilot) | Implements code and runnable-app support within the files assigned by the Orchestrator, with explicit errors, deterministic behavior, and validation. | [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md) |
| Designer | Gemini 3.7 Flash (copilot) | Defines the Project Pulse UI/UX, accessibility, information hierarchy, interaction flow, responsive behavior, and visual styling within the assigned design scope. | [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md) |
