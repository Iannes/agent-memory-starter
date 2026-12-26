# Roadmap

Development direction, not a second task tracker. Live GitHub issues and PRs own execution status; accepted decisions and validation reports own architectural conclusions and evidence.

## Foundation and initial evidence

The minimal Git-native starter and memory/handoff skills are implemented. Experiments A, B and C are recorded in [validation](validation/README.md). [PR #4](https://github.com/Iannes/agent-memory-starter/pull/4) merged the Experiment C evidence, not an architectural change. No optional-snapshot design is accepted by this roadmap.

## Architecture refinement

- Independent review of Experiment C returned: [review](validation/results/2026-12-24-experiment-c-review.md), [issue #7](https://github.com/Iannes/agent-memory-starter/issues/7). Preserve the missing dated-memory assertion and evidence/isolation qualifications.
- The [Experiment C follow-ups](validation/results/2026-12-25-experiment-c-followups.md) cover recovery from reconstructed synthetic transfers and a three-way read-only navigation comparison. Recovery from an original live worktree remains unverified.
- Open questions include discovery with weaker navigation, maintenance after a material change across all three variants, and V12 scaling with matched small and expanded histories.
- Use the [context navigation proposal #12](https://github.com/Iannes/agent-memory-starter/issues/12) for owner review. The compact snapshot remains mandatory unless the owner approves a change.

## Reliability and portability

Use the [behavioral acceptance plan](docs/validation.md). Prioritize unresolved authority and host-memory boundaries, then recovery, concurrency, privacy, read-only scope, non-code and no-native-skill-loader portability, and trivial-change overhead. Map work to existing scenario IDs; avoid repeating successful trials without a justified control or changed implementation. Record untested conditions and rerun affected cases after changes.

## Distribution and release

Resolve Q002 (clean distribution) and Q005 (release acceptance threshold) in [open questions](.agents/OPEN-QUESTIONS.md). Test clean adoption independently; ensure development notes, experimental fixtures and pilot governance do not ship as template defaults. Propose a release only after documented acceptance and owner review.

## Deferred research

Elastic Software Engineering Workforce remains a research direction, not a starter requirement. The owner-approved seven-day [autonomous development pilot](docs/development/orchestration.md) is activated via [issue #6](https://github.com/Iannes/agent-memory-starter/issues/6); consult the issue for live progress. It tests development coordination using the existing foundation and introduces no runtime dependency.

Evidence before architectural commitment; canonical records before duplicated summaries; proportional documentation and owner control.
