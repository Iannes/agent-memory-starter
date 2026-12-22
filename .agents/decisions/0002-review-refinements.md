# 0002 — Independent review refinements

Status: accepted for incorporation into PR #1, 2026-12-22.

Evidence: owner-provided independent Codex review using Ponytail, reviewing revision [1b4cb7e](https://github.com/Iannes/agent-memory-starter/commit/1b4cb7e9b27968269ad0ff09ca44d202c06efcd0). The review recovered project intent, proposal status, next action and branch mismatch using repository files; it reported a clean local worktree and read-only review. The prompt supplied the branch and PR, so this is a guided recovery observation, not an unguided or interruption-recovery test. No raw transcript or local paths retained. Behavioral fixtures remain unexecuted.

Decision: incorporate all eight findings, with owner-approved refinements.

| Finding | Resolution |
| --- | --- |
| 1. Recovery limits | Recover only surviving accessible evidence; explicitly report unknown/unsaved work |
| 2. Transfer | Distinguish committed-unpushed, staged, unstaged, untracked and reachable published revisions |
| 3. Task selection | Stable issue ID or slug, objective/branch/update marker, explicit ambiguity handling; no lock service |
| 4. Validation | Independent expected facts, observable actions, retrieval comparison and configuration-scoped results |
| 5. Authority | Canonical ownership, acceptance before promotion, conflict resolution not based on timestamps |
| 6. Portability | Continue authorized existing workflow rather than assuming a draft PR |
| 7. Lazy records | Minimal core; preserve expensive-to-reconstruct history, not ordinary Git chronology |
| 8. Tooling | No new checker until observed need justifies it |

Additional refinements: separate linked memory and handoff procedures; proportional maintenance for trivial versus complex work; no duplicate policy. The project remains dependency-free. Clean distribution is explicitly deferred (Q002); exact release threshold remains open (Q005).

Consequences: targeted design changes, not a redesign. Independent behavioral trials must still test claims.
