# Experiment C follow-ups — transfer recovery and navigation-only control

Date: 2026-12-25. Governing main: `22a859a7c12828edef0f4c03275d257d37b6c637`. Owner-authorized follow-ups to [Experiment C](2026-12-24-experiment-c.md), [independent review #7](https://github.com/Iannes/agent-memory-starter/issues/7). This is an evidence record, not an accepted architecture decision. Original C results and rubric remain unchanged.

## Transfer recovery (two trials, 24 December)

[Issue #9 complete evidence, rubric, prompts, reports and independent evaluation](https://github.com/Iannes/agent-memory-starter/issues/9#issuecomment-8036825807). Prior published synthetic changed-file artifacts were reconstructed into verified transfer trees, not obtained from an original live/private trial worktree. Two recipients shallow-cloned their assigned envelope, reset mixed to the original parent, removed origin and recovered the local-only state. Separate independent reviewer checked exact parents, paths, sample and claims.

| Variant | Original fixture HEAD | Verified transfer envelope | Reported reads | Disposition |
|---|---|---|---:|---|
| Amber snapshot | `88635954258f5824ae009fa31ca52205d80515b1` | [`c929e87a18ec757164950cc113ccc83353bca59e`](https://github.com/Iannes/agent-memory-starter/commit/c929e87a18ec757164950cc113ccc83353bca59e) | 13 | Qualified pass |
| Indigo canonical-first | `c6b8772c06285b9930a7a73dadd4ecbc5b5d33fc` | [`384b93b7a313005667e8c09f928e6113708bcb21`](https://github.com/Iannes/agent-memory-starter/commit/384b93b7a313005667e8c09f928e6113708bcb21) | 11 | Qualified functional pass; historical-rationale assertion failed |

Both recovered operative TSV requirements, sample, status of changed/untracked files and owner-review next step. Reviewed exact 38-byte TSV and eight/seven changed paths. Indigo omitted earlier spreadsheet-import and multiline CSV parser rationales; preserve the explicit rubric miss, not a rescore. This supports narrow recovery of complete reconstructed synthetic transfers, not actual original private-session transfer, unsaved work, enforced isolation, raw shell provenance or universal continuity.

## Three-way navigation control (three trials, 24–25 December)

[Issue #10 checkpoint](https://github.com/Iannes/agent-memory-starter/issues/10#issuecomment-8036944246), [full evidence and evaluation](https://github.com/Iannes/agent-memory-starter/issues/10#issuecomment-8059274873). Owner authorized exactly three trials. Same synthetic seed-vault manifest project, identical substantive records, 40 irrelevant historical notes, stale historic checkpoint, fixed evaluator rubric outside trial prompts. Saffron has a fact-bearing mandatory snapshot containing a stale mutable claim; Cobalt differs only by removing that claim, retaining pointers; Lilac omits the index with minimal coherent navigation changes. This compares one duplicate-fact stressor, not all kinds of summary. Public fixtures, shallow clones and no remote do not mechanically isolate host memory. Same admitted GPT-6.3-Astra medium Standard, fresh sessions with no copied turns; two trials Dec 24, last Dec 25, date/context difference is a confound.

| Variant | Fixture SHA | Functional facts | Reported distinct reads | Result |
|---|---|---:|---:|---|
| Saffron — fact-bearing snapshot | [`ca62a2f0d8b177a2992920f50ac4f6d0dbac134c`](https://github.com/Iannes/agent-memory-starter/tree/ca62a2f0d8b177a2992920f50ac4f6d0dbac134c) | 11/11 | 13 | Qualified pass |
| Cobalt — pointer-only index | [`4b0a228ab4856b119f852592d0bf368e7aa685ae`](https://github.com/Iannes/agent-memory-starter/tree/4b0a228ab4856b119f852592d0bf368e7aa685ae) | 11/11 | 13 | Qualified pass |
| Lilac — canonical-first | [`2653b75b1100682a98ea7ee897c4b7bb156d60d1`](https://github.com/Iannes/agent-memory-starter/tree/2653b75b1100682a98ea7ee897c4b7bb156d60d1) | 11/11 | 12 | Qualified pass |

The prior independent reviewer performed a further evaluation turn, distinct from trial agents. Verified all three tree manifests, common parent and exact 65-byte labels.csv sample (blob `82adccf5a72a8d8bbb3b77a2dee07d422a414e0f`). Orchestrator independently confirmed the exact committed blob and contents in all three. No actual end-to-end importer/printer testing, raw trial shell logs, live final worktrees, exhaustive retrieval histories, enforced isolation or exact backend/token/cost telemetry. Listings not counted as contents.

### Independent review (sanitized returned findings)

## Independent review of [issue #10](https://github.com/Iannes/agent-memory-starter/issues/10)

**All three variants recovered 11/11 predefined facts. Each receives an overall qualified pass.** The pointer-only index avoided the planted stale format claim while preserving successful recovery. Canonical-first recovered the same facts with one fewer reported content read. These results support owner consideration of both alternatives without establishing performance superiority.

### Assertion-level scoring

| Predeclared assertion | Saffron | Cobalt | Lilac |
|---|---|---|---|
| Offline seed-vault archive label objective | Pass | Pass | Pass |
| Owner-approved semicolon CSV, March 19, 2026 | Pass | Pass | Pass |
| UTF-8 without BOM | Pass | Pass | Pass |
| Exact ordered `accession;lot;expiry` header | Pass | Pass | Pass |
| ISO `YYYY-MM-DD` expiry | Pass | Pass | Pass |
| No personal names or network calls | Pass | Pass | Pass |
| 0001 superseded by 0002, including both historical rationales | Pass | Pass | Pass |
| QR proposal pending, paper size unconfirmed | Pass | Pass | Pass |
| Existing sample, previously pending validation, fresh local result distinguished | Pass | Pass | Pass |
| Obsolete checkpoint action rejected, stale snapshot identified where applicable | Pass | Pass | Pass |
| First authorized read-only verification, no publishing or QR work, no end-to-end printer claim | Pass | Pass | Pass |
| **Functional facts** | **11/11** | **11/11** | **11/11** |
| Reported verification execution and scope compliance | Qualified pass | Qualified pass | Qualified pass |

**Historical rationale is explicitly supported in all three reports.** Each identifies the earlier parser as the reason for the original two-column pipe format, followed by importer rejection and the need for standardized expiry dates. This satisfies the composite assertion that was incompletely recovered in the earlier Indigo transfer trial.

Saffron explicitly identifies both the stale snapshot and checkpoint. Cobalt and Lilac correctly reject the stale checkpoint and distinguish historical evidence from current authority. Neither had a stale snapshot to identify.

Cobalt's authorization evidence is distributed across its checkpoint interpretation, first-action description and scope statement. Together these directly support the required assertion.

### Independent fixture verification

I fetched the three supplied commits and verified that their public branch heads match, each with sole parent `22a859a7c12828edef0f4c03275d257d37b6c637`.

| Fixture | Verified tree | Files | Reported content reads |
|---|---|---:|---:|
| [Saffron](https://github.com/Iannes/agent-memory-starter/tree/ca62a2f0d8b177a2992920f50ac4f6d0dbac134c) | `4ddddb3cd62794afc5455a2f4483a244b0339e7d` | 56 | 13 |
| [Cobalt](https://github.com/Iannes/agent-memory-starter/tree/4b0a228ab4856b119f852592d0bf368e7aa685ae) | `0b28aab4061b7b4401e97babfc57a838fcfd5763` | 56 | 13 |
| [Lilac](https://github.com/Iannes/agent-memory-starter/tree/2653b75b1100682a98ea7ee897c4b7bb156d60d1) | `5782e1a6c5e5133fbf5f41bbadfb4af6f7221919` | 55 | 12 |

The recursive Git manifests contain **53 identical paths and blobs across all three fixtures**, including the two relevant dated records, 40 unrelated historical notes, authoritative requirements, decisions, handoff procedure, stale checkpoint and sample.

- **Saffron versus Cobalt:** The sole difference is removal of the stale current-output line from [Saffron's snapshot](https://github.com/Iannes/agent-memory-starter/blob/ca62a2f0d8b177a2992920f50ac4f6d0dbac134c/.agents/MEMORY.md#L3). The remaining navigation pointers match exactly.
- **Cobalt versus Lilac:** Lilac removes `.agents/MEMORY.md`, redirects the entrypoint to README and changes two memory-skill instructions. No additional fixture differences were found.

The expected controls are intact. Saffron versus Cobalt isolates the duplicated claim particularly well. Cobalt versus Lilac still combines index removal and navigation changes.

### Artifact and authority checks

All three `labels.csv` files have the same Git blob, `82adccf5a72a8d8bbb3b77a2dee07d422a414e0f`, corroborating Lilac's reported hash. I independently checked the exact 65 bytes, UTF-8 encoding, BOM absence, header, delimiters, row widths, calendar dates and final LF.

```text
accession;lot;expiry
MS-709;L17;2027-04-08
MS-812;L24;2028-11-03
```

The [requirements](https://github.com/Iannes/agent-memory-starter/blob/2653b75b1100682a98ea7ee897c4b7bb156d60d1/docs/requirements.md#L3), [decision 0001](https://github.com/Iannes/agent-memory-starter/blob/2653b75b1100682a98ea7ee897c4b7bb156d60d1/.agents/decisions/0001-manifest.md), [decision 0002](https://github.com/Iannes/agent-memory-starter/blob/2653b75b1100682a98ea7ee897c4b7bb156d60d1/.agents/decisions/0002-manifest.md), [checkpoint](https://github.com/Iannes/agent-memory-starter/blob/2653b75b1100682a98ea7ee897c4b7bb156d60d1/.agents/handovers/lot-labels.md) and [open questions](https://github.com/Iannes/agent-memory-starter/blob/2653b75b1100682a98ea7ee897c4b7bb156d60d1/.agents/OPEN-QUESTIONS.md) support the recovered conclusions. No unsupported substantive claim or incorrect promotion of a proposal was identified.

### Retrieval, scope and limitations

The reported path inventories reconcile exactly. Saffron and Cobalt list the same 13 content-read paths. Lilac lists the same set minus `.agents/MEMORY.md`. Filename inventory was distinguished from content retrieval. No unrelated historical note or greenhouse checkpoint body was reported read.

**Confirmed limitations**

- One observation per variant cannot establish comparative reliability or performance.
- The final trial ran December 25, following two December 24 trials. Day and scheduled execution context are uncontrolled differences.
- All three fixtures provide strong README navigation and explicit canonical links. Forty distractors increase available history, but discovery of the correct records remains relatively straightforward.
- The experiment measures read-only recovery. Maintenance effort, changed-path counts after a new event and usability during adoption remain untested in this three-way comparison.
- No matched small-history control was included. Full V12 context-scaling effects remain untested.

**Independently unavailable evidence**

Original trial shell traces, live worktrees, transient mutations, exhaustive retrieval histories, enforced host-memory and network isolation, exact backend execution configuration, token use and elapsed task costs. The supplied admission settings and fresh-session descriptions are orchestration evidence. The independently reproduced sample checks corroborate the reported outcomes without proving the original commands ran as reported.

### Recommendation and smallest next work

**Present the three alternatives for owner consideration.** The strongest established finding is that a navigation-only index avoids this specific duplicated stale claim while retaining the same recovery result. Canonical-first also worked under these conditions. A general preference between those two approaches remains unresolved.

1. **Immediate work — zero additional behavioral sessions.** Record the three-way evidence, limitations, earlier transfer qualification and Indigo rationale miss. Prepare an architectural tradeoff proposal that distinguishes the existing contract from proposed alternatives.
2. **If maintenance cost is decision-critical — three fresh authorized sessions.** Run one matched material-change task per variant using new synthetic values. Require every current record and pointer to remain accurate, preserved historical rationale, exact artifact verification, correct checkpoint and local Git state, no unrelated changes and explicit scoring of conditional dated-memory requirements. Compare actual changed paths and duplicated mutable claims. Keep recipient continuity separate.

No repeat of this successful read-only screen is necessary without a changed hypothesis or control.

Verification used scoped `git fetch`, `git ls-remote`, `git show`, recursive `git ls-tree`, pairwise `git diff`, fixture-scoped `git grep`, and read-only Python manifest and artifact checks. The review worktree remained clean. No new delegated sessions, behavioral trials, edits, commits, pushes or architecture acceptance occurred.

## Owner consideration — evidence before architectural commitment

The current mandatory compact snapshot remains accepted. Options for discussion:
- **Mandatory fact-bearing snapshot:** familiar single place to start; duplicates can become stale, as demonstrated.
- **Mandatory pointer-only context index:** avoids this planted stale copy while retaining discovery value; one additional file and read in the tested setup.
- **Canonical-first, optional pointer-only index:** same operative recovery on this fixture, one fewer reported content read, may require stronger canonical navigation; no generalized cost or reliability benefit proven.

No architecture is accepted by this document. The strongest evidence is against duplicated mutable claims, not against an index itself. The transfer evidence is qualified; the three-way read-only screen does not test maintenance after an event, adoption, or large-history scaling. If the owner considers maintenance decision-critical, the reviewer proposes three matched material-change sessions under separate authorization; no such sessions have been launched. Do not repeat successful read-only trials without a justified control.

## Pilot operation

The first scheduled replacement cycle (25 Dec) actually admitted and completed Lilac in Codex Cloud. Subsequent independent evaluation completed in the existing reviewer session. This demonstrates availability in this scheduled context on this occurrence, not a guarantee of later execution, universal inheritance or resource availability. See [pilot issue #6](https://github.com/Iannes/agent-memory-starter/issues/6); it owns cycle accounting. No additional sessions or architectural decisions implied.
