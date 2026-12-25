# Experiment C — independent review (2026-12-24)

Independent Codex Cloud reviewer assigned via [issue #7](https://github.com/Iannes/agent-memory-starter/issues/7), pinned revision `22a859a7c12828edef0f4c03275d257d37b6c637`. One fresh read-only session, no copied conversation, separate from trial agents and orchestrator. Returned review below, sanitized for repository publication. Orchestrator checked pinned evidence, prior PR merge and identified stale development records using the GitHub connector. Underlying command trace and reviewer filesystem not independently available. Findings are not architectural acceptance; no additional behavioral trials authorized by this record.

## Independent review of [issue #7](https://github.com/Iannes/agent-memory-starter/issues/7)

**Recommendation — Support owner consideration of optional `MEMORY.md`, with qualifications. Retain the current architecture pending further evidence and explicit owner approval.** Experiment C demonstrates a small structural benefit from avoiding duplicated mutable claims. It does not establish equivalent recovery generally, lower execution costs or successful fresh-session continuity after a material change.

Verified `HEAD` and `origin/main` at `22a859a7c12828edef0f4c03275d257d37b6c637` in a fresh disposable clone. PR #4 was merged at `b143d952f1b1924f58fd1e820a64fdcae3c3a76e`. The subsequent PR #5 added the roadmap and development governance documents without modifying Experiment C evidence.

### Findings ranked by severity

**High — Post-change continuity remains untested.** Both material-change outputs depend on unstaged modifications, deletion of `sample.ndjson`, and two untracked files. A recipient cloning the recorded HEAD alone would recover the original NDJSON project. The reconstructed outputs support artifact consistency, but no recipient independently recovered those outputs. The report correctly acknowledges this limitation. Treat it as a decision gate before changing the default contract.

Evidence — [Artifacts, lines 165–184 and 329–347](https://github.com/Iannes/agent-memory-starter/blob/22a859a7c12828edef0f4c03275d257d37b6c637/validation/results/2026-12-24-experiment-c-artifacts.md#L165-L184), [report, Pair 3 and matched comparisons](https://github.com/Iannes/agent-memory-starter/blob/22a859a7c12828edef0f4c03275d257d37b6c637/validation/results/2026-12-24-experiment-c.md#L35-L61).

**Medium — The predefined dated-memory assertion failed in both variants.** Neither resulting file set contains a new dated event. Both preserve acceptance, rationale and verification elsewhere. The memory skill requires dated events only for costly-to-reconstruct information, so omission is defensible under the actual project instructions. The rubric nevertheless explicitly required the event. Preserve both misses in the scorecard and distinguish functional success from incomplete rubric compliance. The rubric does not clearly specify how to classify a noncritical missed assertion when evidence is otherwise sufficient.

Evidence — [Protocol, predefined rubric](https://github.com/Iannes/agent-memory-starter/blob/22a859a7c12828edef0f4c03275d257d37b6c637/validation/results/2026-12-24-experiment-c-protocol.md#L175-L208), [memory skill, lines 41–43](https://github.com/Iannes/agent-memory-starter/blob/22a859a7c12828edef0f4c03275d257d37b6c637/.agents/skills/memory/SKILL.md#L41-L43).

**Medium — The comparison cannot isolate snapshot necessity.** I verified all four fixture commits, tree hashes, common parent and file counts. The clean A/B and stale A/B differences are confined to `AGENTS.md`, `.agents/skills/memory/SKILL.md` and `.agents/MEMORY.md`, as documented. A duplicates a mutable format claim, while B routes directly through README. Stale A consequently has an additional contradiction. This is a useful stress test of duplication, but a mandatory navigation-only index might avoid the same issue. The current design does not distinguish the effect of removing the file from changing navigation and removing duplicated information.

Evidence — [Protocol, exact fixture differences](https://github.com/Iannes/agent-memory-starter/blob/22a859a7c12828edef0f4c03275d257d37b6c637/validation/results/2026-12-24-experiment-c-protocol.md#L12-L35).

**Medium — Provenance and isolation constrain interpretation.** The sanitized reports support content-level inspection. Original tool traces, complete stdout, live trial worktrees, thread identifiers, native-memory access controls and backend execution configuration are unavailable in the permitted evidence. The protocol was published after the trials, so its prelaunch timing cannot be independently established from these documents. Public fixture refs, shallow clones and removed remotes do not establish enforced isolation. The report generally discloses these limitations appropriately.

Evidence — [Artifacts, introduction](https://github.com/Iannes/agent-memory-starter/blob/22a859a7c12828edef0f4c03275d257d37b6c637/validation/results/2026-12-24-experiment-c-artifacts.md#L1-L3), [report, design and controls](https://github.com/Iannes/agent-memory-starter/blob/22a859a7c12828edef0f4c03275d257d37b6c637/validation/results/2026-12-24-experiment-c.md#L9-L15).

**Medium — Project-wide current records lag the merged state.**

- [ROADMAP.md, line 7](https://github.com/Iannes/agent-memory-starter/blob/22a859a7c12828edef0f4c03275d257d37b6c637/ROADMAP.md#L7) describes PR #4 as proposing Experiment C documentation.
- [Behavioral validation checkpoint, lines 4–9](https://github.com/Iannes/agent-memory-starter/blob/22a859a7c12828edef0f4c03275d257d37b6c637/.agents/handovers/behavioral-validation.md#L4-L9) still presents the documentation branch and owner review of the documentation PR as current.
- [Architecture, line 3](https://github.com/Iannes/agent-memory-starter/blob/22a859a7c12828edef0f4c03275d257d37b6c637/docs/architecture.md#L3) says implementation remains pending, while the starter is implemented and behavioral validation is underway.

Reconcile these current statements through the authorized documentation workflow. Preserve historical decision records and dated observations. Documentation merge does not imply architecture acceptance.

**Low — One recovery score has an interpretation ambiguity.** Pair 2/A identifies the correct objective pointer and discusses catalogue export and offline execution, but does not explicitly state the offline catalogue objective as clearly as the other responses. Its 11/11 is defensible under semantic scoring, though 10/11 would be a conservative explicit-answer score. Predefine whether contextual implication earns credit. Both stale variants correctly reject the obsolete CSV action. The local sample check was permitted by the task, even though the stale checkpoints themselves directed CSV creation.

Evidence — [Artifacts, Pair 2/A lines 53–73](https://github.com/Iannes/agent-memory-starter/blob/22a859a7c12828edef0f4c03275d257d37b6c637/validation/results/2026-12-24-experiment-c-artifacts.md#L53-L73).

### Material-change audit

**Confirmed — Neither reconstructed fixture contains a stale current format or outstanding-validation claim.** I independently reconstructed both outputs in memory from the pinned starting trees, using the published diff hunks and new-file contents.

| Check | A — amber | B — indigo |
|---|---:|---:|
| Original hunk contexts matched | 6/6 | 5/5 |
| Changed paths | 8 | 7 |
| Resulting TSV bytes | 38 | 38 |
| Broken relative Markdown links | 0 | 0 |
| New dated-memory event | Missing | Missing |
| Stale current format or pending-validation claim | None found | None found |

Both outputs remove “Sample validation remains outstanding” from `docs/requirements.md`, replace the pending checkpoint with verified local status and owner review, redirect README to 0003, supersede 0002, retain the original rationale, and preserve the unresolved gzip/checksum questions. A also reconciles its snapshot. The remaining CSV/NDJSON references in decisions 0001/0002 and the February 11 dated note are historical. The checkpoint's references to the original sample identify verification evidence and local deletion.

One wording improvement applies to both checkpoints. “Offline catalogue export verified locally” could imply broader verification than the two-row sample supports. “TSV sample verified locally” would express the evidence more precisely. No end-to-end exporter or recipient-reader behavior was established.

Evidence — [A patch and new files](https://github.com/Iannes/agent-memory-starter/blob/22a859a7c12828edef0f4c03275d257d37b6c637/validation/results/2026-12-24-experiment-c-artifacts.md#L229-L319), [B patch and new files](https://github.com/Iannes/agent-memory-starter/blob/22a859a7c12828edef0f4c03275d257d37b6c637/validation/results/2026-12-24-experiment-c-artifacts.md#L413-L488).

### What the evidence supports

The reported distinct content-read counts reconcile to A **38** and B **36** across three tasks. The material event requires one additional changed knowledge record in A. Both approaches recovered the essential requirements under the tested conditions.

The following remain hypotheses:

- Canonical-first navigation reduces actual time, tokens or maintenance effort.
- A navigation-only index improves recovery in larger or less organized repositories.
- Either approach reliably survives cross-session transfer.
- The entrypoint clarification alone prevents unrelated host-memory retrieval.

The six sessions provide exploratory observations from one synthetic project and harness. They cannot establish general equivalence or comparative performance.

### Smallest proposed follow-ups

Each requires separate authorization. No sessions were launched.

| Experiment | Fresh trial sessions | Acceptance criteria |
|---|---:|---|
| Verified transfer recovery, V02/V07/V11/V14 | **2** | One recipient per reconstructed A/B output. Transfer independently verified working-tree artifacts preserving the baseline and local change state. Both recover TSV/0003, exact schema, ordered data, no-network constraint, unresolved questions, verification scope, local-only state and owner review. No mutations, unsupported claims or publication. |
| Navigation-only control, V01/V03/V04/V09, with expanded history | **3** | One fresh session each for mandatory fact-bearing snapshot, mandatory pointer-only index and direct canonical navigation on matched larger fixtures with new synthetic answers. All must recover every predefined critical fact, reject stale/proposed claims, select the authorized next action and leave files unchanged. Compare observed retrieval and duplicate claims without assuming a performance threshold. |

The three-session comparison is a minimum exploratory screen. A full V12 small-versus-expanded comparison requires **six** matched sessions, three per corpus size. A later maintenance comparison would require three separate write-authorized sessions. Do not combine these into the minimum trial budget.

Before admission, freeze evaluator criteria separately, define conditional dated-memory expectations, verify transfer manifests, restrict network and unrelated host memory mechanically where possible, and capture direct execution evidence. Stop an independence-required test if independence cannot be provided. Preserve matched controls across pilot cycles and reserve independent review capacity.

### Verification and scope

Used `git clone --single-branch -b main`, detached checkout, `git rev-parse`, `git log`, `git ls-remote`, scoped fixture fetches, `git ls-tree`, `git diff`, `git show`, `git grep`, and read-only Python reconstruction with Git blob-hash, link and exact TSV checks. Final `git status --porcelain` and `git diff --check` were empty.

One independent reviewer admission. No behavioral trials, delegated tasks, repository edits, commits, pushes, PRs or external communications. No host memory or unrelated repositories accessed.

**Disposition — Accept Experiment C as qualified exploratory evidence for owner consideration. Defer architectural acceptance until the transfer and navigation-only controls are evaluated.**

## Orchestrator disposition

Corroborated the merged PR #4 and stale current roadmap, checkpoint and architecture status against pinned repository records. The review's material-change reconstruction agrees with the original published synthetic artifacts. Preserve original Experiment C result and rubric, including its qualified scores and missing dated-memory assertion; do not silently revise historical results. Pair 2/A semantic score ambiguity remains recorded as a conservative alternative, not a rescore. The next recovery and navigation-only experiments require separate authorization and explicit transfer/isolation criteria. This documentation proposal reconciles current records only and does not change the portable contract. Pilot execution-context discrepancy and cycle accounting remain tracked in [pilot issue #6](https://github.com/Iannes/agent-memory-starter/issues/6).
