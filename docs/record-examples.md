# Optional record examples

These are synthetic examples, not mandatory schemas or files to copy wholesale. Use existing canonical homes; create a record only when it has distinct value. The [memory skill](../.agents/skills/memory/SKILL.md) and [handoff skill](../.agents/skills/handoff/SKILL.md) govern behavior.

## Accepted decision (existing ADR directory or .agents/decisions/0001-export-format.md)

~~~markdown
# 0001 — Export format
Status: accepted, 2026-01-05
Authority: owner confirmation in issue #12 (synthetic)
Decision: export UTF-8 CSV with a header row.
Rationale: recipient imports CSV directly; JSON was rejected for that workflow.
Verification: sample import succeeded with fixture export.csv.
Supersedes: none.
~~~

A later proposal is not an accepted decision. If superseded, link the replacement and remove stale current requirements.

## Task checkpoint (.agents/handovers/issue-12.md)

~~~markdown
# issue-12 — Export report

- Status/update: implementation in progress; 2026-01-06T10:00:00Z.
- Objective: generate the CSV report; constraints: decision 0001.
- Working copy: local checkout alias export-worktree, branch feat/export.
- Revision: <observed HEAD>; reachable remote: <observed remote revision>.
- Changes: one committed-unpushed change; src/export.js staged; test/export.test.js unstaged; sample.csv untracked. Remote cannot recover these without authorized transfer.
- Completed: header generation; first unfinished step: verify quoting.
- Verified: <actual command, tested revision/artifact, environment, observed result>; quoting test interrupted, result unknown.
- Next: inspect surviving edits and run authorized quoting check; do not push automatically.
~~~

Replace the checkpoint as work progresses. Do not copy these example file names or claims into real task state.

## Costly-to-reconstruct event (.agents/memory/2026-01-06.md)

~~~markdown
# 2026-01-06
Observed: the recipient's importer rejects a BOM; synthetic import fixture failed with BOM and passed without it.
Evidence: local disposable fixture import-results.txt (redacted result).
Follow-up: record the accepted encoding requirement in decision 0001 if confirmed.
~~~

## Reusable lesson (.agents/learnings/LEARNINGS.md)

~~~markdown
# Learnings
- CSV quoting: two fixtures failed because embedded quotes were not doubled.
  Cause: string concatenation instead of existing serializer.
  Remedy: reuse the serializer; regression fixture covers embedded quotes.
  Evidence: test/export.test.js; enforcement: regression test.
~~~

## Open question (existing tracker or .agents/OPEN-QUESTIONS.md)

~~~markdown
# Open questions
- Q001: Does the recipient require CRLF? Pending owner confirmation; do not treat as an accepted requirement.
~~~

A dated event or lesson should not duplicate a decision or a test merely to fill a ledger.
