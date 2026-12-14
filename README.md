### Projects

| Project | What it shows |
|---|---|
| [analytics-agent-evals](https://github.com/mai-matsubara/analytics-agent-evals) | An evaluation harness that gates changes to an AI agent before they reach users: execution-based scoring, a failure taxonomy, a regression gate with safety checks, and a held-out set. Comparing a fixed workflow with a ReAct tool-use loop on Claude Haiku and Sonnet, the gate blocked the switch to ReAct because it answered ambiguous questions instead of asking back; adding a decision step fixed it. With good context, the small model scored 41/41 on dev and 19/20 held-out. |
| [General AgentBench reproduction](https://github.com/mai-matsubara/neurips26-general-agentbench-repro) ([explainer](https://huggingface.co/spaces/mai-kurosawa/neurips26-general-agentbench-repro)) | Reproduced a NeurIPS 2026 result: an agent's Tau2-Bench success drops from 60% to 23% when it runs in a shared framework with 100 irrelevant MCP tools (paper: 63% to 26%). Found and patched a tool-schema bug in the framework. Fully replayable offline; $6.83 total inference cost. |
