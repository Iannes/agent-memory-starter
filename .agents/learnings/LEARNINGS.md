# Learnings

## L001 — Scope retrieval to the current project

- Observed 2026-12-22: two fresh Codex sessions searched native host memory while reviewing synthetic export fixtures. A generic search in one session returned unrelated project records. Both final reports remained correct.
- Cause: host memory was accessible and retrieval was not limited to project-relevant records; precise host instruction or configuration responsible is unknown.
- Risk: irrelevant context, authority confusion and unintended cross-project exposure.
- Remedy: canonical [memory skill](../skills/memory/SKILL.md#authority-and-reconciliation) clarifies project authority and task-specific justification for external retrieval. For isolated evaluations, constrain host access where supported.
- Evidence: [Experiment A](../../validation/results/2026-12-22-experiment-a.md). Enforcement: instruction only; revised behavior and isolation require reruns. No mechanical control added.
