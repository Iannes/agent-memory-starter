# Behavioral validation

- Task ID: behavioral-validation. Reconciled 2026-12-29 against published main at `5f2a82a0f44e8ffbcaf43ae98484ece51a6eb61c`. Check live main and [pilot issue #6](https://github.com/Iannes/agent-memory-starter/issues/6) before resuming.
- Objective: evaluate the starter against the [behavioral acceptance plan](../../docs/validation.md).
- Confirmed constraints: [decision 0002](../decisions/0002-review-refinements.md); dependency-free core; lazy records; clean distribution deferred.
- Recorded evidence: [Experiments A, B and C](../../validation/README.md#observed-results), [independent review](../../validation/results/2026-12-24-experiment-c-review.md) ([PR #8](https://github.com/Iannes/agent-memory-starter/pull/8)), and [transfer and navigation follow-ups](../../validation/results/2026-12-25-experiment-c-followups.md) ([PR #11](https://github.com/Iannes/agent-memory-starter/pull/11)).
- Cycle 6 documentation on `docs/k27-d28-evidence` links [K27/D28 evidence and decision gates](../../validation/results/2026-12-29-targeted-validation.md). Local Git confirmed the pinned D28 tree and 17 entries. [Admission limits](https://github.com/Iannes/agent-memory-starter/issues/6#issuecomment-8177535978) prevented an isolation trial.
- Next step is independent review of the published diff against [#12](https://github.com/Iannes/agent-memory-starter/issues/12), then a recommendation for explicit owner decision. Keep mandatory `.agents/MEMORY.md`. No merge or release authorization.
