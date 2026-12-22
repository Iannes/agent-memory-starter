# 0001 — Dependency-free context and continuity baseline

Status: accepted as refined by [0002](0002-review-refinements.md), 2026-12-22. Original proposal: 2026-12-22.

Context: portable project knowledge should survive agent and harness changes without external services.

Decision: Markdown and Git as baseline; lean entry point; distinct canonical knowledge, historical events, decisions, learning and task checkpoints; optional enforcement based on observed need.

Alternatives: monolithic instruction file (context growth); mandatory runtime/database (portability and maintenance cost); a single append-only handover (stale state and concurrent collisions).

Consequences: human and agent discipline is required; no guarantee of recall or privacy enforcement; local changes must be transferred before a remote agent can recover them. Validate behavior before release.

Owner authorization: incorporate the independent review's eight findings and refinements into PR #1. This accepts the design direction, not implementation, release or merge.
