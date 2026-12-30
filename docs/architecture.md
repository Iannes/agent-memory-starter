# Architecture

Status: revised design baseline approved for incorporation on 2026-12-22; minimal starter implemented; packaging and full behavioral validation remain pending. The accepted portable contract is unchanged.

## Intent

Enable a fresh agent with repository access to recover enough verified project context to continue useful work without the previous conversation. Support code and non-code projects, multiple hosts and parallel tasks. Preserve human steering and evidence. Optimize for human attention, retrieval cost and reliability, not volume of memory.

## Non-goals

No agent runtime, mandatory service, embeddings, provider-specific configuration, automatic publishing or promise of perfect recall. No repository-local personal memory pool. Markdown instructions guide behavior; they are not a security boundary or guarantee of compliance. Recovery is limited to surviving accessible evidence, not unsaved work or conversation-only facts.

## Initial product discovery

The complete Starter begins with mandatory owner-facing [requirements discovery](requirements-discovery.md), canonical product documentation and explicit owner acceptance before implementation planning. Memory and handoff remain independently reusable primitives; they do not substitute for initial alignment. Established projects reuse accepted records and reopen discovery only for material changes or unresolved intent. This owner-approved extension preserves the existing memory architecture; behavioral validation is pending.

[Planning after acceptance](post-discovery.md) keeps the product definition authoritative, maps unresolved decisions separately from implementation dependencies and leaves status in the configured tracker. These optional invocations introduce no additional mandatory memory records.

## Minimum portable contract

- A discoverable entry point (AGENTS.md), concise current-context route (.agents/MEMORY.md), and linked memory and handoff procedures under .agents/skills/.
- A human-facing README for the distributed starter. Existing projects may use equivalent canonical locations and onboarding docs.
- Optional records are created only when they have distinct useful content. A task checkpoint is needed when interruption or transfer would materially cost time or risk correctness.

| Information | Authoritative home | Lifecycle |
| --- | --- | --- |
| Standing rules | AGENTS.md or linked focused policy | Curate; replace superseded rules |
| Current project context | .agents/MEMORY.md | Compact navigation and facts with no better home |
| Requirements and rationale | Existing requirements docs or .agents/decisions/ | Record acceptance and supersession; link rather than duplicate |
| Unresolved substantive questions | Existing tracker or .agents/OPEN-QUESTIONS.md | Resolve and link evidence |
| Dated events | .agents/memory/ | Optional; preserve costly-to-reconstruct history |
| Reusable lessons | .agents/learnings/LEARNINGS.md or existing equivalent | Optional; deduplicate and promote when justified |
| Active execution | .agents/handovers/<task-id>.md | Create as needed; replace and retire |
| Procedures | .agents/skills/<name>/SKILL.md | Canonical linked Markdown, native discovery optional |
| Code, versions, task status | Actual artifacts/config, Git, existing tracker | Inspect live sources; avoid mirroring |

Do not create empty ledgers or directories merely to satisfy the layout. Git is the normal change history, but does not necessarily preserve rejected experiments, rationale or unstored observations.

## Authority and retrieval

The [memory skill](../.agents/skills/memory/SKILL.md) defines the write, authority and reconciliation protocol. At task start read the entry point and current context, identify the requested task, then load only applicable instructions, decisions, lessons and evidence. Follow the [handoff skill](../.agents/skills/handoff/SKILL.md) for substantial tasks and recovery. Refresh critical constraints at plan changes, after known context loss, before consequential actions and when evidence changes. If access fails, disclose it and avoid claiming continuity.

## Concurrency and trust

Separate task IDs/worktrees reduce collisions but are not locks. Prefer one active writer per task; inspect live revisions and diffs before editing shared records, and reconcile conflicts through Git review. A remote checkout sees only accessible published artifacts; a local checkpoint does not transfer implementation or grant authorization. Recovery limits and checkpoint selection are defined in the handoff skill.

## Continuous improvement

Capture reproducible lessons when useful. Consider the cheapest reliable mechanical guardrail for recurring failures: tests, types, lint or scripts. Retire redundant instructions once enforcement exists. No new validation tooling is required now; use observed failures to justify it. Keep root instructions lean; measure retrieval cost before imposing hard budgets. The memory skill defines proportional maintenance.

## Rollout

1. Review architecture and incorporate independent findings (completed at design level).
2. Build reusable records and skills without forcing optional ledgers.
3. Validate with fresh sessions and synthetic fixtures, including remote/local mismatch.
4. Resolve clean distribution of template versus development memory (deferred; tracked in open questions).
5. Release only after documented acceptance checks and owner review.

## Influences

General design inspiration: [Kody lean context](https://github.com/kody-hq/kody/blob/main/docs/principles/lean-agent-context.md), [harness engineering](https://github.com/kody-hq/kody/blob/main/docs/contributing/harness-engineering.md), and [memory guide](https://github.com/kody-hq/kody/blob/main/docs/guides/memory.md). Kody is source-available under its own license; no implementation or text is imported. The handoff design draws on a user-supplied CC0-1.0 procedure and prior repository-based practice. Examples must be synthetic.
