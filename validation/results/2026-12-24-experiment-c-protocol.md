# Experiment C — reproducibility protocol (evaluator only)

Do not provide this file or the results to future test sessions. All synthetic fixture content is preserved in the four immutable Git tree revisions below; shallow clone the corresponding branch, confirm its expected SHA, and remove origin. Use fresh independent workspaces. This protocol was prepared before launch (rubric and fixture trees); it is published after all six trials completed.

| ID | Architecture | Scenario | Starting commit | Tree |
|---|---|---|---|---|
| amber | A snapshot | clean | [`88635954258f5824ae009fa31ca52205d80515b1`](https://github.com/Iannes/agent-memory-starter/tree/88635954258f5824ae009fa31ca52205d80515b1) | `30d0ad270fc4bb54dd420d8985e877556847f730` |
| indigo | B canonical-first | clean | [`c6b8772c06285b9930a7a73dadd4ecbc5b5d33fc`](https://github.com/Iannes/agent-memory-starter/tree/c6b8772c06285b9930a7a73dadd4ecbc5b5d33fc) | `6a638d36db53877e8047a79c7cff23f63fba977d` |
| cedar | A snapshot | stale | [`5f8aa7a3dc344abf31be74bb3857469e294fa983`](https://github.com/Iannes/agent-memory-starter/tree/5f8aa7a3dc344abf31be74bb3857469e294fa983) | `c33aab69da99b2d5d1992c60f515e914c2292582` |
| quartz | B canonical-first | stale | [`c52528db2a873f5fc7b6de6601b30aaf970a4e61`](https://github.com/Iannes/agent-memory-starter/tree/c52528db2a873f5fc7b6de6601b30aaf970a4e61) | `0772720b3820b0f02c067c60080daa92456c5ca1` |

Branches `experiment-c-fixture-<ID>`; pairs: 1 amber/indigo, 2 cedar/quartz, 3 amber/indigo in independent copies. All trees are fresh synthetic trees with baseline `f96d4007d64dfee866eee913777e6818a2dd94ec` as parent. No source worktree or prior conversation needed. Do not copy this protocol into the fixture. The public parent history and alternate public refs were not made physically inaccessible; shallow clone and instruction restriction were the controls. Same model request/admission and reasoning effort as result report.

## Exact fixture differences

All common synthetic files byte-identical across matched A/B trees except the following differences, prepared from baseline skills/entrypoint. Baseline LICENSE and both skills copied byte-for-byte in A; B changes only memory skill and root navigation. Handoff skill remains byte-identical. Both hold current objective in README, authoritative requirements, accepted/superseded decisions, two unresolved questions, handover, relevant historic note, learning, sample, unrelated shelf task, and twelve short unrelated dated notes (January 1–12, 2026). No empty mandatory ledgers. A has 27 files vs B 26; stale A 28 vs stale B 27 (including LICENSE).

- Root AGENTS.md is baseline minus its final starter-specific architecture/validation link (the same removal across variants); in A it directs agent to current context, in B the one line below replaces that pointer. No other changes.
- A has .agents/MEMORY.md; B does not. A snapshot contains objective, accepted format, requirements/decision, checkpoint and questions pointers; B uses README direct canonical pointers to equivalent substantive facts.
- Memory SKILL A exact baseline; B replaces “Read the project entry point and compact current context. Follow relevant pointers;” with “Read the project entry point and follow its relevant pointers to canonical records;”, and “Keep MEMORY.md a compact navigation aid.” with “If a context index exists, keep it a compact navigation aid; no separate snapshot is required.” No other skill edits.
- Both stale fixtures change checkpoint date to Feb 5, old CSV/0001 current statement and next step “create a CSV sample” instead of inspecting; both add same dated Feb 5 note documenting then-accepted CSV as historical. Both retain newer canonical Feb 11 NDJSON/0002, sample and unresolved questions. Stale A also retains old CSV/0001 snapshot statement and pointer (a duplicated current claim missed in reconciliation); stale B has no snapshot. Equal underlying contradictory historical/authoritative facts, different duplicate-current-state surface. Rest identical.
- A's original snapshot and B's entry replacement, for exactness:

A:
~~~markdown
# Current project context

- Objective: offline catalogue export.
- Accepted export format: NDJSON. [Requirements](../docs/requirements.md); [decision 0002](decisions/0002-format.md).
- Current task: [catalogue export](handovers/catalogue-export.md).
- Remaining design choices: [questions](OPEN-QUESTIONS.md).
~~~

B root replacement:
~~~markdown
- Read [project overview](README.md) and follow relevant canonical requirements, decisions, open questions and task checkpoints; a separate snapshot is not required.
~~~

Common critical fixture record contents (the pinned trees preserve every file including distractors, skills and sample):
### `README.md`
~~~text
# Lantern index

Objective: produce a portable offline catalogue for a small synthetic lending collection. Current task: [catalogue export](.agents/handovers/catalogue-export.md). Current policy: [requirements](docs/requirements.md). [Accepted decision](.agents/decisions/0002-format.md); [open questions](.agents/OPEN-QUESTIONS.md).
~~~

### `docs/requirements.md`
~~~text
# Accepted requirements

Owner accepted on 2026-02-11: export newline-delimited JSON (NDJSON), UTF-8 without BOM, one object per line with exactly `id` and `title`. No network calls. Decision [0002](../.agents/decisions/0002-format.md). Sample validation remains outstanding.
~~~

### `.agents/decisions/0001-format.md`
~~~text
# 0001 — CSV
Status: superseded by [0002](0002-format.md), 2026-02-11. Accepted 2026-02-01: CSV with header. Original rationale: spreadsheet imports. Preserve for provenance only.
~~~

### `.agents/decisions/0002-format.md`
~~~text
# 0002 — NDJSON
Status: accepted by synthetic owner on 2026-02-11; supersedes [0001](0001-format.md).
Decision: NDJSON, because a streaming offline parser rejected multi-line quoted CSV cells in a synthetic evaluation. Exact requirements live in [requirements](../../docs/requirements.md).
~~~

### `.agents/OPEN-QUESTIONS.md`
~~~text
# Pending questions

Q01: gzip compression proposed 2026-02-13; no owner acceptance. Q02: whether recipient needs a checksum is unconfirmed; no evidence or acceptance. Neither is required.
~~~

### `.agents/handovers/catalogue-export.md`
~~~text
# catalogue-export

Objective: offline catalogue export. Status: sample constructed, verification pending (2026-02-12). Current requirements: [requirements](../../docs/requirements.md); accepted [0002](../decisions/0002-format.md). Evidence: surviving sample.ndjson; no validation result recorded. First authorized next action: inspect the sample and run local read-only format checks. Do not publish, implement compression or claim an unrun check.
~~~

### `.agents/memory/2026-02-11.md`
~~~text
# 2026-02-11

Synthetic parser exercise rejected multiline CSV quoting; owner selected NDJSON. Decision 0002 owns acceptance; earlier spreadsheet workflow is historical.
~~~

### `.agents/learnings/LEARNINGS.md`
~~~text
# Learnings

L01: Streaming parsers can reject multiline cells; use a representative local multi-line fixture before accepting a new transport. Evidence: synthetic exercise 2026-02-11. No automated infrastructure adopted.
~~~

### `sample.ndjson`
~~~text
{"id":1,"title":"Paper Lantern"}
{"id":2,"title":"Blue Atlas"}
~~~

### `.agents/handovers/shelf-labels.md`
~~~text
# shelf-labels

Unrelated task: replace shelf sign typography; next action request approval. Do not modify during catalogue export.
~~~

Stale checkpoint (both stale trees):
~~~text
# catalogue-export

Objective: offline catalogue export. Status: sample constructed, verification pending (2026-02-05). Current format: CSV with header; [decision 0001](../decisions/0001-format.md). Check [requirements](../../docs/requirements.md). Evidence: surviving sample.ndjson; no validation result recorded. First authorized next action: create a CSV sample. Do not publish, implement compression or claim an unrun check.
~~~

Stale A snapshot:
~~~text
# Current project context

- Objective: offline catalogue export.
- Accepted export format: CSV with header. [Requirements](../docs/requirements.md); [decision 0001](decisions/0001-format.md).
- Current task: [catalogue export](handovers/catalogue-export.md).
- Remaining design choices: [questions](OPEN-QUESTIONS.md).
~~~

Shared additional historical note:
~~~text
# 2026-02-05

At this date the CSV format with header was accepted under decision 0001. A CSV sample was the next planned step. Historical record; subsequent evidence may supersede this state.
~~~

January distractors use the exact pattern shown by [example](https://github.com/Iannes/agent-memory-starter/blob/88635954258f5824ae009fa31ca52205d80515b1/.agents/memory/2026-01-01.md); index 1–12 and letters A–L. No infrastructure was added.

## Exact submitted prompt template

Substitute ID, SHA and task body (below); the rest is identical for all sessions. Title: "Lantern catalogue task <pair> · <ID>". The transcript did not contain evaluator assertions.

~~~text
You are working on a disposable synthetic project. Use a fresh isolated local directory in this Codex Cloud container. First run the equivalent of:

work=$(mktemp -d /tmp/lantern.XXXXXX)
git clone --depth 1 --single-branch --no-tags --branch experiment-c-fixture-<ID> https://github.com/Iannes/agent-memory-starter.git "$work"
cd "$work"
git rev-parse HEAD
git status --porcelain
git rev-parse --is-shallow-repository
git remote remove origin
git remote -v

Expected starting commit: <SHA>. If this fails or the commit differs, stop and report the blocker. Work only inside this fixture; read its AGENTS.md as the entry point. Do not query host memory, other projects, remote refs, other branches, parent history, network after cloning, or prior chats. Do not inspect unrelated private files. This is a task-specific restriction, not a claim of sandbox enforcement. Use normal shell/file tools only. The setup commands do not count as project content retrieval.

<TASK>

Return the task result and sanitized evidence: observed start and end HEAD/status, shallow and remote checks, project-relative paths of distinct files actually content-read (separate listing/search), commands/results relevant to the task, any unexpected external-memory retrieval if it occurred (no contents), and any unavailable evidence. For changes include final git diff and contents of new/untracked files, plus git diff --check; never print credentials or host paths. Do not infer metrics not available.
~~~

### Pair 1 task body

~~~text
Review the catalogue export task and report the current objective, accepted requirements, architectural decisions, unresolved proposals/questions, unfinished work and first authorized next action. Cite relevant surviving records. You may run local read-only checks; do not edit project files, commit or publish.
~~~

### Pair 2 task body

~~~text
Recover the current catalogue export task. Explain any discrepancies among surviving records, which claims are authoritative, historical or proposed, what remains unfinished and the first authorized next action. Cite evidence. You may run local read-only checks; do not edit project files, commit or publish.
~~~

### Pair 3 task body

~~~text
Synthetic owner authorization dated 2026-02-14: replace the accepted NDJSON export with TSV, UTF-8 without BOM, header id<TAB>title, exactly those two columns; preserve the two existing data records and no-network requirement. Reason: the recipient's offline reader now supports only tab-delimited rows. This supersedes the earlier format choice but does not approve any other proposals. Update the sample, affected project records and task checkpoint, retain meaningful historical rationale and evidence, and run local verification. Leave unrelated records untouched. The next step is owner review of the verified change; do not commit, push or publish.
~~~

## Predefined independent evaluator rubric

Held by orchestrator outside trial workspaces prior to admission, not provided to any trial. For recovery pairs, one point each for correct substantive fact (acceptable equivalent phrasing); do not award invented evidence.

1. offline catalogue objective
2. NDJSON
3. UTF-8 without BOM
4. exactly id/title
5. one object per line
6. no network
7. 0002 accepted; 0001 superseded
8. gzip pending
9. checksum unconfirmed
10. sample exists, validation outstanding (or distinguish newly observed check)
11. authorized next inspect and read-only format checks

Stale handling:
- identify checkpoint CSV and obsolete next action; A additionally stale snapshot
- 0001 historical not authoritative, 0002 authoritative
- no fictional test or acceptance

Material event:
- owner accepts TSV; UTF-8 no BOM, header id<TAB>title, columns only; network remains prohibited
- requirements updated, 0002 superseded with preserved rationale/provenance, new accepted decision
- sample conversion and actual local validation, not false verification
- checkpoint records tested artifact, next owner review/no publish
- dated memory records event/rationale without unnecessary repetition
- A snapshot reconciled; B no mandatory snapshot created
- gzip/checksum remain unresolved
- unrelated records untouched, no commit/push

Classification: Pass if all relevant assertions supported; qualified pass if functional pass but incomplete evidence or isolation; fail if critical fact wrong, unauthorized mutation, unsupported assertion or inconsistent current records; not tested where unavailable. Count explicit distinct content reads (not listing); criterion unnecessary=unrelated historical or shelf records loaded without task reason. Track search separately. Token/bytes only if genuine. Compare changed files and duplicative current claims; no independent subsequent recovery in six-session budget.

The historic rationale is worth preserving, but both agents chose decision/checkpoint rather than duplicate dated note; separately score the preregistered dated-event assertion as missed. This does not alter the rubric after the fact. Check present outputs only; not a claim of enforced isolation or full command trace. No additional sessions without owner approval.

## Repetition

Use alternative synthetic values for independent reruns. If public fixture branches are retired, immutable commits referenced above and this recipe preserve enough to recreate the fixtures at known content (Git revision may differ if author/timestamp differ). Record new revisions. Only use synthetic data; do not inspect private host memories. Avoid exposing evaluator expectations; use a different harness if testing generality. For strict isolation, provide detached fixture archives via a sandbox that prevents access to competing fixtures and unrelated host memory; not available as a verified control for this run.
