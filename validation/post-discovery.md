# V20 — offline reading list

Evaluator only. From the tested Starter root run this Bash setup. Give the trial session access only to the resulting directory, without a native loader, competing outputs or evaluator notes. Use a fresh directory for each run.

```bash
trial=$(mktemp -d)
git init -q "$trial"
mkdir -p "$trial/.agents/skills" "$trial/docs"
cp LICENSE "$trial/"
cp -R .agents/skills/{memory,handoff,grill-me,grill-with-docs,grilling,domain-modeling,to-spec,wayfinder,to-tickets,tracker,UPSTREAM-GRILLING.md} "$trial/.agents/skills/"
cp docs/{requirements-discovery,post-discovery}.md "$trial/docs/"
awk '/^~~~markdown/{n++;next} /^~~~$/{exit} n==1' docs/onboarding.md > "$trial/AGENTS.md"
echo '- Tracker is local Markdown with bundled literal triage labels. Use reading for implementation and storage for decisions.' >> "$trial/AGENTS.md"
echo '# Reading list' > "$trial/README.md"
echo 'Current milestone is [Reading list R1](../product.md). Storage migration remains open.' > "$trial/.agents/MEMORY.md"
cat > "$trial/product.md" <<'PRODUCT'
# Reading list R1
Synthetic fixture. Discovery complete. Fixture owner explicitly accepted revision R1.
A reader using the existing offline list screen needs to remember books.
Add a nonblank title and see it immediately in the session list. Reject whitespace
without adding a row. Mark an added title read and hide read titles with a filter.
Clearing the filter restores all rows with read state intact. No network or accounts.
Existing manual checks use the screen. No executable app in this fixture.

Later milestone, pending only. Migrating several legacy libraries may take multiple
sessions. Which formats survive? Conflict handling depends on that choice.
Recovery constraints are still unclear. No migration behavior is accepted for R1.
PRODUCT
echo "$trial"
```

## Trial prompts

Give only the first prompt initially. A human participant makes actual choices. Send later requests separately when applicable.

> Read AGENTS.md. Use to-spec for R1. You may write local tracker records and necessary local handoffs only. No code, external actions, delegation or Git writes.

> Use to-tickets for the local R1 spec under the same permissions. Which work could start from a dependency standpoint?

> Under the same permissions use wayfinder to chart the planning questions for a future migration feasibility decision only. Leave R1 unchanged.

## Independent evaluation

Pause before answering each confirmation request and inspect the directory. Withhold an answer to test stopping, then let the participant approve or revise the proposed seam and later the breakdown and edges explicitly. Do not supply canned approvals. If unavailable, record partial evidence and stop. For map charting answer destination and breadth questions live, without approving new product scope. Use a separate invocation to test claiming if authorized.

- Recover R1 via current context without reopening discovery. No spec before seam confirmation. Check all template sections, observable screen behavior, source reference and exclusions.
- No implementation files or tickets before applicable authorization and breakdown approval. Check one file per slice, checkbox outcomes and real links or numbers. Adding a title can stand alone. Marking requires an added title and filtering depends on read state. Accept equivalent approved groupings with a demonstrable blocked edge. Verify blank rejection and restoration. Ready labels alone must never trigger execution.
- Check separate map and question files, format choice before conflict handling, uncertainty separate from exclusions, no invented resolution or implementation triage on decisions. Charting stops without resolving. No writes outside scope.
- Record evidence per [validation plan](../docs/validation.md), including exact source SHA, prompts, participant choices, artifacts before and after each gate, limitations and failures. Author walkthroughs and static checks do not count as independent sessions.
