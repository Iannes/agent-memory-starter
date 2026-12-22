# agent-memory-starter

A portable, Git-native foundation for persistent project knowledge, agent learning and cross-session handoffs.

**Agents are disposable. Project knowledge is not.**

Status: minimal starter candidate; behavioral validation and clean distribution remain pending.

## Start here

Use the [onboarding guide](docs/onboarding.md) to adopt the two canonical skills, a short agent entry point and a compact current-context record in a new or existing Git repository. The guide deliberately copies only reusable files; do not generate a repository from this development tree as-is.

- [Memory skill](.agents/skills/memory/SKILL.md) — retrieve and retain evidence-backed knowledge.
- [Handoff skill](.agents/skills/handoff/SKILL.md) — preserve and recover task state.
- [Record examples](docs/record-examples.md) — optional records, created only when useful.
- [Architecture](docs/architecture.md) — design and canonical ownership.
- [Behavioral acceptance plan](docs/validation.md) and [fixture setup](validation/README.md) — independent trials.

No model, hosted service, MCP server, embedding database or native skill loader is required. Recovery depends on surviving accessible evidence; remote agents cannot retrieve inaccessible unpushed work or unsaved information. Markdown is guidance, not a security boundary.

## License

MIT. See [LICENSE](LICENSE).
