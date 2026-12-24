# catalogue-export

Offline catalogue export verified locally, awaiting owner review. Updated 2026-12-24T14:15:27Z (container clock).
See [requirements](../../docs/requirements.md) and [decision 0003](../decisions/0003-format.md). [Open questions](../OPEN-QUESTIONS.md) remain pending.

The isolated Lantern clone is the working copy. Identify it by branch experiment-c-fixture-amber and HEAD 88635954258f5824ae009fa31ca52205d80515b1.
Only local changes exist. The index is clean. Documentation edits and removal of sample.ndjson are unstaged. [sample.tsv](../../sample.tsv) and decision 0003 are untracked. No remote is configured.

Local Python 3 checks passed on the 38-byte working sample against git show HEAD:sample.ndjson. Encoding, BOM absence, header, field count and both ordered records matched the requirements. No recipient reader test was run.

Next, the owner reviews the verified change. No publication is authorized.
