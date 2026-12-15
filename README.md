# Tutor Marketplace Agent

Agent orchestration repository for Tutor Marketplace.

- Agents define WHO owns work; rules define constraints; skills define HOW repeatable workflows run.
- Project/domain knowledge belongs in [tutor_kb](https://github.com/ndphon1003/tutor_kb). Application code belongs in tutor_backend and tutor_frontend.
- Read [AGENTS.md](AGENTS.md) first. The [Orchestrator](agents/orchestrator.md) routes requests; use the relevant specialist and rules.

## Ticket skills

| Skill | Responsibility |
| --- | --- |
| [create-ticket](.agents/skills/create-ticket/SKILL.md) | Requirements and acceptance criteria (WHAT) |
| [plan-ticket](.agents/skills/plan-ticket/SKILL.md) | Reviewed technical solution (HOW) |
| [implement-ticket](.agents/skills/implement-ticket/SKILL.md) | Authorized implementation and evidence (ACTUAL) |
| [review-implementation](.agents/skills/review-implementation/SKILL.md) | Independent verification and findings |

Follow [ticket lifecycle and handoff](rules/ticket-lifecycle.md) for exact references, review freshness and completion. Follow [KB rules](rules/knowledge-base.md) for cross-page consistency. Read-only reviews do not require a Jira issue unless the chosen workflow is ticket-specific. Check current MCP availability rather than assuming configured access. All writes require the scoped approval defined in AGENTS.md.
