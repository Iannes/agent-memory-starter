# Behavioral validation

- Task ID: behavioral-validation. Reconciled 2026-12-26 against published main at `d5fba3ac3bfb0783dfbfe2ab899be46eac68627b`. Check live main and [pilot issue #6](https://github.com/Iannes/agent-memory-starter/issues/6) before resuming.
- Objective: evaluate the starter against the [behavioral acceptance plan](../../docs/validation.md).
- Confirmed constraints: [decision 0002](../decisions/0002-review-refinements.md); dependency-free core; lazy records; clean distribution deferred.
- Recorded evidence: [Experiments A, B and C](../../validation/README.md#observed-results), [independent review](../../validation/results/2026-12-24-experiment-c-review.md) ([PR #8](https://github.com/Iannes/agent-memory-starter/pull/8)), and [transfer and navigation follow-ups](../../validation/results/2026-12-25-experiment-c-followups.md) ([PR #11](https://github.com/Iannes/agent-memory-starter/pull/11)).
- Recovery was qualified on reconstructed synthetic artifacts. Recovery from the original live worktrees, strict host-memory isolation and complete command traces remain unverified.
- Next: owner review of the [context navigation proposal #12](https://github.com/Iannes/agent-memory-starter/issues/12). Retain mandatory `.agents/MEMORY.md` unless the owner approves a change. Further trials require separate authorization and valid controls. No merge or release authorization.
