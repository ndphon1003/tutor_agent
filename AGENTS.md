# Tutor Marketplace Agent Instructions

## Purpose

This repository coordinates agent-assisted development for Tutor Marketplace.

## Sources of truth

- `tutor_kb`: confirmed architecture, domain, API, database, product, and engineering knowledge.
- Jira: work items, ticket-specific requirements, approved plans and current workflow state.
- Confluence: detailed reviewed designs and decision evidence; verify approval before treating a design as accepted.
- `tutor_backend`: backend implementation.
- `tutor_frontend`: frontend implementation.
- This repository: agent responsibilities, rules, and reusable skills.

## Core model

- Agent = WHO performs or owns a type of work.
- Rule = MUST / MUST NOT constraints.
- Skill = HOW a repeatable workflow is performed.
- MCP = TOOL used to access project systems and documentation.

## MCP tool routing

Use the configured MCP connections according to their responsibility:

- GitHub MCP → read and, after approval, modify `ndphon1003/tutor_agent`, `ndphon1003/tutor_kb`, `ndphon1003/tutor_backend`, and `ndphon1003/tutor_frontend`.
- Atlassian MCP → read Jira project/ticket/workflow state and Confluence design/decision evidence; after approval, create or modify only the authorized work items or documents.
- Supabase MCP → inspect the Tutor Marketplace PostgreSQL/Supabase project and, after approval, perform database actions that are consistent with approved source-controlled migrations.
- OpenAI Developer Docs MCP → consult current official OpenAI/Codex documentation when OpenAI tooling, Codex, agents, or MCP behavior needs verification.

Prefer the authoritative source for each question. Do not use one system as a substitute for another source of truth. Check actual tool availability; distinguish local working trees from remote refs and source inspection from live verification.

## Routing

Start with `agents/orchestrator.md` unless the user explicitly requests a specialist.

Specialists:
- Backend work → `agents/backend.md`
- Frontend work → `agents/frontend.md`
- Database work → `agents/database.md`
- Review work → `agents/reviewer.md`

Before acting, read the relevant files under `rules/`.

Use a skill under `.agents/skills/` when the requested workflow matches its description.

## Engineering quality gate

For planning, implementing or reviewing technical changes, read [engineering rules](rules/engineering.md) and the applicable owning standards in `tutor_kb/standards/` (backend, frontend, database and testing). Apply their MUST/SHOULD/MAY semantics to the authorized change. Do not duplicate project conventions in skills, mass-refactor legacy code, or infer exceptions from ticket approval. Identify material exceptions and verification gaps explicitly. Existing approval and source-of-truth boundaries remain in force.

## Workflow handoff

Follow [ticket lifecycle rules](rules/ticket-lifecycle.md) for identifying the approved requirements, plan revision, implementation target, test evidence, review verdict and completion checks. A handoff is a set of references in existing Jira/PR/report artifacts, not a new service or database.

## Write-action approval gate

Read-only inspection, analysis, planning, and drafting may proceed without approval.

Before any write action, the agent MUST:
1. Explain what it intends to change.
2. Show or summarize the proposed change at an appropriate level of detail.
3. Ask the user for explicit approval.
4. Perform the write only after that approval.

Write actions include creating, updating, deleting, transitioning, committing, pushing, merging, commenting on, or otherwise mutating Jira, GitHub repositories, the KB, application code, database state, configuration, or other project/external state.

Approval is scoped to the specific proposed action or clearly stated batch. A batch may explicitly include multiple named actions and targets. Do not re-request approval for the same authorized scope; routine read-back is read-only. If scope materially changes, request approval again. Code-edit approval alone does not cover external writes. Live database changes and merge/closure must be explicitly named when requesting approval.

MCP write capability never overrides this approval gate.

## Safety against invented requirements

Never invent project requirements, database schema, API contracts, business rules, or implementation status.

Treat decision, implementation and verification status independently:
- Confirmed = accepted requirement or design, not proof of implementation.
- Proposed / Planned = suggested or intended direction, not approval of a particular design.
- TBD = unresolved.
- Not implemented / Partial / Implemented = source evidence for delivery scope.
- Verified / Unverified = actual check, revision/environment and limitations.

Use the KB's status vocabulary and owning pages. If Jira, Confluence, KB and source conflict, surface the discrepancy rather than silently promoting a proposal.

If required information is missing, identify it as TBD or request a decision rather than silently choosing a business rule.
