# Roadmap

Development direction, not a second task tracker. Live GitHub issues and PRs own execution status; accepted decisions and validation reports own architectural conclusions and evidence.

## Foundation and initial evidence

The minimal Git-native starter and memory/handoff skills are implemented. Experiments A, B and C are recorded in [validation](validation/README.md). [PR #4](https://github.com/Iannes/agent-memory-starter/pull/4) merged the Experiment C evidence, not an architectural change. No optional-snapshot design is accepted by this roadmap.

## Initial requirements discovery

The owner approved mandatory initial [requirements discovery](docs/requirements-discovery.md) for new projects. Owner-facing grilling and explicit acceptance of written scope precede implementation planning, commitment and delegation. [PR #15](https://github.com/Iannes/agent-memory-starter/pull/15) and behavioral validation (V16–V19) remain pending.

## Architecture refinement

- Independent review of Experiment C returned: [review](validation/results/2026-12-24-experiment-c-review.md), [issue #7](https://github.com/Iannes/agent-memory-starter/issues/7). Preserve the missing dated-memory assertion and evidence/isolation qualifications.
- The [Experiment C follow-ups](validation/results/2026-12-25-experiment-c-followups.md) cover recovery from reconstructed synthetic transfers and a three-way read-only navigation comparison. Recovery from an original live worktree remains unverified.
- Open questions include discovery with weaker navigation, maintenance after a material change across all three variants, and V12 scaling with matched small and expanded histories.
- Use the [context navigation proposal #12](https://github.com/Iannes/agent-memory-starter/issues/12) for owner review. The compact `.agents/MEMORY.md` snapshot remains mandatory unless the owner approves a change.

## Reliability and portability

Use the [behavioral acceptance plan](docs/validation.md). Prioritize unresolved authority and host-memory boundaries, then recovery, concurrency, privacy, read-only scope, non-code and no-native-skill-loader portability, and trivial-change overhead. Map work to existing scenario IDs; avoid repeating successful trials without a justified control or changed implementation. Record untested conditions and rerun affected cases after changes.

## Distribution and release

Resolve Q002 (clean distribution) and Q005 (release acceptance threshold) in [open questions](.agents/OPEN-QUESTIONS.md). Test clean adoption independently; ensure development notes, experimental fixtures and pilot governance do not ship as template defaults. Propose a release only after documented acceptance and owner review.

## Deferred research

[Research #16](https://github.com/Iannes/agent-memory-starter/issues/16) depends on accepted discovery and a validated foundation. Stage A studies how to separate unresolved decisions from implementation dependencies and divide the roadmap into testable increments. Stage B depends on Stage A and studies demand-driven workforce allocation for ready, authorized work within budget and review capacity. Both stages are research only. Adoption requires separate owner approval and validation.

The owner-approved seven-day [autonomous development pilot](docs/development/orchestration.md) is activated via [issue #6](https://github.com/Iannes/agent-memory-starter/issues/6); consult the issue for live progress. It tests development coordination using the existing foundation and introduces no runtime dependency.

Evidence before architectural commitment; canonical records before duplicated summaries; proportional documentation and owner control.
