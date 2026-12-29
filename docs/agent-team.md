# Agent team

I will use GitHub Copilot CLI in a Codespace to orchestrate a custom team for building Mona's Project Pulse dashboard:

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| **Orchestrator** | Claude Opus 5.5 (copilot) | Breaks down requests, delegates work to specialists, manages file scopes and dependencies, integrates results, and reports outcomes. | `.github/agents/orchestrator.agent.md` |
| **Planner** | Claude Opus 5.5 (copilot) | Researches the repository and relevant documentation, identifies risks and edge cases, and produces an implementation plan with file assignments and validation expectations. | `.github/agents/planner.agent.md` |
| **Coder** | GPT-5.5 (copilot) | Implements application logic, fixes bugs, creates assigned runnable-app support files, and validates code within the assigned scope. | `.github/agents/coder.agent.md` |
| **Designer** | Gemini 3.7 Flash (copilot) | Defines and implements the dashboard's UI/UX, accessibility, information hierarchy, responsive behavior, and visual styling. | `.github/agents/designer.agent.md` |
