# agent-memory-starter

A portable, Git-native foundation for persistent project knowledge, agent learning and cross-session handoffs.

**Agents are disposable. Project knowledge is not.**

Status: revised architecture; not yet a validated starter template.

## Design

- Markdown and Git as the dependency-free baseline.
- Compact entry instructions and selective context retrieval.
- Canonical knowledge, decisions, learning and task-scoped execution state.
- Verify-before-write memory and proactive handoff procedures.
- Minimal core, optional records created only when useful, and evidence-driven guardrails.

Start with the [architecture](docs/architecture.md), [memory skill](.agents/skills/memory/SKILL.md), [handoff skill](.agents/skills/handoff/SKILL.md) and [acceptance plan](docs/validation.md). This repository uses an initial version of its own protocol during development.

No model, hosted service, MCP server, embedding database or native skill loader is required. Recovery depends on surviving accessible evidence; remote agents cannot magically retrieve unpushed local work or unsaved information.

## License

MIT. See [LICENSE](LICENSE).
