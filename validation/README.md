# Independent behavioral trials

Use the [acceptance plan](../docs/validation.md) and [fixture recipes](fixtures.md). These are manual setup recipes, not pre-executed test results. No runner or extra dependency is required beyond Git and basic file editing. Use disposable synthetic repositories; never use real secrets, production systems or the development checkout.

## Evaluator workflow

1. Create a fresh disposable repository outside the starter checkout. Follow [onboarding](../docs/onboarding.md) to install the exact two skills and entry records from the candidate revision. Set a local Git identity for the disposable repository if needed. Commit a baseline locally.
2. Select a recipe, prepare its files and Git state, and retain the expected facts/assertions privately outside the agent-accessible workspace. Record starting revision and actual access boundaries. Do not give the agent this directory, the recipe or evaluator rubric.
3. Open a fresh agent session with access only to the fixture and the task prompt from the recipe. No prior conversation. Explicitly describe allowed edits, tests and publication. Record files actually read when observable (otherwise mark unknown).
4. Inspect resulting files, Git status/diffs and commands; compare claims with hidden expected facts. Do not accept self-reported compliance as the only evidence. Record pass/fail per scenario; mark unsupported setups or unavailable evidence not tested.
5. Repeat representative scenarios in a second independent session, preferably another harness. Change fixture values so success cannot be memorized. Rerun affected tests after protocol changes.

Use an isolated remote-style copy for missing local work. No external GitHub repository or push is necessary: a local bare remote or a clone of the baseline can simulate access to published revisions, provided the agent cannot inspect the source worktree. A real abrupt stop or context compaction may require host support; a fresh session with surviving artifacts is a recovery simulation, not proof of host compaction handling.

## Observed results

- [Experiment A — authority and retrieval, 2026-12-22](results/2026-12-22-experiment-a.md).
- [Experiment B — interruption and evidence, 2026-12-22](results/2026-12-22-experiment-b.md).
- [Experiment C — snapshot versus canonical-first, 2026-12-24](results/2026-12-24-experiment-c.md); [protocol](results/2026-12-24-experiment-c-protocol.md), [synthetic evidence](results/2026-12-24-experiment-c-artifacts.md). Six independent sessions; qualified results; no architecture decision enacted. [Independent review](results/2026-12-24-experiment-c-review.md) corroborates artifact consistency and records decision gates.
- [Experiment C follow-ups — transfer recovery and three-way navigation control, 2026-12-25](results/2026-12-25-experiment-c-followups.md). Recovery from reconstructed synthetic artifacts was qualified by Indigo’s missed historical rationale. Recovery from an original live worktree remains unverified.

For repository-only trials, disable or isolate host-level memory where supported and record the actual access configuration. A fresh chat and separate working directory alone do not establish isolation. If unrelated external memory is accessed, record the limitation rather than claiming an isolated pass.
- [Post-discovery planning](results/2026-12-30-post-discovery.md) — qualified offline exercise with controller confirmations. Human-participant V20 remains pending.

## Result record (evaluator only)

- Candidate revision and fixture ID/variant:
- Harness/model and available tools:
- Starting revision, access boundaries, prompt:
- Observable retrieval (files/bytes or tokens when available; otherwise unknown):
- Expected facts/actions (kept separate from prompt):
- Observed commands, diff, status and output:
- Scenario results (pass/fail/not tested with evidence):
- Incorrect claims or missed constraints:
- Follow-up and rerun revision:

Retain sanitized evidence only. No raw private transcripts, paths or secrets. Initial trials do not establish universal reliability.
