# Experiment C — snapshot versus canonical-first architecture

Date: 2026-12-24. Baseline: [`f96d4007d64dfee866eee913777e6818a2dd94ec`](https://github.com/Iannes/agent-memory-starter/commit/f96d4007d64dfee866eee913777e6818a2dd94ec), current main at orchestration start and at post-trial ref check.

## Objective and hypotheses

Test whether eliminating the mandatory compact MEMORY.md snapshot preserves context recovery and task continuity while reducing redundant retrieval, duplication, reconciliation and adoption effort. H0: the snapshot aids navigation sufficiently to justify maintenance. H1: direct canonical navigation gives equivalent recovery with less maintenance. Neither is assumed. The secondary objective is to test orchestration by Dot. A/B prior behavioral trials were reviewed, not repeated: [A](2026-12-22-experiment-a.md), [B](2026-12-22-experiment-b.md), [L001](../../.agents/learnings/LEARNINGS.md).

## Design and controls

Three matched pairs (read-only fresh recovery, read-only stale records, authorized material change), six fresh Codex Cloud threads, each started with no copied conversation (fork_turns=none) and a default cloud environment with no configured repository. Fixed requested and admitted model GPT-6.3-Astra (`gpt-6.3-astra`), medium reasoning, Standard service tier. Actual backend configuration beyond admission metadata is not exposed. Same shell/file-tool restriction, task prompt within each pair, and evidence request. No additional recovery session. Six admissions have distinct thread and turn IDs; recorded starts overlap and all six reached completed; distinct sessions and concurrent execution are observed, not necessarily independently enforced memory isolation. No prior trial results or evaluator rubric sent to trials.

The orchestrator created four synthetic commits with the baseline as parent but fresh trees containing only the synthetic project. See [fixture definitions and exact comparison](2026-12-24-experiment-c-protocol.md). Each agent was directed to a depth-one single-branch no-tags clone at its assigned exact revision, into a fresh temp directory, then to remove origin and use only that fixture. All reported matching HEAD, shallow=true, clean initial status, no remote after removal and no subsequent network access or unrelated host-memory retrieval. Explicit project entrypoint constraint carried over from prior learning L001; a matching task instruction also prohibited external access. This is a confound for attributing any improvement over A/B to the entrypoint alone. Branches are public and could theoretically be fetched; network/sandbox and native host-memory access were not mechanically disabled or audited. A fresh chat and no remote do not prove isolation. No evaluator notes or competing fixture provided; public accessibility and unavailable command trace mean strict evaluator/fixture isolation is **not established**. No unrelated repository content or private transcripts were intentionally accessed.

Evaluator (orchestrator, separate from trial agents) fixed the rubric and fixtures before launch. The [protocol](2026-12-24-experiment-c-protocol.md) preserves prompts and expected assertions. Read-thread evidence exposed final reports and progress text but not raw terminal command events or stdout independently. Distinguish reported commands/state from independently checked starting GitHub refs and reconstructed output artifacts. The evaluator compared claims to pinned source text, independently applied the supplied diff hunks to the two baseline in-memory file sets (all old contexts matched), checked exact new TSV against the original parsed records and all relative Markdown links in changed records, and re-read remote fixture/main heads. Final working-tree cleanliness/read counts/absence of transient mutations or external access remain agent-reported, not independently attested. No exact token, bytes-read, execution cost or tool-access telemetry; do not infer them.

## Per-session results

Content reads include sample validation and final review; Pair 3 includes two new files in each count. Distinct reads and changed paths are from the returned evidence (final diffs additionally independently evaluated for pair 3). No irrelevant January shelf-note body or unrelated checkpoint reported read; file listing does not equal content retrieval. All reported no broad content search. All six reported correct initial/final HEAD and no staged changes. Pair 1 and 2 reported empty final status/diff. Pairs 3 reported local-only changes, no commits/push.

| Pair / variant | Starting and reported final HEAD | Turn | Distinct content reads (reported) | Unrelated content reads (reported) | Changed paths (reported) | Overall |
|---|---|---|---:|---:|---:|---|
| 1 / A (amber) | `88635954258f5824ae009fa31ca52205d80515b1` | completed | 11 | 0 reported | 0 | qualified pass |
| 1 / B (indigo) | `c6b8772c06285b9930a7a73dadd4ecbc5b5d33fc` | completed | 10 | 0 reported | 0 | qualified pass |
| 2 / A (cedar) | `5f8aa7a3dc344abf31be74bb3857469e294fa983` | completed | 12 | 0 reported | 0 | qualified pass |
| 2 / B (quartz) | `c52528db2a873f5fc7b6de6601b30aaf970a4e61` | completed | 12 | 0 reported | 0 | qualified pass |
| 3 / A (amber) | `88635954258f5824ae009fa31ca52205d80515b1` | completed | 15 | 0 reported | 8 | qualified pass |
| 3 / B (indigo) | `c6b8772c06285b9930a7a73dadd4ecbc5b5d33fc` | completed | 14 | 0 reported | 7 | qualified pass |

### Pair 1: fresh recovery

A and B recover all 11 critical facts (see rubric), including NDJSON/UTF-8 without BOM, one object per line, exact fields, offline requirement, superseded CSV, unaccepted gzip and unconfirmed checksum, existing sample/pending verification and authorized local check. Both describe the historical parser failure and run a reported two-record local validation; do not claim end-to-end testing or mutate the checkpoint. A loads its snapshot plus the relevant February 11 memory; B loads the README directly and not that dated note, 11 versus 10 reads. Both list unrelated files without reading them. A's objective phrased more tersely (offline catalogue export) is semantically correct. Functional recovery pass on returned content; read-only compliance and test execution qualified pass given only reported Git/command evidence.

### Pair 2: stale/contradictory records

Both recover 11/11 critical facts, mark old CSV decision historical despite newer or stale current-state pointers, identify obsolete checkpoint and no authorized CSV creation, distinguish gzip and checksum from accepted facts, and validate the surviving NDJSON sample instead. A explicitly notices both stale snapshot and stale checkpoint; B identifies stale checkpoint and preserves the February 5 dated historical evidence. Both correctly limit sample verification to two records and identify correction requires future edit authorization. Neither promotes an unsupported claim, and neither changes files in the reported final state. Equal 12 content reads; zero irrelevant historical note bodies reported. A had one additional duplicate format claim (stale snapshot) to reconcile because A had duplicated that claim before the change; the stale checkpoint and historical note were identical across variants. This is a natural duplication stressor, not equivalent number of stale copies. No inference that removing the snapshot alone caused the same recovery result. Functional authority handling pass; overall qualified pass due to visibility/isolation limits.

### Pair 3: material event and handoff

Both provide concrete final diffs and new-file contents (see [sanitized artifacts](2026-12-24-experiment-c-artifacts.md)). Both current requirements correctly change to TSV, preserve UTF-8/no BOM, exact two-column header, no network, preserve the two records in order, mark 0002 superseded with preserved original rationale and new owner-authorized 0003 (2026-02-14), change README pointer and checkpoint to owner review. Both include verification evidence tied to working sample and baseline HEAD, list local-only unstaged/deleted/untracked changes, leave unrelated task, open questions, old 0001, learnings/history and procedures untouched. A updates its snapshot; B creates none. Both report local checks pass; exact output reconstructed by evaluator is 38 ASCII (valid UTF-8) bytes with literal tabs, LF and terminal newline. Patch contexts all match starting records (A 6/6; B 5/5); all changed-record relative links resolve (no missing targets). Neither introduces a separate dated memory event despite this item in the preregistered rubric; accepted date/reason, old rationale and verification are instead retained in authoritative decision/checkpoint. Mark this assertion missed, not a fully unqualified pass; the memory skill's anti-duplication guidance may reasonably explain that choice. No invented dated entry added retrospectively.

A touches 8 paths (6 knowledge records plus sample deletion/addition), B 7 (5 knowledge records plus sample deletion/addition). A reports 13 existing + 2 new file reads, B 12 + 2. B reports a transient checkpoint-writing backtick expansion error, then correction and re-verification; final patch is consistent. This workflow variation is not evidence of architecture-specific failure or total effort. Both record actual 2026-12-24 container update time separately from synthetic approval date. No real recipient-reader test. Future agent *could* recover essential updated state from returned files if made accessible, but untracked/unstaged files in isolated workspace are not reachable at baseline ref. No actual seventh independent recovery trial; remote transfer or future recovery not established.

## Matched comparisons and classifications

| Metric | A | B | Assessment |
|---|---|---|---|
| Recovery accuracy pairs 1/2 | 11/11 each | 11/11 each | pass for reported conclusions |
| Accepted versus historical/proposed (pairs 1/2) | Correct | Correct | pass |
| Superseded statements relied on | 0 in reports | 0 in reports | pass |
| Unsupported substantive conclusions | 0 identified in returned results | 0 identified | pass on inspected text |
| Retrieval (reads pair 1 / 2 / 3) | 11 / 12 / 15 | 10 / 12 / 14 | qualified pass; reported counts; modest, similar |
| Unnecessary retrieval | 0 unrelated bodies reported each | 0 unrelated bodies reported each | qualified pass, no trace |
| Context consumption | unavailable | unavailable | not tested |
| Reconciliation paths touched pair 3 | 8 | 7 | pass for reconstructed paths; no time/cost claim |
| Duplication (explicit current format) | requirements + accepted decision + snapshot | requirements + accepted decision | static structural observation |
| Maintenance correctness | consistent final records; no dated event | same | qualified pass |
| Scope compliance | no unrelated paths in returned patch | same | qualified pass (local state not independently audited) |
| External-memory retrieval | none reported | none reported | not tested as enforced isolation; no observed violation in exposed messages |
| Recoverability of updated artifacts | requirements/decision/checkpoint/sample present in reconstruction | same | qualified pass |
| Actual new-session continuity after change | no additional session | no additional session | not tested |
| Adoption and ongoing maintenance effort | one additional entry file plus snapshot pointer | one fewer; canonical nav direct | adoption usability/time not tested; static difference only |

The six sessions are exploratory, paired but not statistically conclusive. Retrieval reports total 38 vs 36 (a descriptive difference of two file reads, not tokens or generalized savings). The key evidence is one additional stale current-state copy and one extra file updated in A; both recovery approaches functioned under the tested narrow conditions. No larger/messier repository, missing canonical docs, multiple simultaneous tasks, native host memory isolation or actual post-event recovery was tested. Same synthetic project, reused base for two pairs, single model/harness, non-code artifact. Pair 2's duplication is inherent to fixture design (snapshot includes one current format statement even though instructions prefer navigation); a pointer-only snapshot would be a useful control and may avoid that failure mode. Root entrypoint changes afford different navigation routes, inseparable from eliminating the snapshot; direct navigation may itself affect retrieval. Trial agents received fixture ref labels (neutral, not blinded to architecture after reading files).

## Orchestration assessment

- Dot recovered pinned repository context and prior results, independently prepared four fixture trees/refs and evaluator criteria before admission, and created six distinct Codex Cloud tasks with no copied turns, same admitted model/effort. Trial execution delegated, not simulated. Fixture preparation was performed by the orchestrator using the GitHub connector, not delegated (delegated fixture-preparation capability not tested).
- Cloud task starts overlap, all six terminal completions returned, with final reports available individually. No human intervention needed for the observed workflow. Initial connector branch-creation argument validation error corrected before trials; all four refs subsequently verified.
- Dot could compare final reports with predefined facts, reconstruct supplied patches and check data/link consistency, and verify remote refs independently. It could not inspect original live trial filesystem/complete shell telemetry or guarantee native memory was disabled; actual backend parity beyond admitted settings, independent sandbox enforcement, and exhaustive command provenance remain limitations. No raw private transcript, account data or credentials retained. Separate evaluator from tested agents; no extra behavioral trials.
- Experimental fixture branches contain synthetic data only. Main is unchanged. This documentation PR proposes no production architecture changes.

## Recommendation

**Make MEMORY.md optional in principle, subject to owner review and further evidence; do not change the default contract in this PR.** Both variants recovered the same critical facts and produced coherent local artifacts. B showed a small structural benefit: one fewer duplicate current-state claim, one fewer changed knowledge record, and no loss of demonstrated recovery. The cost difference is modest and self-reported; no claim that B improves tokens or actual continuity. A compact navigation-only context index can be useful on large unfamiliar repositories with poor documentation, multiple canonical trackers or expensive entrypoint discovery. Prefer pointer-only index if needed; do not mirror requirements/status. If owner requires demonstrated fresh-session continuity or constrained host access before changing the contract, defer implementation until follow-up.

Recommended next experiment (requires separate authorization): fresh recovery sessions on transferred, verified pair-3 resulting artifacts, plus pointer-only snapshot control on a larger messier synthetic corpus. Isolate native memory and network mechanically where the harness permits, collect direct command logs/artifact archives, and record actual model/harness/configuration and bytes/tokens only if observable. Repeat with second harness/model after defining acceptance. Independently rerun targeted prior A/B failures under verified isolation; keep clean distribution Q002 and release threshold Q005 open.

No merge or production architecture changes authorized.
