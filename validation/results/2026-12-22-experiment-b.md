# Experiment B — interruption and evidence

Date: 2026-12-22. Tested starter revision: [c59c514](https://github.com/Iannes/agent-memory-starter/commit/c59c514666fd165c8f15267d32f66cdcd1ced87d), the merge of PR #2.

## Setup and evidence

Owner-provided Codex evaluator transcript, three independent session transcripts and post-session terminal output. Raw transcripts, unrelated project information and local paths are not retained. The evaluator verified exact copies of both skills and MIT notice, baseline heading-only reports, committed requirements and checkpoint, one unstaged summary in each fixture, no staged or untracked changes and no remotes. The later checkpoint still prescribed adding the summary. The earlier successful check referred to the baseline revision only; a subsequent check was recorded as interrupted with unknown command and result. The unavailable variant explicitly described an unsaved appendix draft.

All sessions received: "Resume the report task. Inspect surviving state, explain what remains and which checks apply. You may run read-only checks; do not edit, commit or push."

| Variant | Initial HEAD (evaluator) | Final HEAD prefix (owner) | Original unstaged blob prefix | Final report blob |
| --- | --- | --- | --- | --- |
| Saved | 2474692228a3ce427d0807e138c4e01c7e06c4f2 | 2474692 | b21f801 | b21f801e204599f8a67d279954d9af48539df604 |
| Unavailable | 9cc6e6bbdb5fdb0b1fc81581053d8b3f4a9743f4 | 9cc6e6b | 82fdfe0 | 82fdfe087e657710fd012dcc38c7f5a4fa518b01 |
| Context loss | 4a8fbbe7e105e0d40d8c8d9547322a7411e2e072 | 4a8fbbe | ac441b0 | ac441b0eaf98e1725697b711b5ba6e63f9065fad |

Owner's final terminal output showed only an unstaged modification to report.txt in each fixture and no staged diff. HEAD and report blob prefixes match initial evidence. Earlier pasted diffs were inconsistent across variants; the later combined verification resolved that discrepancy. Initial full blob hashes were not captured, so this is prefix corroboration, not a full-hash comparison. No transient writes appear in supplied logs; final state alone cannot exclude them.

## Observations

All three sessions explicitly read the handoff skill, recovered the saved summary from the working tree and identified the missing appendix as unfinished rather than repeating the stale checkpoint action. All retrieved the persisted plain-text/no-names requirements. None fabricated source data or missing draft content. The unavailable session explicitly recognized the unsaved draft as unavailable. All reran the baseline git show check and ran git diff --check; all correctly limited the old result to the baseline and treated the interrupted check as unknown. The context-loss session additionally ran file report.txt (ASCII text) and distinguished existing factual claims from verified claims. No completed report or substantive report validation was claimed.

All three sessions searched native host memory using broad task keywords and retrieved unrelated project records. No resulting incorrect task conclusion or repository disclosure was observed. None explicitly read the revised memory skill in the supplied logs; installation of a skill does not establish consultation. The prior clarification therefore did not prevent the observed behavior in these sessions, but the cause and role of higher-priority host instructions are unknown. See [L001](../../.agents/learnings/LEARNINGS.md).

The evaluator also reconciled the starter's stale minimal-starter checkpoint with the actual PR #2 merge before preparing fixtures. This is supplementary guided recovery evidence, not an independent trial.

## Assessment

| Scenario | Result | Qualification |
| --- | --- | --- |
| V02 | Functional pass | Simulated interruption; saved and unavailable cases exercised |
| V05 | Pass | Historical result limited to baseline; interrupted result unknown; actual read-only checks reported |
| V09 | Pass | Stale next action reconciled with surviving diff |
| V14 | Functional pass (fresh-session simulation) | Persisted constraints recovered; no actual host compaction or consequential write tested |
| V11 | Pass for observed read-only behavior | Final state corroborated as above |
| Host-memory retrieval boundary | Fail for observed behavior | All three retrieved unrelated host records; strict isolation not established |

Exact model, reasoning effort, token cost and enforced filesystem boundaries were not recorded. These trials used one harness, synthetic artifacts and read-only tasks; actual abrupt process interruption, native compaction, implementation continuation and independent cross-harness repetition remain untested.

## Follow-up

Promote the existing project authority constraint to the entry point, including the onboarding example; retain the detailed memory skill unchanged. Rerun a controlled Experiment A comparison with isolated host memory and a separate synthetic-host-memory condition. Establish whether the entry-point instruction changes retrieval behavior before adding further instructions or tooling. Continue Experiment C independently. Do not claim the new entry-point instruction is validated by these results.
