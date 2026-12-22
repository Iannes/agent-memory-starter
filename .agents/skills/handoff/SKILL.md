---
name: handoff
description: Maintain task checkpoints and recover interrupted work using repository evidence.
---

# Handoff (draft)

Identify the exact project, task ID, branch and working copy before work. Read current requirements and the existing checkpoint. Use the existing canonical project records, not parallel copies.

Before substantial implementation, after a meaningful milestone or check, at plan changes and before stopping, replace the task checkpoint in place. Include only relevant fields:

- Objective, status, confirmed constraints, pending decisions and links to plan/issue/PR.
- Completed work, first unfinished step, blockers.
- Checkout/worktree, branch, observed HEAD, staged/unstaged/untracked changes and local versus pushed state.
- Latest verified result, command/evidence, tested revision and environment; pending checks and persistent-state effects.
- First authorized next action.

Never include secrets or sensitive local paths in public records; use a safe alias when needed and tell the next agent how to resolve it locally. A checkpoint cannot authorize commit, push, merge, deployment or new scope.

On resume, compare notes with live Git status, diffs, recent commits and relevant untracked files. Preserve unrelated edits. If remote-only, report what cannot be retrieved and request an authorized transfer if needed. Treat interrupted checks and changed code without matching evidence as unverified. Re-run relevant checks within scope.

Keep the same draft PR and branch for subsequent stages when applicable; inspect intended changes before publication. Verify remote results. Never merge without approval. On completion, capture durable lessons and decisions, then retire the checkpoint.

This procedure works as a linked Markdown file without native skill discovery.
