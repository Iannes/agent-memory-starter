# Architecture proposal

Status: proposed for review, 2026-12-22.

## Intent

Enable a fresh agent with repository access to recover enough verified project context to continue useful work without the previous conversation. Support code and non-code projects, multiple hosts and parallel tasks. Preserve human steering and evidence. Optimize for human attention, retrieval cost and reliability, not volume of memory.

## Non-goals

No agent runtime, mandatory service, embeddings, provider-specific configuration, automatic publishing or promise of perfect recall. No repository-local personal memory pool. Markdown instructions are behavioral guidance, not a security boundary or guarantee of compliance.

## Canonical homes

| Information | Authoritative home | Lifecycle |
| --- | --- | --- |
| Standing rules | AGENTS.md or linked focused project policy | Curate, replace superseded rules |
| Current project context | .agents/MEMORY.md | Compact summary and pointers; replace stale content |
| Requirements and rationale | Existing requirements docs or .agents/decisions/ | Record status and supersession; link rather than duplicate |
| Unresolved substantive questions | .agents/OPEN-QUESTIONS.md or existing issue tracker | Resolve and link evidence |
| Dated events | .agents/memory/ | Append meaningful history, not transcripts |
| Reusable lessons | .agents/learnings/LEARNINGS.md | Deduplicate; promote to tests/checks when possible |
| Active execution | .agents/handovers/<task-id>.md | Replace checkpoint; retire on completion |
| Procedures | .agents/skills/<name>/SKILL.md | Curate; explicit file discovery fallback |
| Code, versions, task status | Actual code/config, Git, existing tracker | Inspect live source; never mirror needlessly |

Use existing canonical locations in an adopted repository. Only create optional records when needed. A project may choose to keep decisions in its existing ADR directory. Stable task IDs must distinguish concurrent tasks, not just agents or dates.

## Retrieval

At task start read root AGENTS.md, current context and the relevant checkpoint. Identify authoritative sources and load only relevant rules, decisions, questions and lessons. Refresh critical constraints at plan changes, after compaction, before high-impact actions and when evidence changes. If sources conflict, inspect current evidence, preserve disagreement and ask only when the unresolved distinction matters. If repository access fails, disclose it and avoid claiming continuity.

## Concurrency and trust

One active writer per task checkpoint where practical; separate task IDs/worktrees for concurrent work. Inspect branch and diffs before editing shared records; do not silently overwrite another agent's changes. Reconcile conflicting durable records through review. A remote checkout sees only pushed content. A handoff is not a transfer of local edits or authorization. Check actual permissions and user intent separately.

## Continuous improvement

Capture reproducible lessons after meaningful work. If a failure recurs, consider the cheapest reliable deterministic test, type, lint rule or script, subject to project scope. Retire redundant instructions once enforcement exists. Do not invent infrastructure to solve hypothetical problems. Keep root instructions lean; measure context cost before imposing hard budgets.

## Rollout

1. Review this proposal and settle minimal required files and ownership.
2. Build reusable records and skills, keeping development history out of new-project defaults.
3. Validate with fresh sessions and synthetic fixtures, including remote/local mismatch.
4. Release only after documented acceptance checks and owner review.

## Influences

General design inspiration: [Kody lean context](https://github.com/kody-hq/kody/blob/main/docs/principles/lean-agent-context.md), [harness engineering](https://github.com/kody-hq/kody/blob/main/docs/contributing/harness-engineering.md), and [memory guide](https://github.com/kody-hq/kody/blob/main/docs/guides/memory.md). Kody is source-available under its own license; no implementation or text is imported. The handoff design also draws on a user-supplied CC0-1.0 handoff procedure and prior repository-based practice. Examples must be synthetic.
