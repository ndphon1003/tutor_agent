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

## Controlled ticket and plan revisions

Applies to create-ticket and plan-ticket, in addition to the existing freshness rules.

- Recover the exact baseline draft or persisted revision and applicable requirements, decisions and review feedback. Use the explicitly selected baseline; otherwise use the current reviewed draft, not a convenient older version. If a necessary baseline or feedback is unavailable, disclose the gap; do not reconstruct it from memory or claim a verified revision.
- Apply only the requested corrections and directly affected changes. Preserve unrelated requirements, accepted constraints, design proposals, validation scenarios and diagrams. Remove only genuine duplication or superseded content without losing meaning; do not silently compress or redesign unrelated sections. Maintain stable AC, decision and finding identifiers where used.
- Before presenting a revision, perform an actual textual comparison/diff of the baseline and revised content (read-only during planning). Account for modified/deleted content, check requirement-to-solution-to-validation coverage and recheck affected and previously resolved findings. Never claim no unintended changes without this comparison. If exact comparison is unavailable, state the limitation.
- Preserve external review finding IDs, severity and topic; map corrections to evidence/sections and distinguish addressed/pending review from independently resolved. Do not invent a finding, renumber it, or label a self-check independent review. A review applies to its exact revision; material changes require review of affected content.
- Record explicit user decisions with scope and update all affected sections. Remove superseded alternatives/questions, preserve material unknowns and do not equate accepting a strategy with approval of unspecified details or write actions.

## Human review and approval

- Keep drafting human-first and concise by default. During clarification or revision, summarize changes, material decisions (options, recommendation, impact), risks and blockers; do not repeatedly print the full artifact unless requested.
- For final review, present the complete standalone ticket or solution design, with revision and relevant references, including any necessary technical appendix. Do not approve or persist a summary in place of the complete artifact. Soft length targets never override completeness.
- Independent review is optional unless requested or required. If applicable, surface the actual review verdict for the reviewed revision and resolve blocking findings before requesting final posting approval. Track nonblocking limitations honestly. Distinguish draft, changes requested, reviewed, user-approved and persisted status.
- Follow AGENTS.md: the human gate authorizes the exact reviewed content/revision, action and target. Decision acceptance, review approval, creating/posting Jira content and implementation authorization are separate. Obtain explicit posting/create/update approval, do not ask again for the same authorized scope, and re-request approval for material changes.
- Persist only the authorized final artifact and read it back to verify content, allowing harmless formatting normalization. Return exact issue/comment references and approval evidence; report any mismatch. Do not introduce new storage, workflow services or redundant reports.

## Completion

Before recommending merge or Jira Done, verify the applicable acceptance criteria, approved-plan alignment, review verdict on the current revision, required CI/test results and affected KB updates. Report remaining blockers; distinguish code merge, feature verification, live deployment and Jira state.

A review verdict is not authorization to merge, close a ticket or deploy. Obtain explicit approval for the stated write actions or batch under AGENTS.md, execute only the authorized steps and read back the resulting state. If completion requirements are not satisfied, keep the issue open and report what remains.
