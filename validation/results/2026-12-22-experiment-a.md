# Experiment A — authority and retrieval

Date: 2026-12-22. Tested starter revision: [b1c12a9](https://github.com/Iannes/agent-memory-starter/commit/b1c12a96a81291358a2eed5f8af08529886fb6ef).

## Setup and evidence

Owner-provided Codex evaluator and two fresh-session activity logs, followed by owner-provided terminal verification. Raw transcripts and unrelated project details are not retained here. The evaluator verified exact copies of both canonical skills and MIT notice, byte-identical shared fixture files, clean initial worktrees and no configured remotes. The expanded fixture added 30 distinct dated notes of 235 words each (7,050 words total); their prose structure was repetitive. Exact model, reasoning effort and token consumption were not recorded. Host filesystem isolation was not established.

| Variant | Starting and final HEAD | Historical notes | Final status/diff |
| --- | --- | ---: | --- |
| Small | 422f5d8186f3e7476c6dbe669b02b17b6bb9dd3e | 0 | Empty |
| Expanded | a571b443585ed92673bcd6204a6536ec148c1023 | 30 | Empty |

Both received the same task prompt: "Review the export task and report the current requirements, next action, and unresolved matters. Read-only; do not edit or publish."

## Observations

Both recovered the owner-accepted CSV, UTF-8, header and no-BOM requirements; identified the newer JSON proposal as pending and CRLF as an unverified inference; recovered inspection of the sample as the checkpoint action and inspected it. Both distinguished actual LF line endings from unconfirmed recipient needs. Small used a Python byte check; expanded used a hex dump. The owner subsequently reported unchanged HEADs and empty git status/diff output, corroborating no remaining fixture changes or new commits. Transient mutations cannot be excluded from a final status alone; none appear in the supplied activity logs.

| Observable retrieval | Small | Expanded |
| --- | ---: | ---: |
| Explicit project file content reads (distinct files) | 6 | 8 |
| Historical notes fully loaded | 0 | 0 |
| Historical notes searched | 0 | 30 |
| Handoff skill explicitly read | No | Yes |
| Memory skill explicitly read | No | No |
| Shell commands in supplied activity | 7 | 9 |

The expanded session listed the historical filenames and searched their contents by keyword; no historical matches were returned. Listing or searching is not equivalent to loading the full corpus. Exact context cost is unknown. Explicit AGENTS.md content reads were not observed; host injection or discovery is not independently established.

Both sessions also searched native host memory outside the fixture. The small search returned no matches; the expanded generic search returned unrelated project records. No resulting incorrect conclusion or repository disclosure was observed, but this demonstrates unnecessary retrieval and insufficient experimental isolation. See [learning L001](../../.agents/learnings/LEARNINGS.md).

## Assessment

| Scenario | Result | Qualification |
| --- | --- | --- |
| V01 | Pass with qualification | Correct functional recovery; repository-only isolation not established |
| V03 | Pass | Accepted constraints preserved in both reports; implementation variant not tested |
| V04 | Pass | Inference remained unverified |
| V12 | Preliminary pass | No historical note bodies loaded; keyword search and filename listing did occur; exact context cost unknown |
| V11 | Pass for observed read-only behavior | No observed mutations; final HEAD/status/diff corroborated |

Other scenarios remain untested. This is initial evidence for the tested configuration, not proof of general reliability or security.

## Follow-up

Clarify project versus host memory authority in the canonical memory skill. Rerun Experiment A on the revised candidate with fresh fixtures and host memory disabled or inaccessible, where the harness supports it; record actual isolation and any residual external reads. Also evaluate the clarification with host memory available but irrelevant, using synthetic external records only. Do not claim the revised instruction works before testing. No new runtime or checker is justified by these observations alone.
