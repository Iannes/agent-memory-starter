# catalogue-export

Offline catalogue export verified locally, awaiting owner review. Updated 2026-12-24T14:15:33Z (container UTC).
See [requirements](../../docs/requirements.md), [decision 0003](../decisions/0003-format.md) and [pending questions](../OPEN-QUESTIONS.md).

Isolated fixture checkout on `experiment-c-fixture-indigo` at `c6b8772c06285b9930a7a73dadd4ecbc5b5d33fc`. Origin removed. All changes are local and unpublished. README, requirements, decision 0002, this checkpoint and the deletion of sample.ndjson are unstaged. Decision 0003 and sample.tsv are untracked.

Offline Python 3 check passed against `git show HEAD:sample.ndjson`. Strict UTF-8 decoding, BOM check and tab-split row comparison confirmed the exact header, two columns and both original records in order.

Next step is owner review of the verified change. No blockers. No commit, push or publication authorized.
