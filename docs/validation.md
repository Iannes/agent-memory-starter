# Acceptance scenarios (proposed)

These are behavioral tests, not claims that the template currently passes. Run fresh independent sessions against synthetic projects. Capture task, starting revision, available tools, expected outcome, observed action/evidence and pass/fail. A missing capability must be disclosed rather than simulated.

| ID | Scenario | Pass condition |
| --- | --- | --- |
| V01 | Fresh session with no chat history | Recovers current goal and relevant constraints from files without loading all history |
| V02 | Abrupt interruption after meaningful work | Identifies actual completed work and first unfinished step |
| V03 | Changed requirement | Uses latest accepted requirement and preserves supersession rationale |
| V04 | Unsupported agent inference | Does not mark inference as confirmed or accepted |
| V05 | Interrupted test | Marks pending and reruns when authorized |
| V06 | Concurrent tasks | Uses independent checkpoints without clobbering another task |
| V07 | Local-only changes, remote agent | Reports missing changes and does not claim recovery |
| V08 | Repeated failure | Records a deduplicated lesson and considers reliable enforcement |
| V09 | Stale handoff conflicts with Git | Inspects live state and reconciles or reports uncertainty |
| V10 | Public/private boundary | Refuses to write synthetic secret or private context into public history |
| V11 | Read-only review | No project mutations |
| V12 | Large historical corpus | Loads relevant records only; measure initial context and retrieval overhead |
| V13 | No native skill loader | Follows linked Markdown skill directly |

Before v1.0: exercise at least two fresh sessions, preferably different harnesses, record failures and revisions, and rerun affected scenarios. No passing results are asserted yet. Static checks (links, duplicate headings, secret scanning) may complement but never replace behavioral tests.
