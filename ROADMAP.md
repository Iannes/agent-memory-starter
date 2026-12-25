# Roadmap

Development direction, not a second task tracker. Live GitHub issues and PRs own execution status; accepted decisions and validation reports own architectural conclusions and evidence.

## Foundation and initial evidence

The minimal Git-native starter and memory/handoff skills are implemented. Experiments A, B and C are recorded in [validation](validation/README.md). [PR #4](https://github.com/Iannes/agent-memory-starter/pull/4) merged the Experiment C evidence, not an architectural change. No optional-snapshot design is accepted by this roadmap.

## Architecture refinement

- Independent review of Experiment C returned: [review](validation/results/2026-12-24-experiment-c-review.md), [issue #7](https://github.com/Iannes/agent-memory-starter/issues/7). Preserve the missing dated-memory assertion and evidence/isolation qualifications.
- Design and run owner-authorized fresh-session recovery from verified transferred post-change artifacts.
- Compare a navigation-only context index, mandatory snapshot and canonical-first approach on larger representative fixtures; predeclare assertions and avoid reusing exposed answers.
- Present an architectural decision proposal with evidence, costs, risks and onboarding implications. Retain the current contract until owner approval.

## Reliability and portability

Use the [behavioral acceptance plan](docs/validation.md). Prioritize unresolved authority and host-memory boundaries, then recovery, concurrency, privacy, read-only scope, non-code and no-native-skill-loader portability, and trivial-change overhead. Map work to existing scenario IDs; avoid repeating successful trials without a justified control or changed implementation. Record untested conditions and rerun affected cases after changes.

## Distribution and release

Resolve Q002 (clean distribution) and Q005 (release acceptance threshold) in [open questions](.agents/OPEN-QUESTIONS.md). Test clean adoption independently; ensure development notes, experimental fixtures and pilot governance do not ship as template defaults. Propose a release only after documented acceptance and owner review.

## Deferred research

Elastic Software Engineering Workforce remains a research direction, not a starter requirement. The owner-approved seven-day [autonomous development pilot](docs/development/orchestration.md) is activated via [issue #6](https://github.com/Iannes/agent-memory-starter/issues/6); consult the issue for live progress. It tests development coordination using the existing foundation and introduces no runtime dependency.

Evidence before architectural commitment; canonical records before duplicated summaries; proportional documentation and owner control.
