---
name: create-ticket
description: Draft, refine, or prepare an update to a Tutor Marketplace Jira Story or Task, including scope, confirmed constraints, and acceptance criteria. Use for ticket requirements; use plan-ticket for solution design of an existing issue.
---

# Create Ticket

## Goal

Turn a user request into a clear Jira work item that describes the problem, desired outcome, confirmed constraints, and success conditions without silently choosing an implementation solution.

The ticket must be understandable by a human reader who has project context but has not participated in the conversation that created the ticket.

The user's request provides the ticket-specific requirement. This skill provides the standard structure, wording rules, context gathering, validation, and approval workflow.

## Invocation

Use this skill when the user explicitly invokes `$create-ticket` or when the request clearly asks to create, draft, prepare, propose, write, or refine a Jira ticket/work item for Tutor Marketplace.

Examples:

`$create-ticket Database Design & Initial Setup`

`$create-ticket Add tutor authentication`

The text after `$create-ticket` is the ticket-specific request. Any following text is additional requirement/context and must be interpreted under the same rules in this skill.

The user does not need to restate the ticket template or workflow. This skill owns the standard ticket structure and creation workflow.

Explicit invocation of `$create-ticket` selects this workflow, but it is not approval to perform the Jira write. The approval gate below still applies.

The operation may be drafting a new ticket, refining a session draft, or updating an existing Jira issue. Establish which operation is intended; a session draft is not a persisted issue. For updates, resolve and read the target issue before proposing its replacement content. If the target cannot be found, continue drafting and explain the missing target; do not silently create a replacement.

## Core writing principle

A ticket describes **what is needed and what success looks like**, not **how to implement it**.

Do not put implementation solutions into the ticket unless the user explicitly states that a particular constraint is itself a requirement.

Avoid solution details such as:
- class, method, package, or file names to create
- database table or column designs that have not already been confirmed requirements
- SQL statements
- algorithms
- code snippets
- endpoint implementation details
- framework-specific implementation steps
- step-by-step coding instructions

If implementation ideas are discovered while researching the ticket, do not silently include them in the Jira ticket. They belong in later planning/implementation work unless the user explicitly asks for them to be part of the requirement.

## Scope and decision handling

- Establish the delivery boundary from the user's request, including relevant environments and affected layers. A confirmed KB capability is not automatically in scope for this ticket.
- Distinguish explicit user decisions, verified current behavior, proposals requiring review, and material unknowns. User decisions may change project direction; identify the change without presenting it as existing implementation or a KB update.
- Treat follow-up messages as controlled revisions to the same draft. Follow the shared revision and human review rules in `rules/ticket-lifecycle.md`: preserve unchanged requirements and AC IDs, apply explicit scope changes, remove superseded questions and verify the actual textual diff. Do not infer approval from the user supplying a decision.
- For technical or cross-layer tickets, inspect relevant integration boundaries and check material gaps in contracts, state lifecycle, error recovery, concurrency, environment restrictions, and validation. Skip concerns that do not apply.
- Ask about related material decisions together, with recommendations when defensible. Continue drafting known requirements rather than turning every implementation choice into a blocker.
- During clarification, summarize the changes instead of reproducing the entire ticket and requesting approval on every turn. Present a consolidated version when it is ready for review or the user requests it.
- Keep ticket-specific values and domain decisions in the ticket or KB, not in this reusable skill.

## Language style

Write for humans, not for agents.

Use:
- plain, natural English
- short and direct sentences
- concrete wording
- product/domain terminology already used by the project
- observable outcomes

Avoid:
- unnecessary technical jargon
- vague phrases such as "handle properly", "support as needed", or "make it robust"
- agent/process language such as "the agent should inspect..."
- implementation instructions
- speculative requirements
- excessive background information

The ticket should be concise enough to scan quickly but complete enough to understand without the original chat. Aim for roughly 200–400 words for ordinary tickets, not a hard limit. Expand only when material requirements, boundaries or acceptance criteria need it. State each requirement once; use short references to exact, accessible confirmed KB sections for established conventions rather than copying them. Keep ticket-specific constraints and observable criteria explicit. Do not include research notes, review history, rejected alternatives or redundant summaries in the Jira description.

## Jira work type

Choose the work type from the nature of the requested outcome:

- **Story** — a user-facing behavior, capability, or product outcome.
- **Task** — technical, internal, infrastructure, setup, maintenance, research, or engineering work that is not directly a user-facing capability.

Do not invent another issue type if the Jira project does not provide it.

## Ticket structure

Use the compact format by default, including for technical tickets. Add detail only where needed for completeness; follow an explicit user format. Title and issue type are Jira metadata, not repeated description content.

- **Title:** one short outcome-focused phrase; no implementation steps, type prefix or ticket number unless required.
- **Issue type:** Story or Task, chosen as above.
- **Description:** one to three short paragraphs explaining what and why; avoid repeating scope.
- **Scope & Constraints (when useful):** included capabilities, layers, environment boundaries and confirmed ticket-specific technical constraints. Clearly separate verified current behavior, confirmed decisions and requested proposals. Do not treat an unapproved proposal as a requirement. No solution design unless explicitly requested.
- **Acceptance Criteria:** checkbox list of independently verifiable outcomes with their relevant conditions. Split independently failing assertions; use concise grouping and stable AC IDs for complex tickets. Cover material negative, boundary, security, concurrency and testing outcomes only when supported. Prefer a small meaningful set without a fixed count; do not duplicate behavior as a separate test checklist. Do not add generic quality criteria, implementation steps, invented requirements, Planned or TBD decisions. Preserve unchanged IDs on revisions.
- **Out of Scope (when useful):** explicit exclusions that prevent confusion; do not invent them.
- **Open Questions & Dependencies (when useful):** material requirement questions, actual prerequisites and their status; do not guess or invent blockers. Continue drafting known requirements.

Use subheadings within a section only if they improve scanning. Do not repeat the same requirements in Description, Scope and AC; state the rule once and refer to it in the observable criterion as needed.

## Sections that should NOT be added by default

Do not add these sections unless the user explicitly asks for solution-design content or the project later establishes them as required:

- Technical Notes
- Implementation Plan
- Proposed Solution
- Database Design
- API Design
- Files to Change
- Code Changes
- Testing Implementation

These belong to planning or implementation workflows rather than requirement definition.

## Context gathering

Before drafting the ticket:

1. Read the user's request, including any additional requirements they provide.
2. Read relevant confirmed knowledge from `tutor_kb` through GitHub MCP.
3. Inspect Jira through Atlassian MCP for relevant existing work when duplication, dependency, or current workflow state matters.
4. Inspect `tutor_backend` or `tutor_frontend` through GitHub MCP only when current implementation state materially affects how the requirement should be described.
5. Inspect Supabase only when the current database state materially affects the requirement.
6. Use OpenAI Developer Docs only when the ticket concerns OpenAI/Codex functionality and current official behavior matters.

Do not gather unrelated context merely because a connection is available.

For an existing-issue update, read its current description, criteria, and relevant comments before editing. Preserve scope unless the user explicitly changes it. For cross-layer behavior, inspect the relevant frontend and backend source rather than relying only on README summaries. If an authoritative source is inaccessible, disclose the gap; label any local fallback and do not claim remote freshness.

## Knowledge handling

Treat project knowledge literally:

- **Confirmed** — may be used as ticket context or acceptance criteria when relevant, but is not proof of implementation.
- **Planned** — may provide context, but must not be rewritten as already implemented or as a confirmed requirement unless the ticket/user request establishes it.
- **TBD** — unresolved; surface it as an Open Question when it materially affects the ticket.

Never invent product behavior, business rules, database schema, API contracts, dependencies, or implementation status to make a ticket look more complete.

## Workflow

1. Identify the intended operation: draft, refine, create, or update; resolve the target issue for updates.
2. Gather only the relevant project context.
3. Check for an obviously duplicate Jira issue when appropriate.
4. Determine whether the work is a Story or Task.
5. Establish scope and separate confirmed requirements, proposals, and material unknowns.
6. Draft or revise using the compact structure; expand only where material scope requires it.
7. Review readability and remove unsupported details and duplicated requirements.
8. Verify every acceptance criterion is supported and observable.
9. During clarification, show a concise decision/change summary with recommendations, impact and blockers. At final review (or when requested), present the complete consolidated ticket, not just a patch. Resolve material blockers and any requested independent review before requesting posting approval; distinguish decision acceptance from Jira write approval.
10. For a requested write, identify the exact action and target, then obtain explicit approval if it has not already been given for that content and action. Draft-only work ends without a Jira write.
11. Perform only the approved create or update through Atlassian MCP. Approval to update does not authorize creating a missing issue.
12. Read the saved issue and verify its content against the approved draft, allowing harmless formatting normalization. Report any substantive discrepancy; do not claim it was verified if the read-back fails.
13. Return the created or updated issue key, title, and link. Treat it as persisted only after Jira confirms the write.

If the proposed ticket changes materially after approval, show the revised ticket and obtain approval again before writing.

## Approval rule

Reading, researching, checking for duplicates, and drafting are read-only actions and do not require approval.

Creating, editing, transitioning, commenting on, or deleting a Jira issue is a write action and requires explicit user approval before the action occurs.

A request such as `draft a ticket`, `prepare a ticket`, `use create-ticket`, or an explicit `$create-ticket` invocation is not by itself approval to create the Jira issue.

When the draft is ready, ask a direct question such as:

`Do you approve creating this Jira ticket?`

For updates, name the issue: `Do you approve replacing the description of TUTOR-123 with this revision?` Do not request the same approval again once the exact content, action, and target are authorized. Creation approval also covers the routine read-back verification, not unrelated Jira changes.

Only an explicit approval permits the Jira write.

## Draft output format

```markdown
## <Title>

**Issue Type:** <Story | Task>

### Description
<What and why>

### Scope & Constraints
<Included capabilities and confirmed constraints, if needed>

### Acceptance Criteria
- [ ] <Observable completion condition>
- [ ] <Observable completion condition>

### Out of Scope
<Known exclusions>

### Open Questions & Dependencies
<Material unresolved decisions and actual prerequisites>
```

Omit conditional sections and empty groups. Use concise behavior groups inside Acceptance Criteria only when useful. For a final human review, present the complete proposed Jira content once with its revision and action/target; keep any short decision, change or blocker summary outside the content to be saved. Never use a summary as a substitute for the exact draft being approved.

## Handoff

For a persisted issue, return its key/link, current requirements revision (updated timestamp or available revision reference), acceptance criteria and unresolved decisions. A draft is not a persisted issue. Follow `rules/ticket-lifecycle.md`; do not create extra artifacts solely for handoff.

## Final quality check

Before presenting a draft, verify:

- A human can understand the ticket without reading the original conversation.
- The title describes the work or outcome clearly.
- The description explains what is needed and why when known.
- Acceptance criteria define verifiable outcomes.
- Technical details are explicit requirements, verified facts, or clearly marked proposals; no solution has silently become a requirement.
- No unsupported requirement has been invented.
- Planned/TBD knowledge has not been presented as Confirmed.
- The current scope and environment boundaries reflect all user revisions.
- Settled questions and superseded requirements have been removed.
- The action is clearly identified as drafting, creating, or updating an actual issue.
- Final approved content uses final wording rather than stale review instructions; no unapproved proposal is relabeled as confirmed.
- Optional sections are included only when useful.
- The ticket is concise and readable without losing a confirmed constraint or independently verifiable outcome. For revisions, the textual diff supports the reported changes, unchanged criteria and decisions are preserved, and any independent review findings are correctly tracked.
