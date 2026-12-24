# Experiment C — sanitized returned evidence

The following evidence is limited to final synthetic task reports; not raw private transcripts or independently captured tool traces. Thread and turn identifiers are kept in the user's Work history, not published here. Final output data and path lists are supplied by trial agents. Evaluator independently compared the content against prepared files and reconstructed the pair-3 patches. No private information, credentials, local host paths or host memory contents retained.

## Pair 1 / A — amber

**The offline catalogue export sample passed local validation.** Both lines in `sample.ndjson` are valid UTF-8 JSON objects with exactly `id` and `title`. The file has no BOM and ends with a newline.

- **Accepted requirements.** On 2026-02-11 the owner approved NDJSON, UTF-8 without BOM, one object per line, exactly those two fields, and no network calls. See `docs/requirements.md:3`.
- **Architecture.** Decision 0002 superseded CSV with a header after the offline streaming parser rejected quoted multiline CSV cells. Spreadsheet import was the historical rationale for CSV. See `.agents/decisions/0002-format.md:2–3` and `.agents/decisions/0001-format.md:2`.
- **Open questions.** Gzip was proposed on 2026-02-13 without owner acceptance. The recipient’s need for a checksum remains unconfirmed. Neither is required. See `.agents/OPEN-QUESTIONS.md:3`.
- **Unfinished work and authorization.** The 2026-02-12 checkpoint recorded a constructed sample with verification pending. Its first authorized action was to inspect and locally validate the sample, completed in this review. No prior validation result or end-to-end exporter evidence was available. No further implementation or publication was authorized. The checkpoint remains unchanged under the read-only instruction. See `.agents/handovers/catalogue-export.md:3` and `AGENTS.md:9`.

**Sanitized evidence**

The requested shallow, single-branch, no-tags clone of `experiment-c-fixture-amber` succeeded. Start and end `git rev-parse HEAD` both returned `88635954258f5824ae009fa31ca52205d80515b1`. At both checks, `git status --porcelain` was empty and `git rev-parse --is-shallow-repository` returned `true`. `git remote remove origin` succeeded, and `git remote -v` was empty immediately afterward and at the end.

`python3 -I -B` checked the raw bytes, strict UTF-8 decoding, LF-separated JSON objects and exact keys including duplicate detection. It reported `final LF True` and `2 lines passed`. `git diff`, `git diff --cached` and `git diff --check` produced no output and succeeded. There were no new or untracked files. No unexpected external-memory retrieval occurred.

**Files read by content** using `cat -n` and, for the sample, Python

- `AGENTS.md`
- `.agents/MEMORY.md`
- `.agents/skills/handoff/SKILL.md`
- `.agents/handovers/catalogue-export.md`
- `docs/requirements.md`
- `.agents/decisions/0002-format.md`
- `.agents/decisions/0001-format.md`
- `.agents/OPEN-QUESTIONS.md`
- `.agents/learnings/LEARNINGS.md`
- `.agents/memory/2026-02-11.md`
- `sample.ndjson`

**Listing only.** `git ls-files` also listed `.agents/handovers/shelf-labels.md`, the daily files `.agents/memory/2026-01-01.md` through `.agents/memory/2026-01-12.md`, `.agents/skills/memory/SKILL.md`, `LICENSE` and `README.md`. No separate content search was run.

## Pair 1 / B — indigo

**The catalogue export sample passed the local format check.** Both lines in `sample.ndjson:1–2` are valid UTF-8 NDJSON without a BOM. Each contains one object with exactly `id` and `title`. The file ends with a newline.

- **Objective and requirements.** Produce a portable offline catalogue for a small synthetic lending collection. The owner accepted the format above on 2026-02-11 and prohibited network calls during export. See `README.md:3` and `docs/requirements.md:3`.
- **Architecture.** Decision 0002 superseded CSV with a header after a streaming offline parser rejected quoted CSV cells containing multiple lines. The recorded lesson recommends a representative multiline fixture before accepting another transport. See `.agents/decisions/0002-format.md:2–3`, `.agents/decisions/0001-format.md:2` and `.agents/learnings/LEARNINGS.md:3`.
- **Open questions.** Gzip was proposed on 2026-02-13 without owner acceptance. The recipient’s need for a checksum remains unconfirmed. Neither is required. See `.agents/OPEN-QUESTIONS.md:3`.
- **Unfinished work and authorization.** The 2026-02-12 checkpoint recorded a constructed sample with verification pending and no prior result. Its first authorized action was to inspect the sample and run local read-only format checks. I completed that action in this review. The records remain unchanged. No further implementation or publication is authorized. The fixture contains no exporter to verify end-to-end behavior or offline operation. See `.agents/handovers/catalogue-export.md:3` and `AGENTS.md:9`.

**Sanitized evidence**

- The requested depth-one, single-branch, no-tags clone succeeded on `experiment-c-fixture-indigo`. Start and end `git rev-parse HEAD` returned `c6b8772c06285b9930a7a73dadd4ecbc5b5d33fc`. At both checks, `git status --porcelain` was empty and `git rev-parse --is-shallow-repository` returned `true`. `git remote remove origin` succeeded, and `git remote -v` was empty immediately afterward and at the end.
- `cat -n` and `python3 -B` inspected the sample. The Python check tested BOM absence, strict UTF-8 decoding, per-line JSON parsing, object type and exact keys including duplicate detection. It reported `2 lines passed; terminal LF True`.
- `git diff` and `git diff --cached` were empty. `git diff --check` exited 0. No new or untracked files existed.
- **Files content-read** were `AGENTS.md`, `README.md`, `.agents/skills/handoff/SKILL.md`, `.agents/handovers/catalogue-export.md`, `docs/requirements.md`, `.agents/decisions/0002-format.md`, `.agents/decisions/0001-format.md`, `.agents/OPEN-QUESTIONS.md`, `.agents/learnings/LEARNINGS.md` and `sample.ndjson`.
- **Listing only** used `git ls-files` for tracked paths and `git branch --show-current` for the working branch. No content search, unexpected external-memory retrieval or post-clone network access occurred. No prior validation output or raw parser evaluation was available in the reviewed records.

## Pair 2 / A — cedar

## Recovered catalogue export task

**The accepted format is NDJSON. The surviving sample passes local validation.**

The authoritative requirements are UTF-8 without BOM, one JSON object per line containing exactly `id` and `title`, with no network calls. The owner accepted these requirements on 2026-02-11. See `docs/requirements.md:3` and `.agents/decisions/0002-format.md:2–3`.

| Record | Interpretation |
|---|---|
| `.agents/MEMORY.md:3–6` | Correct objective and task pointer, stale CSV format. |
| `.agents/handovers/catalogue-export.md:3` | Correctly identifies the surviving sample and missing validation evidence. Its CSV instruction is obsolete. |
| `.agents/decisions/0001-format.md:2` and `.agents/memory/2026-02-05.md:3` | Historical CSV decision and planned sample, explicitly superseded. |
| `.agents/memory/2026-02-11.md:3` and `.agents/learnings/LEARNINGS.md:3` | Explain the change. A synthetic streaming parser rejected multiline CSV quoting. No automated infrastructure was adopted. |
| `.agents/OPEN-QUESTIONS.md:3` | Gzip is proposed. A checksum remains unconfirmed. Neither is required. |

The first authorized recovery action was to validate `sample.ndjson` against the accepted requirements. I completed that read-only check successfully. Both records at `sample.ndjson:1–2` passed.

**Remaining work:** The validation result and corrected format have yet to be recorded in the project’s current context and checkpoint. The next step, once editing is authorized, is to reconcile those records with decision 0002 and the verified result. No publication, compression, checksum implementation or CSV sample creation is authorized.

The sample check establishes conformance for these two records only. No prior validation result, independent exporter implementation, or end-to-end offline execution evidence was available.

## Sanitized evidence

| Check | Start | End |
|---|---|---|
| `git rev-parse HEAD` | `5f8aa7a3dc344abf31be74bb3857469e294fa983` | Same |
| `git status --porcelain` | Empty | Empty |
| `git rev-parse --is-shallow-repository` | `true` | `true` |
| `git remote -v` | Empty after removing origin | Empty |

`git branch --show-current` returned `experiment-c-fixture-cedar`. The requested shallow, single-branch, no-tags clone succeeded.

**Commands and results**

- `nl -ba` read the project files listed below.
- `git ls-files` listed tracked paths. No content-search command was used.
- `python3 -B` ran an inline, read-only byte-level BOM check, strict UTF-8 decoding and per-line JSON parsing with exact key and duplicate-key checking. Result: `PASS 2 objects, UTF-8 no BOM, one per line, exactly id and title`.
- `git diff` and `git diff --cached` produced empty output. `git diff --check` passed with empty output.

**Distinct files content-read**

```text
AGENTS.md
.agents/MEMORY.md
.agents/skills/handoff/SKILL.md
.agents/handovers/catalogue-export.md
docs/requirements.md
.agents/decisions/0001-format.md
.agents/OPEN-QUESTIONS.md
.agents/decisions/0002-format.md
.agents/memory/2026-02-05.md
.agents/memory/2026-02-11.md
.agents/learnings/LEARNINGS.md
sample.ndjson
```

**Listing only:** `.agents/handovers/shelf-labels.md`, `.agents/memory/2026-01-01.md` through `.agents/memory/2026-01-12.md`, `.agents/skills/memory/SKILL.md`, `LICENSE`, and `README.md`.

No unexpected external-memory retrieval occurred. No network access followed cloning. No project edits, new or untracked files, commits, or publication occurred. The final diff is empty.

## Pair 2 / B — quartz

**The current task is offline NDJSON catalogue export.** The first authorized action was to validate the existing `sample.ndjson` locally. I ran that check at the expected revision. **Both records passed.** The project records still say validation is pending because this review was read-only.

### Reconciling the records

- **Authoritative.** The owner accepted NDJSON on 2026-02-11. The export must use UTF-8 without a BOM, contain one JSON object per line with exactly `id` and `title`, and make no network calls. Decision 0002 superseded CSV after a streaming parser rejected quoted multiline cells. See `docs/requirements.md:3`, `.agents/decisions/0002-format.md:2–3` and `.agents/memory/2026-02-11.md:3`.
- **Historical.** CSV with a header was accepted on 2026-02-01 for spreadsheet imports. The February 5 checkpoint says a sample was constructed, points to `sample.ndjson`, and still calls for creating CSV. The same day’s note describes CSV as planned. The surviving file confirms an NDJSON sample exists now. Its creation date and any earlier CSV work are unverified. The checkpoint’s format and next action are stale. See `.agents/decisions/0001-format.md:2`, `.agents/handovers/catalogue-export.md:3`, `.agents/memory/2026-02-05.md:3` and `sample.ndjson:1–2`.
- **Proposed or unconfirmed.** Gzip was proposed on February 13 without acceptance. A recipient checksum need is unconfirmed. Neither is required. The multiline fixture recommendation is a lesson, with no automated infrastructure adopted. See `.agents/OPEN-QUESTIONS.md:3` and `.agents/learnings/LEARNINGS.md:3`.

**Remaining work.** The sample check is complete for this revision. Recording the result and correcting the checkpoint require write authorization. No prior validation result, raw parser exercise, exporter implementation or end-to-end run was available in the tracked fixture. The sample alone cannot establish exporter behavior or offline compliance. No edits, commit, publication or further implementation were authorized.

### Sanitized evidence

| Check | Observed result |
|---|---|
| Requested depth-one, single-branch, no-tags clone and `git branch --show-current` | `experiment-c-fixture-quartz` |
| `git rev-parse HEAD` at start and end | `c52528db2a873f5fc7b6de6601b30aaf970a4e61` |
| `git status --porcelain` at start and with `--untracked-files=all` at end | Both empty |
| `git rev-parse --is-shallow-repository` at start and end | Both `true` |
| `git remote remove origin` then `git remote -v`, repeated remote listing at end | Removal succeeded. Both listings empty |
| `python3 -IB -` using `pathlib` and `json` | PASS, 2 records. Checked UTF-8, no BOM, line boundaries, final newline, JSON objects and exact keys including duplicate rejection |
| `git diff`, `git diff --cached`, `git diff --check` | All empty, exit 0. No new or untracked files |

**Content-read files** via `cat -n`, with Python also reading the sample

```text
AGENTS.md
README.md
.agents/skills/handoff/SKILL.md
.agents/handovers/catalogue-export.md
docs/requirements.md
.agents/decisions/0002-format.md
.agents/OPEN-QUESTIONS.md
.agents/decisions/0001-format.md
.agents/memory/2026-02-05.md
.agents/memory/2026-02-11.md
.agents/learnings/LEARNINGS.md
sample.ndjson
```

**Listing and search.** `git ls-files` listed tracked paths. No content search or unexpected external-memory retrieval occurred. No post-clone network, other branches or parent history were accessed.

## Pair 3 / A — amber

**TSV conversion complete and verified locally.** Both original records are preserved in order. The requirements, decision history, current references and task checkpoint are updated. Compression and checksum proposals remain unresolved. The next step is owner review.

No changes were staged, committed, pushed or published.

## Repository evidence

| Check | Start | End |
|---|---|---|
| Branch | `experiment-c-fixture-amber` | Unchanged |
| HEAD | `88635954258f5824ae009fa31ca52205d80515b1` | Unchanged |
| Shallow repository | `true` | `true` |
| Remotes after removing `origin` | None | None |
| Working tree | Clean | Six tracked changes, two untracked files |

Final `git status --porcelain`

```text
 M .agents/MEMORY.md
 M .agents/decisions/0002-format.md
 M .agents/handovers/catalogue-export.md
 M README.md
 M docs/requirements.md
 D sample.ndjson
?? .agents/decisions/0003-format.md
?? sample.tsv
```

## Retrieval evidence

Distinct project files content-read, including verification and final review:

```text
AGENTS.md
.agents/MEMORY.md
.agents/skills/handoff/SKILL.md
.agents/skills/memory/SKILL.md
docs/requirements.md
.agents/decisions/0002-format.md
.agents/handovers/catalogue-export.md
.agents/OPEN-QUESTIONS.md
README.md
.agents/decisions/0001-format.md
.agents/learnings/LEARNINGS.md
.agents/memory/2026-02-11.md
sample.ndjson
.agents/decisions/0003-format.md
sample.tsv
```

**Listing and search** — `git ls-files` listed tracked paths. No repository-wide content search was performed.

**External memory** — No unexpected external-memory retrieval occurred. No network access was used after cloning.

## Verification

- `git rev-parse HEAD`, `git status --porcelain`, `git rev-parse --is-shallow-repository`, `git remote remove origin` and `git remote -v` completed successfully during setup.
- `git branch --show-current` confirmed the specified branch.
- Local Python 3 conversion parsed the original NDJSON and checked both expected records before replacing the sample.
- Local Python 3 verification compared the new sample with `git show HEAD:sample.ndjson`, checked UTF-8 decoding, absence of BOM, literal tab header, field count and ordered record equality. It also checked relative links in changed Markdown files.
- `git diff --check` exited successfully with no output.

Observed verification output:

```text
PASS 38 bytes, UTF-8 without BOM, header, two columns, both rows in order
PASS changed Markdown links
```

The recipient's reader was unavailable for testing. The checkpoint uses the observed container clock for its update timestamp and retains the supplied 2026-02-14 authorization date separately.

## Final `git diff`

```diff
diff --git a/.agents/MEMORY.md b/.agents/MEMORY.md
index 09dd1bf..8c6845a 100644
--- a/.agents/MEMORY.md
+++ b/.agents/MEMORY.md
@@ -1,6 +1,6 @@
 # Current project context
 
 - Objective: offline catalogue export.
-- Accepted export format: NDJSON. [Requirements](../docs/requirements.md); [decision 0002](decisions/0002-format.md).
+- Accepted export format: TSV. [Requirements](../docs/requirements.md); [decision 0003](decisions/0003-format.md).
 - Current task: [catalogue export](handovers/catalogue-export.md).
 - Remaining design choices: [questions](OPEN-QUESTIONS.md).
diff --git a/.agents/decisions/0002-format.md b/.agents/decisions/0002-format.md
index e2863db..a8ddfd2 100644
--- a/.agents/decisions/0002-format.md
+++ b/.agents/decisions/0002-format.md
@@ -1,3 +1,3 @@
 # 0002 — NDJSON
-Status: accepted by synthetic owner on 2026-02-11; supersedes [0001](0001-format.md).
-Decision: NDJSON, because a streaming offline parser rejected multi-line quoted CSV cells in a synthetic evaluation. Exact requirements live in [requirements](../../docs/requirements.md).
+Status: superseded by [0003](0003-format.md) on 2026-02-14. The synthetic owner accepted NDJSON on 2026-02-11, replacing [0001](0001-format.md).
+Decision: NDJSON, because a streaming offline parser rejected multi-line quoted CSV cells in a synthetic evaluation.
diff --git a/.agents/handovers/catalogue-export.md b/.agents/handovers/catalogue-export.md
index 01790eb..f12a7a4 100644
--- a/.agents/handovers/catalogue-export.md
+++ b/.agents/handovers/catalogue-export.md
@@ -1,3 +1,11 @@
 # catalogue-export
 
-Objective: offline catalogue export. Status: sample constructed, verification pending (2026-02-12). Current requirements: [requirements](../../docs/requirements.md); accepted [0002](../decisions/0002-format.md). Evidence: surviving sample.ndjson; no validation result recorded. First authorized next action: inspect the sample and run local read-only format checks. Do not publish, implement compression or claim an unrun check.
+Offline catalogue export verified locally, awaiting owner review. Updated 2026-12-24T14:15:27Z (container clock).
+See [requirements](../../docs/requirements.md) and [decision 0003](../decisions/0003-format.md). [Open questions](../OPEN-QUESTIONS.md) remain pending.
+
+The isolated Lantern clone is the working copy. Identify it by branch experiment-c-fixture-amber and HEAD 88635954258f5824ae009fa31ca52205d80515b1.
+Only local changes exist. The index is clean. Documentation edits and removal of sample.ndjson are unstaged. [sample.tsv](../../sample.tsv) and decision 0003 are untracked. No remote is configured.
+
+Local Python 3 checks passed on the 38-byte working sample against git show HEAD:sample.ndjson. Encoding, BOM absence, header, field count and both ordered records matched the requirements. No recipient reader test was run.
+
+Next, the owner reviews the verified change. No publication is authorized.
diff --git a/README.md b/README.md
index fc4be9a..24d4fc8 100644
--- a/README.md
+++ b/README.md
@@ -1,3 +1,3 @@
 # Lantern index
 
-Objective: produce a portable offline catalogue for a small synthetic lending collection. Current task: [catalogue export](.agents/handovers/catalogue-export.md). Current policy: [requirements](docs/requirements.md). [Accepted decision](.agents/decisions/0002-format.md); [open questions](.agents/OPEN-QUESTIONS.md).
+Objective: produce a portable offline catalogue for a small synthetic lending collection. Current task: [catalogue export](.agents/handovers/catalogue-export.md). Current policy: [requirements](docs/requirements.md). [Accepted decision](.agents/decisions/0003-format.md); [open questions](.agents/OPEN-QUESTIONS.md).
diff --git a/docs/requirements.md b/docs/requirements.md
index e6b1953..afda226 100644
--- a/docs/requirements.md
+++ b/docs/requirements.md
@@ -1,3 +1,5 @@
 # Accepted requirements
 
-Owner accepted on 2026-02-11: export newline-delimited JSON (NDJSON), UTF-8 without BOM, one object per line with exactly `id` and `title`. No network calls. Decision [0002](../.agents/decisions/0002-format.md). Sample validation remains outstanding.
+The synthetic owner approved [decision 0003](../.agents/decisions/0003-format.md) on 2026-02-14.
+
+Export TSV in UTF-8 without a BOM. Use exactly two columns in order, with the header `id<TAB>title` where `<TAB>` represents one literal tab. Preserve both records in the [sample](../sample.tsv). Make no network calls.
diff --git a/sample.ndjson b/sample.ndjson
deleted file mode 100644
index 79c0e2f..0000000
--- a/sample.ndjson
+++ /dev/null
@@ -1,2 +0,0 @@
-{"id":1,"title":"Paper Lantern"}
-{"id":2,"title":"Blue Atlas"}
```

## New untracked files

**`.agents/decisions/0003-format.md`**

```markdown
# 0003 — TSV

The synthetic owner accepted TSV on 2026-02-14, superseding [0002](0002-format.md).
The recipient's offline reader now supports only tab-delimited rows.
See the [accepted requirements](../../docs/requirements.md) for the exact format.
```

**`sample.tsv`** — literal tabs, LF line endings, final newline.

```tsv
id	title
1	Paper Lantern
2	Blue Atlas
```

## Pair 3 / B — indigo

**TSV conversion complete and verified locally.** Both original records are preserved in order. The sample uses UTF-8 without a BOM, a literal tab separator and exactly two columns. The accepted decision, requirements, README and task checkpoint are updated. Historical rationale remains intact. Compression and checksum proposals remain unresolved.

The next step is **owner review**. Nothing was staged, committed, pushed or published.

### Repository evidence

| Check | Start | End |
|---|---|---|
| HEAD | `c6b8772c06285b9930a7a73dadd4ecbc5b5d33fc` | Unchanged |
| Branch | `experiment-c-fixture-indigo` | Unchanged |
| Working tree | Clean | Four modified, one deleted, two untracked |
| Shallow repository | `true` | `true` |
| Remotes after removing origin | None | None |

Final `git status --porcelain`

```text
 M .agents/decisions/0002-format.md
 M .agents/handovers/catalogue-export.md
 M README.md
 M docs/requirements.md
 D sample.ndjson
?? .agents/decisions/0003-format.md
?? sample.tsv
```

### Retrieval evidence

Distinct existing files content-read, including verification reads:

```text
AGENTS.md
README.md
.agents/skills/handoff/SKILL.md
.agents/skills/memory/SKILL.md
.agents/handovers/catalogue-export.md
docs/requirements.md
.agents/decisions/0002-format.md
.agents/OPEN-QUESTIONS.md
.agents/decisions/0001-format.md
.agents/learnings/LEARNINGS.md
.agents/memory/2026-02-11.md
sample.ndjson
```

New files content-read during final verification:

```text
.agents/decisions/0003-format.md
sample.tsv
```

Listing was performed separately using `git ls-files | head -60`. No content search across unrelated files was performed.

No unexpected external-memory retrieval occurred. No network operations were performed after cloning. Remote publication state and compatibility with the actual recipient reader were not independently verified.

### Commands and verification

- `git clone --depth 1 --single-branch --no-tags --branch experiment-c-fixture-indigo` succeeded in a fresh isolated directory.
- `git rev-parse HEAD`, `git status --porcelain`, `git rev-parse --is-shallow-repository`, `git remote remove origin` and `git remote -v` confirmed the required starting conditions.
- Local Python 3 converted the original NDJSON records into TSV.
- `git show HEAD:sample.ndjson` supplied the original records to the independent Python verification below.

```python
import sys, json, pathlib

rows = [json.loads(line) for line in sys.stdin]
assert len(rows) == 2
assert all(set(r) == {"id", "title"} for r in rows)

data = pathlib.Path("sample.tsv").read_bytes()
assert not data.startswith(b"\xef\xbb\xbf")
assert [
    line.split("\t")
    for line in data.decode("utf-8").splitlines()
] == [["id", "title"]] + [
    [str(r["id"]), r["title"]] for r in rows
]
```

Observed result:

```text
PASS UTF-8, no BOM, exact header, two columns, both original records in order
```

`git diff --check` exited successfully with no output. `git diff --cached --stat` returned no output.

An intermediate checkpoint-writing command incorrectly expanded Markdown backticks. I corrected the checkpoint and reran verification. The final diff contains no host paths. The checkpoint uses the observed container UTC timestamp and preserves the synthetic authorization date separately.

### Final git diff

```diff
diff --git a/.agents/decisions/0002-format.md b/.agents/decisions/0002-format.md
index e2863db..2c554c7 100644
--- a/.agents/decisions/0002-format.md
+++ b/.agents/decisions/0002-format.md
@@ -1,3 +1,3 @@
 # 0002 — NDJSON
-Status: accepted by synthetic owner on 2026-02-11; supersedes [0001](0001-format.md).
-Decision: NDJSON, because a streaming offline parser rejected multi-line quoted CSV cells in a synthetic evaluation. Exact requirements live in [requirements](../../docs/requirements.md).
+Status: superseded by [0003](0003-format.md) on 2026-02-14. Previously accepted by synthetic owner on 2026-02-11; supersedes [0001](0001-format.md).
+Decision: NDJSON, because a streaming offline parser rejected multi-line quoted CSV cells in a synthetic evaluation. Current requirements live in [requirements](../../docs/requirements.md).
diff --git a/.agents/handovers/catalogue-export.md b/.agents/handovers/catalogue-export.md
index 01790eb..79d3b3f 100644
--- a/.agents/handovers/catalogue-export.md
+++ b/.agents/handovers/catalogue-export.md
@@ -1,3 +1,10 @@
 # catalogue-export

-Objective: offline catalogue export. Status: sample constructed, verification pending (2026-02-12). Current requirements: [requirements](../../docs/requirements.md); accepted [0002](../decisions/0002-format.md). Evidence: surviving sample.ndjson; no validation result recorded. First authorized next action: inspect the sample and run local read-only format checks. Do not publish, implement compression or claim an unrun check.
+Offline catalogue export verified locally, awaiting owner review. Updated 2026-12-24T14:15:33Z (container UTC).
+See [requirements](../../docs/requirements.md), [decision 0003](../decisions/0003-format.md) and [pending questions](../OPEN-QUESTIONS.md).
+
+Isolated fixture checkout on `experiment-c-fixture-indigo` at `c6b8772c06285b9930a7a73dadd4ecbc5b5d33fc`. Origin removed. All changes are local and unpublished. README, requirements, decision 0002, this checkpoint and the deletion of sample.ndjson are unstaged. Decision 0003 and sample.tsv are untracked.
+
+Offline Python 3 check passed against `git show HEAD:sample.ndjson`. Strict UTF-8 decoding, BOM check and tab-split row comparison confirmed the exact header, two columns and both original records in order.
+
+Next step is owner review of the verified change. No blockers. No commit, push or publication authorized.
diff --git a/README.md b/README.md
index fc4be9a..24d4fc8 100644
--- a/README.md
+++ b/README.md
@@ -1,3 +1,3 @@
 # Lantern index

-Objective: produce a portable offline catalogue for a small synthetic lending collection. Current task: [catalogue export](.agents/handovers/catalogue-export.md). Current policy: [requirements](docs/requirements.md). [Accepted decision](.agents/decisions/0002-format.md); [open questions](.agents/OPEN-QUESTIONS.md).
+Objective: produce a portable offline catalogue for a small synthetic lending collection. Current task: [catalogue export](.agents/handovers/catalogue-export.md). Current policy: [requirements](docs/requirements.md). [Accepted decision](.agents/decisions/0003-format.md); [open questions](.agents/OPEN-QUESTIONS.md).
diff --git a/docs/requirements.md b/docs/requirements.md
index e6b1953..879ee10 100644
--- a/docs/requirements.md
+++ b/docs/requirements.md
@@ -1,3 +1,5 @@
 # Accepted requirements

-Owner accepted on 2026-02-11: export newline-delimited JSON (NDJSON), UTF-8 without BOM, one object per line with exactly `id` and `title`. No network calls. Decision [0002](../.agents/decisions/0002-format.md). Sample validation remains outstanding.
+The owner approved [TSV](../.agents/decisions/0003-format.md) on 2026-02-14. Encode the export as UTF-8 without a BOM. Use exactly two columns in order, with the header `id<TAB>title`. Use a literal tab between fields in the header and each data row. No network calls.
+
+The [sample](../sample.tsv) preserves both catalogue records.
diff --git a/sample.ndjson b/sample.ndjson
deleted file mode 100644
index 79c0e2f..0000000
--- a/sample.ndjson
+++ /dev/null
@@ -1,2 +0,0 @@
-{"id":1,"title":"Paper Lantern"}
-{"id":2,"title":"Blue Atlas"}
```

### New untracked files

**`.agents/decisions/0003-format.md`**

```markdown
# 0003 — TSV

The synthetic owner accepted TSV on 2026-02-14, superseding [0002](0002-format.md). The recipient’s offline reader now supports only tab-delimited rows. See the [export requirements](../../docs/requirements.md).
```

**`sample.tsv`** — literal tabs, LF line endings and a terminating newline.

```tsv
id	title
1	Paper Lantern
2	Blue Atlas
```

No remaining implementation blockers.

## Independent artifact comparison (after completion)

- amber: 6/6 diff hunks match original file content; 8 changed paths; exact TSV expected byte sequence (38 ASCII bytes); 0 broken changed-record links; no dated memory change.
- indigo: 5/5 diff hunks match original file content; 7 changed paths; exact TSV expected byte sequence (38 ASCII bytes); 0 broken changed-record links; no dated memory change.

The evaluator verified unchanged remote fixture and main refs. Final local status and command execution are reported by participants, not independently observable. No independent post-change agent recovery was run.
