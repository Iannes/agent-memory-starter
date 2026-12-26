# Learnings

## L001 — Scope retrieval to the current project

- Observed 2026-12-22: two Experiment A sessions searched native host memory; one retrieved unrelated project records. In Experiment B, all three sessions retrieved unrelated host records despite installation of the revised memory skill. All five functional reports remained correct.
- Cause: host memory was accessible and retrieval was not limited to project-relevant records. Experiment B agents explicitly read handoff, not memory; the precise host instruction or configuration responsible is unknown. A constraint in a selectively loaded skill may not be visible before retrieval.
- Risk: irrelevant context, authority confusion and unintended cross-project exposure.
- Remedy: expose the short project-authority constraint in root AGENTS.md and the onboarding example; retain the detailed [memory skill](../skills/memory/SKILL.md#authority-and-reconciliation). Constrain host access for isolated trials where supported.
- Evidence: [Experiment A](../../validation/results/2026-12-22-experiment-a.md), [Experiment B](../../validation/results/2026-12-22-experiment-b.md). Enforcement: instruction only; controlled reruns pending. Different tasks are not a controlled comparison. No mechanical control added.

## L002 — A duplicate current-state claim adds a reconciliation surface

- Observed 2026-12-24 in [Experiment C](../../validation/results/2026-12-24-experiment-c.md): both architectures recovered the same critical facts; one stale snapshot claim was correctly identified by the snapshot variant, and the material-event snapshot variant updated one additional knowledge record. Canonical-first variant did not require a separate snapshot. These are exploratory, qualified observations, not proof of generalized behavior or token savings.
- Cause: the snapshot restated a current format that also lived in accepted requirements/decision; an additional copy must be inspected and reconciled when the format changes.
- Remedy: prefer pointers to canonical homes, avoid duplicating mutable facts. The [follow-ups](../../validation/results/2026-12-25-experiment-c-followups.md) cover a read-only navigation comparison and qualified recovery from reconstructed transfers. Recovery from an original live worktree and strict host-memory isolation remain unverified. The portable contract remains unchanged.
