# Ticket Lifecycle and Handoff

Use this rule for the four existing ticket skills. Keep handoff references in existing Jira issues/comments, implementation reports and PRs; do not introduce a separate storage system or require redundant reports.

## Handoff references

| Stage | Minimum evidence to pass forward |
| --- | --- |
| create-ticket | Persisted Jira key/link, current requirements and acceptance criteria, unresolved decisions; updated timestamp or other available revision reference |
| plan-ticket | Jira requirement revision, reviewed plan link/comment ID or other exact artifact reference, explicit decision/approval evidence, material assumptions, affected KB pages and blockers |
| implement-ticket | Approved ticket and plan references, affected repositories, base/head commit or local diff, implemented scope, acceptance-criteria mapping, test/coverage evidence and gaps, KB update impact |
| review-implementation | Reviewed repository/ref or exact diff and head SHA where available, requirement/plan references, criterion results, findings, verification gaps and verdict |

Use stable AC identifiers when useful for traceability; do not require numbering in trivial tickets. If a required reference is unavailable, label it unverified and resolve material ambiguity before relying on it.

## Freshness and recovery

- At each handoff, re-read the actual Jira issue and the relevant approved plan; the newest comment is not necessarily approved. A posted plan is not automatically approved.
- Track material changes in requirements, plan, KB or source since the previous stage. Flag conflicts and obtain renewed approval if the authorized scope changes.
- Prefer exact commit/ref and review targets. For local work, record the working-tree/diff context and distinguish it from committed remote state.
- A review applies to the reviewed revision. If a PR head changes, inspect the new diff, revalidate affected criteria and checks, and record whether the earlier verdict still applies or renewed review is needed.
- Recover context from authoritative sources in a new session, rather than relying on memory or a previous summary. Do not invent a missing issue, plan, approval, test result or deployment state.

## Completion

Before recommending merge or Jira Done, verify the applicable acceptance criteria, approved-plan alignment, review verdict on the current revision, required CI/test results and affected KB updates. Report remaining blockers; distinguish code merge, feature verification, live deployment and Jira state.

A review verdict is not authorization to merge, close a ticket or deploy. Obtain explicit approval for the stated write actions or batch under AGENTS.md, execute only the authorized steps and read back the resulting state. If completion requirements are not satisfied, keep the issue open and report what remains.
