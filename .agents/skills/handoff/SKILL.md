---
name: handoff
description: Maintain task checkpoints and recover interrupted work using repository evidence.
---

# Handoff

Use for tasks where interruption, transfer or uncertain state would materially affect the next step. Trivial work needs no checkpoint; read-only reviews do not edit one.

## Select the task

Identify the repository, requested task, branch/revision and accessible working copy or artifact. Prefer a stable issue ID (e.g. issue-42) or a short descriptive slug (e.g. search-index). Use one checkpoint per task, not per agent or day. Match by user request, objective, issue/PR and branch/worktree; inspect plausible matches and ask only if ambiguity affects work. A separate checkpoint reduces collisions but does not lock shared files.

## Checkpoint

Before substantial implementation, after a meaningful milestone or check, at plan changes and before stopping, replace the task checkpoint in place. Include only relevant fields:

- Task ID, objective, status, last update (ISO date/time when available), confirmed constraints by reference, pending decisions and links to plan/issue/PR.
- Completed work, first unfinished step and blockers.
- Working copy or safe locator, branch, observed HEAD, reachable published revision/ref; distinguish committed-but-unpushed work, staged edits, unstaged edits and untracked files. State which required artifacts are unavailable remotely. For a non-code task, record the equivalent artifact and version.
- Latest verified result, command/evidence, tested revision/artifact and environment; pending/interrupted checks and persistent-state effects.
- First authorized next action.

Never include secrets or sensitive local paths in public records; use a safe alias when needed and explain local resolution. A checkpoint cannot authorize commit, push, merge, deployment or new scope. Promote newly accepted requirements to their canonical home under the [memory skill](../memory/SKILL.md), linking rather than duplicating.

## Recover

Recover only from the last successful checkpoint and surviving accessible artifacts. Compare notes with live Git status, staged/unstaged diffs, recent commits and relevant untracked files (or equivalent artifact evidence). Check relevant instructions after context loss. If a checkpoint is missing or stale, reconstruct supported state; do not guess unsaved work, lost conversation decisions or interrupted results. Changed code without matching evidence is unverified. Rerun relevant checks within scope.

Preserve unrelated edits and check for shared-record conflicts; separate task IDs are not locking. If remote-only, identify which implementation is missing and request an authorized transfer if needed. A checkpoint is neither a backup nor a transfer. Never automatically commit or push to preserve work.

Continue the existing authorized workflow where applicable; inspect intended changes before publication and verify remote results. Never merge without approval. On completion, capture useful durable knowledge, remove the active pointer and retire or remove the checkpoint once no longer needed; Git preserves committed history.

This linked procedure does not require native skill discovery.
