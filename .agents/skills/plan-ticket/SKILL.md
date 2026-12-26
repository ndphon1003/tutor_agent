---
name: plan-ticket
description: Create an implementation plan for an existing Tutor Marketplace Jira ticket by researching relevant project context. Use this skill when the user asks to plan, analyze, break down, or prepare implementation for a Jira ticket. It may be invoked explicitly with $plan-ticket followed by a Jira issue key.
---

# Plan Ticket

## Goal

Turn an existing Jira ticket into a clear, actionable implementation plan based on the current Tutor Marketplace knowledge base, source code, database state, and relevant project context.

This skill focuses on **how the approved requirement can be implemented**. It does not change the requirement, implement the solution, or silently resolve product decisions that remain TBD.

The final plan must be understandable by a developer who will implement the ticket without needing the conversation that produced the plan. Write for a human reviewer first: aim for roughly 400–800 words for an ordinary plan, not a hard limit. Expand only for material design details, invariants, contracts, risks and verification. Use a focused appendix in the same plan for necessary complex details. Never omit safeguards or validation to meet a length target.

## Invocation

Use this skill when the user explicitly invokes `$plan-ticket` or clearly asks to plan, analyze, break down, or prepare implementation for an existing Tutor Marketplace Jira ticket.

Example:

`$plan-ticket TUTOR-123`

The Jira issue key identifies the ticket to plan. Additional text supplied by the user is additional planning context, but it must not override confirmed project knowledge unless the user is explicitly making a project decision.

Explicit invocation selects this workflow but is not approval to write anything to Jira.

A conversation draft does not satisfy this skill's existing-ticket prerequisite. Resolve and read the target Jira issue before describing a plan as grounded in that issue. If the user is actually asking to create or refine requirements, explain the mismatch briefly and use the create-ticket workflow instead. If they want a plan for an existing issue that cannot be resolved, request its key or URL and continue only independent read-only research; do not invent, create, or modify an issue to supply the missing target.

## Core planning principle

`create-ticket` defines **WHAT + WHY + SUCCESS CONDITIONS**.

`plan-ticket` defines **HOW the confirmed requirement can be implemented**.

Planning may include technical details when they are supported by the current project state, such as:
- affected modules or repositories
- expected files or components to change
- backend/frontend/database responsibilities
- API or data-flow changes
- migrations when relevant
- dependencies and sequencing
- validation and testing approach

Do not invent business rules, API contracts, database schema, or product decisions merely to make the plan complete.

## Solution-design standard — concrete design, not code

The output is a **technical solution / solution design** for a developer to review before implementation, NOT source code, an implementation patch, or a coding tutorial.

Make the design concrete enough to evaluate and implement without prematurely coding it:
- **Database tickets:** name proposed entities/tables; describe essential fields and conceptual types, PK/FK relationships, cardinalities, uniqueness and integrity rules, lifecycle states, important indexes, data ownership, and migration boundaries at a conceptual level. Include a Mermaid ERD when meaningful.
- **Backend tickets:** specify proposed responsibilities of modules/components, API operations and conceptual request/response data, authorization, state transitions, failure handling, consistency/transaction rules, and integration boundaries.
- **Frontend tickets:** specify screens/components, user states, validation behavior, API interactions, and error/empty/loading flows.
- **Infrastructure tickets:** specify topology, component responsibilities, configuration concerns, security, deployment/migration approach, and operational checks.
- **All tickets:** explain recommended design choices, why they fit the confirmed requirements, relevant tradeoffs, implementation phases at a high level, and how acceptance criteria will be validated.

**Do not generate implementation code** in the plan: no SQL DDL/DML, Java/TypeScript snippets, shell commands, executable test scripts, method bodies, or line-by-line pseudocode. Avoid test-class names and exact migration filenames unless an existing convention makes them materially useful. A small conceptual field/type table, API contract summary, or component responsibility table is welcome; it is design documentation, not code.

**Distinguish evidence and proposals:** label `Existing (verified)`, `Proposed design (requires review)`, and `TBD / blocked`. Propose reasonable technical defaults with rationale without pretending they are confirmed. Never invent or silently approve business rules, security decisions, or product behavior.

**Decisions:** Reserve open decisions for material unknowns. For each give feasible options, a recommendation if defensible, and which part of the design it changes. Do not replace a solution with a checklist of things to decide. On explicit user acceptance, record the exact decision and update every affected section; remove superseded alternatives from the final design. Keep unspecified implementation details, data-specific mappings, evidence gaps and separate authorizations open. Follow the shared decision and revision rules in `rules/ticket-lifecycle.md`.

**Diagrams:** diagrams must represent the proposed system, entity relationships, runtime processing, or component interactions. Do not diagram the project-management workflow of inspecting, approving, coding, and documenting.

**Quality bar:** a generic sequence such as "define schema → implement migration → test" is insufficient; a code-heavy specification with SQL and test commands is also incorrect. The deliverable is a **specific architecture/design proposal**, with enough detail to discuss correctness and tradeoffs before writing code.

## Context gathering

Before producing the plan:

1. Read the Jira ticket through Atlassian MCP, including its description, acceptance criteria, current status, revision/updated timestamp and relevant existing comments. Read linked Confluence reviewed designs when material.
2. Read relevant confirmed knowledge from `tutor_kb` through GitHub MCP.
3. Inspect `tutor_backend` when backend behavior or current implementation matters.
4. Inspect `tutor_frontend` when frontend behavior or current implementation matters.
5. Inspect Supabase when the current database state materially affects the plan.
6. Inspect related Jira work when dependencies, duplication, or sequencing matters.
7. Use OpenAI Developer Docs only when the ticket concerns OpenAI/Codex functionality and current official behavior matters.

Gather only context relevant to the ticket. Do not inspect unrelated systems merely because they are available.

Inspect the actual file tree and relevant implementation files, not just high-level READMEs. Record relevant source/KB refs when available and identify material KB impact (owning pages, related pages, ADR if applicable, or no durable change). Record the exact inspected paths and avoid guessing that a file exists. For proposed new paths, label them explicitly as new. If an essential source is inaccessible, identify that gap in the plan rather than pretending it was verified.

## Engineering design gate

Read `rules/engineering.md` and the relevant `tutor_kb/standards/backend-conventions.md`, `frontend-conventions.md`, `database-conventions.md` and `testing.md` during context gathering. Apply the relevant MUST/SHOULD/MAY rules to the proposed solution. Make material component responsibilities, dependency direction, business invariants, security, errors, transaction/concurrency, compatibility and performance explicit as applicable. Justify material abstraction/design-pattern choices against simpler alternatives. Identify relevant rule IDs for proposed deviations, their rationale/impact and necessary approval. Do not treat a plan as permission to waive a MUST rule or introduce tooling, dependencies or unrelated refactors. Include applicable configured quality checks in Validation without implementation code.

## Knowledge handling

Treat project knowledge literally:

- **Confirmed** — accepted requirement/design; verify implementation separately.
- **Planned** — may be considered as intended direction, but do not describe it as already implemented.
- **TBD** — unresolved and must not be silently decided.

If a TBD or missing decision materially affects implementation, list it under **Open Decisions**.

Do not modify the Jira requirement to fit the current code. If the ticket conflicts with confirmed project knowledge, clearly identify the conflict in the plan.

## Required plan structure

Use the six-section format below, omitting conditional content where irrelevant. Keep the Jira issue and exact requirement revision as the requirements source; do not rewrite the ticket or duplicate the same design in multiple sections. Reference precise accessible KB sections instead of copying confirmed general conventions; keep ticket-specific contracts and safeguards explicit. Use compact tables, short paragraphs and grouped AC references. Omit internal research notes and review transcripts from the final Jira plan.

### 1. Overview
Brief outcome and scope, exact Jira revision, relevant verified source/KB references, assumptions and material evidence gaps. Distinguish verified, proposed and TBD; no unsupported claims.

### 2. Technical Solution
Concrete recommended architecture/design before execution phases. Include relevant entities, conceptual types, PK/FK/cardinalities, constraints, lifecycle, indexes, migration boundaries, API contracts, authorization, failure handling, consistency/transactions, screens and component responsibilities as appropriate. Explain material rationale and tradeoffs. No implementation code. Include explicit safeguards, negative and boundary behavior required by the ticket; do not rely on the Validation section alone to supply the design.

### 3. Implementation Approach
Combine affected areas, component/artifact impact, actual dependencies and ordered high-level phases. Identify verified existing paths and clearly label proposed new paths; include affected KB pages and ADR impact when relevant. No exhaustive file checklist, coding instructions, unrelated refactoring or invented prerequisites.

### 4. Validation
Trace each applicable requirement, acceptance criterion and explicitly required safeguard to both the corresponding technical solution and observable validation scenario/expected outcome. Group related criteria and use stable AC IDs or exact references when helpful, preserving full coverage. Include material negative, boundary, security, data/migration, concurrency, integration, manual and environment-specific checks as applicable. Do not invent criteria, executable scripts or evidence. A criterion appearing in a validation table alone does not prove the design covers it. Keep review of the design distinct from verification of implemented behavior.

### 5. Decisions & Risks
Show confirmed decisions and only material open choices, their options, recommendation and design impact. Include blockers, evidence limitations and risks needing human attention. Do not ask again about settled decisions or treat unverified facts as confirmed. Distinguish product decisions, design choices and implementation details.

### 6. Diagrams & Technical Appendix (conditional)
Include a Mermaid ERD for meaningful relational schema work, and flowchart and/or sequence diagram when runtime/data processing or component interactions benefit from them. Choose the minimum set that communicates distinct information; do not duplicate the same behavior in two diagrams. Show key actors, invariants, branches, failure paths and interaction ordering; use actual or explicitly proposed components, conceptual labels, and mark unresolved behavior TBD. Do not diagram project-management steps or invent interfaces. Check diagrams against the design, contracts and validation, especially field types, visibility, authorization, state transitions, transaction/lock ordering and error handling. Keep Mermaid fenced source in Jira (preformatted code if fences are unsupported); do not assume native rendering or silently discard diagrams. Put necessary detailed tables here only when they improve readability; they remain part of the approved plan.

## Controlled revision and review

Follow the shared revision, decision, independent-review and human-gate rules in `rules/ticket-lifecycle.md`.

- Recover the exact baseline and applicable review feedback; do not regenerate the solution from memory. Apply targeted corrections or explicitly authorized scope changes and keep unrelated design details, contracts, constraints, diagrams and validation unchanged.
- For revisions, compare the actual before/after text, account for deletions and changes, and recheck resolved findings and affected requirements. Do not assert no regression without evidence. If the baseline is unavailable, disclose the blocker; do not invent its contents.
- Check cross-section consistency: requirements/decisions, schema/ERD, API contracts, UI behavior, runtime flows, sequence diagrams and validation must agree on invariants, types, state, visibility, security, ordering and errors.
- Preserve finding IDs, severity and meaning; map each correction to the changed section and criterion. Mark addressed items pending independent review until the reviewer confirms them. Do not claim your own self-check is an independent approval.
- During clarification/revision, show a short summary of changes, recommendations, risks and remaining decisions instead of repeatedly printing the entire plan. At requested review and final approval, show the complete standalone revised plan with necessary appendix, not only changed sections.

## Actions this skill must NOT perform during planning

Generating the implementation plan is read-only work.

Do not, as part of planning:
- modify source code
- create or edit files
- commit or push Git changes
- create, edit, transition, or otherwise modify Jira issues
- post the Jira comment before approval
- execute database mutations or migrations
- modify the knowledge base or configuration

If the user later asks to perform one of these actions, follow the repository's write-action approval rules.

## Jira comment workflow

1. Present the complete final plan and identify its revision and target Jira issue. A concise review summary can precede it but cannot substitute for it.
2. Surface material decision blockers and outstanding requested independent review findings. If independent review is requested or required, address blocking findings and obtain the relevant review outcome before requesting posting approval. Do not require independent review for every small ticket.
3. Ask directly for explicit user approval of the exact plan and posting action: e.g. "Do you approve posting revision N of this solution design as a comment on TUTOR-123?"
4. Only after explicit approval, post the complete approved solution through Atlassian MCP. Keep relevant diagrams and appendices; omit internal research notes and approval/review conversation. Do not regenerate or shorten approved content when posting.
5. Read the saved comment and compare with the approved content (allow harmless formatting normalization). Report comment ID/link, revision and any discrepancy or verification limitation.

Invocation, confirmation of a decision, ticket approval or independent review approval is not permission to post. If content changes materially after approval, present the revised plan and obtain renewed approval. Approval of posting does not authorize implementation.

## Draft output format

Use the six-section structure above, with title, ticket key, requirement revision and plan revision at the top. Omit empty optional sections. Keep intermediate review/change summaries separate from the complete plan; include evidence, confirmed decisions, remaining uncertainties and any needed diagrams/appendix in the standalone plan. The Jira comment is the exact approved plan, not a new summary.

## Approval rule

Reading Jira, KB, source code, database state, and documentation; analyzing the ticket; and drafting the plan are read-only actions and do not require approval.

Posting the plan as a Jira comment is a write action and requires explicit user approval.

The approval is scoped only to posting the plan that the user has reviewed. It does not authorize code changes, database changes, Jira transitions, commits, pushes, or other write actions.

## Handoff

Use `rules/ticket-lifecycle.md`. Return the requirement revision, plan artifact/comment ID or link when persisted, approval evidence when available, affected KB pages and unresolved decisions. A draft or posted comment is not automatically an approved plan. If the plan changes materially, identify the superseded revision and seek approval of the new scope.

## Final quality check

Before presenting the plan, verify:

- The plan is based on the actual Jira ticket.
- Relevant project context has been checked.
- The plan follows confirmed architecture and applicable engineering rules/KB standards; material departures, tradeoffs and required approvals are visible.
- Planned/TBD knowledge has not been presented as current confirmed state.
- Proposed entities, relationships, constraints, contracts and component responsibilities are concrete enough for design review, without implementation code.
- Impacted components and artifacts are identified without an exhaustive file-by-file coding checklist.
- For meaningful DB schema work, an ER diagram and conceptual schema specification are included.
- Diagrams describe the solution/runtime rather than a project-management approval workflow.
- No unsupported business rule, schema, API contract, or dependency has been invented.
- Every applicable requirement, AC and required safeguard maps to a concrete solution and a validation scenario; no requirement is covered solely by mentioning it in Validation.
- Relevant schema, contracts, UI, diagrams and validation are mutually consistent; Mermaid is useful, syntactically coherent and free of invented requirements. Avoid duplicating equivalent diagrams.
- Open decisions are visible instead of silently resolved.
- No write action has occurred during planning.
- For revisions, an actual textual diff supports the change summary; no unrelated omissions, scope creep, reopened findings or silently changed decisions. Keep stable IDs and disclose unverified comparisons.
- The user will see the complete concise plan before being asked to approve the Jira comment; any requested independent review blockers have been addressed. No summary or word target overrides completeness.
