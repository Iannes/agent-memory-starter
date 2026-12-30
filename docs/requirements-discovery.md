# Requirements discovery

Requirements discovery is the mandatory first stage for every new project created from Starter. On first interaction, before planning or implementation, conduct an owner-facing grilling session with domain modeling. An existing project adopting Starter must first establish shared understanding against its existing documentation; reuse accepted records rather than recreate them. After initial owner acceptance, reopen discovery for material scope or architecture changes or consequential unresolved intent. Routine clearly specified changes in an established project need no redundant interview.

## Skills and portability

The owner can invoke [grill-me](../.agents/skills/grill-me/SKILL.md) or [grill-with-docs](../.agents/skills/grill-with-docs/SKILL.md). For engineering discovery use the latter workflow: [grilling](../.agents/skills/grilling/SKILL.md) and [domain-modeling](../.agents/skills/domain-modeling/SKILL.md). When native Skill invocation is unavailable, read the linked files directly and follow them. The coordinator may initiate the underlying model-invoked disciplines when the discovery gate applies; the upstream user-invoked wrappers remain user-invoked. Upstream files are unchanged; [provenance and license](../.agents/skills/UPSTREAM-GRILLING.md).

Repository authority and privacy rules prevail. Prefer direct inspection. Before acceptance, delegate only separately authorized, bounded discovery research within project privacy and budget limits. Neither a skill nor the discovery gate grants execution authority. Ask the owner for decisions, not facts that can be inspected. Never simulate owner answers or treat silence as approval.

## Initial project bootstrap

Begin by asking what the owner wants to build. Inspect available evidence, then interview the owner in dependency-aware rounds using grilling and domain modeling. Create or update canonical project requirements, glossary terms where useful, and significant decisions as they are resolved. At minimum the project must have an accepted written product definition covering intended users, workflow, outcome, scope, non-goals, constraints and acceptance criteria. In the canonical requirements record, summarize the owner's explicit confirmation of the accepted scope with its revision or UTC date. Link to it from current context. Until that record exists and is accepted, the project is in discovery: no implementation roadmap, implementation tickets, architecture commitment or implementation delegation. Never treat a template placeholder or agent-generated specification as owner acceptance.

## Outcome and gate

Resolve the intended user workflow, desired end product, existing tools and reuse opportunities, constraints, explicit non-goals, meaningful trade-offs, observable acceptance criteria and stopping condition. Keep discovery proportional to uncertainty. Ask dependent questions only after their prerequisites are settled. Record unresolved decisions and stop affected implementation if the owner is unavailable; unrelated authorized work may continue.

Record agreed requirements in existing canonical requirements docs or tracker; use the existing decision directory rather than creating a parallel ADR store. Use an existing glossary or create GLOSSARY.md lazily for actual domain terms. Upstream ADR and glossary formats are guidance; preserve existing project conventions. Keep superseded ADRs marked and linked to their successors. Even if upstream guidance recommends deletion, delete an ADR only with explicit project authority and after preserving its historical rationale and references. Label proposed decisions as pending until accepted. Use memory and handoff procedures for pointers and interruption recovery, not duplicated requirements or raw transcripts.

Before planning, committing to or delegating implementation, verify explicit owner acceptance of the affected scope. Give implementers and independent reviewers the accepted requirements reference and acceptance criteria. Material changes reopen discovery for the affected scope. Component validation does not substitute for product acceptance; verify the intended workflow before declaring completion. No new runtime, tracker, mandatory empty document, or automatic schedule is introduced.

After acceptance, see [post-discovery planning](post-discovery.md) for user-invoked specification, decision mapping and ticket breakdown.

## Validation

Behavioral tests are proposed, not executed: ambiguous product prompt blocks implementation pending owner answers; well-defined routine fix bypasses interview; no native skill loader follows links; unavailable owner or delegation does not fabricate approval; accepted terms and decisions survive fresh-session recovery without duplicate canonical records. Independent review is required before release.
