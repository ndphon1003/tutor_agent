# Knowledge Base Rules

`tutor_kb` is the source of truth for durable accepted project knowledge, not for unverified runtime behavior. Jira owns ticket scope and workflow state; reviewed Jira comments and Confluence designs provide decision evidence; source and checks establish implementation and verification.

## Status handling

- Confirmed: accepted requirement or design. It may still be unimplemented.
- Proposed / Planned: suggested or intended direction; not a particular approved design or implementation claim.
- TBD: unresolved decision.
- Implementation: not implemented, partial or implemented in source.
- Verification: state the check, revision/environment, result and limitations. Source inspection, isolated tests, browser checks and live deployment are different evidence.

Do not silently promote an implementation into an accepted business rule. Surface conflicts among sources.

## Updates

Update the KB when work introduces or confirms durable knowledge about architecture, domain behavior, API contracts, database design, product scope or engineering conventions.

For every affected change:

1. Identify the owning page for each changed rule and inspect related product, architecture, domain, API, database and standards pages as applicable.
2. Replace superseded statements and remove resolved TBDs. Do not leave conflicting old text behind a new update note.
3. Link to the owning page instead of duplicating business rules. Keep accepted target requirements separate from the current persistence/service/UI boundary.
4. Link to Jira, reviewed design, source or test evidence as appropriate. Record limitations and unresolved questions.
5. Add or update an ADR for consequential accepted decisions where rationale or cross-component impact matters. Follow the KB's ADR convention; do not invent historical rationale or create placeholder ADRs.
6. Check changed links, headings, diagrams and cross-page consistency. Report actual changes, checks and remaining gaps.

Identify KB impact during planning and implementation; record the affected pages or a reason no durable knowledge changed. Apply updates only within explicit write approval (which may be part of an approved batch). Review required KB updates and completion evidence before closing the ticket.
