# Behavioral validation

- Task ID: behavioral-validation. Objective: record trial evidence, refine only observed failure modes, continue independent trials.
- Status: Experiments A and B recorded and entry-point clarification merged; Experiment C completed 2026-12-24, documentation prepared for owner review. No production architecture change accepted.
- Working copy: remote GitHub documentation branch docs/experiment-c; base f96d4007d64dfee866eee913777e6818a2dd94ec (observed main at start and after trials). Inspect live HEAD and PR state; no local starter worktree used for documentation.
- Confirmed constraints: [decision 0002](../decisions/0002-review-refinements.md); dependency-free core; lazy records; clean distribution deferred.
- Evidence: [Experiment A](../../validation/results/2026-12-22-experiment-a.md), [Experiment B](../../validation/results/2026-12-22-experiment-b.md), [Experiment C](../../validation/results/2026-12-24-experiment-c.md). Six independent Codex Cloud sessions admitted and completed in C; functional results comparable, strict host-memory isolation and raw command trace not established; actual new-session recovery after material change not tested.
- Completed: original A/B entry-point clarification merged; pinned synthetic C fixture revisions and rubric, collected resulting reports and reconstructed both material-event patches. Prior results preserved.
- Next: owner review the documentation PR and recommendation for optional context index. Propose separate owner-authorized recovery follow-up and isolation controls, targeted A/B reruns; retain mandatory MEMORY.md contract on main until approved. No merge or release authorization.
