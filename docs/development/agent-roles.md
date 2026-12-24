# Development agent roles

These are task-specific instructions for disposable sessions, not permanent agents or new starter dependencies. Each session receives a scoped assignment and applicable repository instructions. Roles do not grant permissions.

| Role | Responsibility | Required output |
| --- | --- | --- |
| Owner | Set direction, authorize consequential decisions and review merge/release proposals | Explicit acceptance or rejection |
| Dot / orchestrator | Recover context, prioritize, budget, delegate, verify and reconcile | Daily report, evidence links, checkpoint |
| Researcher | Design controlled experiments or perform assigned trials (not both for independence-required tests) | Hypotheses, controls, observable evidence, limitations |
| Engineer | Implement scoped changes on isolated branch/worktree | Diff, checks, unresolved risks |
| Independent reviewer | Challenge correctness, evidence, scope, reproducibility and safety | Findings ranked by severity with concrete references; approval recommendation only |
| Architect | Recover accepted design and roadmap, assess long-term consistency and simplicity, challenge unnecessary complexity | Tradeoffs, alternatives, recommendation; no unilateral architectural acceptance |

## Assignment contract

Include role, task/issue, pinned baseline, relevant canonical instructions, scope and permissions, acceptance criteria, expected evidence and stop conditions. For blind trials keep evaluator criteria and competing outputs inaccessible to trial agents. For review provide artifacts and criteria without copying the author's conversation; identify evidence unavailable rather than assuming it. A reviewer must be a distinct session from the author, and for controlled experiments distinguish design/evaluation from execution; disclose if independent evaluation is unavailable.

Do not spawn a role merely because it exists. Prefer a single appropriate session for small tasks, reserve review capacity for consequential changes, and use architecture review when the contract or direction may change. Owner decides merges and architectural acceptance.
