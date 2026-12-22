# agent-memory-starter

A portable, Git-native foundation for persistent project knowledge, agent learning and cross-session handoffs.

**Agents are disposable. Project knowledge is not.**

Status: architecture proposal; not yet a validated starter template.

## Design

- Markdown and Git as the dependency-free baseline.
- Compact entry instructions and selective context retrieval.
- Explicit separation of current knowledge, historical events, decisions, learning and execution state.
- Evidence-backed memory writes and task-scoped checkpoints.
- Optional deterministic guardrails when recurring failures justify them.

Start with the [architecture proposal](docs/architecture.md), [memory protocol](docs/memory-protocol.md) and [acceptance scenarios](docs/validation.md). The repository uses an initial version of its own protocol during development.

No model, hosted service, MCP server, embedding database or native skill loader is required. Agents need appropriate file access; remote agents cannot magically retrieve unpushed local work.

## License

MIT. See [LICENSE](LICENSE).
