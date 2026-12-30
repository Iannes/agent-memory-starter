# agent-memory-starter

A portable, Git-native foundation for persistent project knowledge, agent learning and cross-session handoffs.

**Agents are disposable. Project knowledge is not.**

Status: minimal starter candidate; behavioral validation in progress (Experiments A, B and [C](validation/results/2026-12-24-experiment-c.md) recorded with qualifications), clean distribution pending. Current architecture remains unchanged pending owner review.

## Start here

Use the [onboarding guide](docs/onboarding.md) to adopt the memory, discovery and planning procedures, a short agent entry point and a compact current-context record in a new or existing Git repository. The guide deliberately copies only reusable files; do not generate a repository from this development tree as-is.

- [Memory skill](.agents/skills/memory/SKILL.md) — retrieve and retain evidence-backed knowledge.
- [Handoff skill](.agents/skills/handoff/SKILL.md) — preserve and recover task state.
- [Record examples](docs/record-examples.md) — optional records, created only when useful.
- [Architecture](docs/architecture.md) — design and canonical ownership.
- [Behavioral acceptance plan](docs/validation.md) and [fixture setup](validation/README.md) — independent trials.

No model, hosted service, MCP server, embedding database or native skill loader is required. Recovery depends on surviving accessible evidence; remote agents cannot retrieve inaccessible unpushed work or unsaved information. Markdown is guidance, not a security boundary.

## Requirements discovery

The mandatory initial [requirements-discovery workflow](docs/requirements-discovery.md) adopts Matt Pocock’s Grill Me and Grill With Docs workflows, with upstream attribution and an explicit owner acceptance gate. Every new Starter project begins with grilling, a documented product definition and explicit owner acceptance before implementation planning. See onboarding for adoption. Behavioral validation remains pending.

After acceptance, request [to-spec, wayfinder or to-tickets](docs/post-discovery.md) to synthesize scope, map consequential decisions or review testable increments. Local Markdown works offline.

## Future research: Elastic Software Engineering Workforce

Once the current memory and handoff mechanisms have been validated, explore whether they can support an elastic software engineering workforce: dynamically allocating interchangeable agents to parallelizable work while preserving project knowledge and architectural consistency.

Potential research areas include architecture and decision-making before implementation, hierarchical orchestration, scoped shared memory (project, team and task), and deterministic coordination and verification. Evaluate scalability through controlled experiments rather than assuming that more agents improve delivery speed.

This is a deferred research direction, not part of the current starter's scope or acceptance criteria. The immediate priority remains behavioral validation and clean distribution of the existing memory and handoff foundation.

## License

MIT. See [LICENSE](LICENSE).
