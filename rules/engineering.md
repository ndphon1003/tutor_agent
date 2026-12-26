# Engineering Rules — v1.0

## Scope and ownership

These approved rules apply to planning, implementation and independent review across Tutor Marketplace. This file owns reusable engineering principles and agent enforcement; `tutor_kb` owns project-specific technical conventions:

- Backend: [standards/backend-conventions.md](https://github.com/ndphon1003/tutor_kb/blob/main/standards/backend-conventions.md)
- Frontend: [standards/frontend-conventions.md](https://github.com/ndphon1003/tutor_kb/blob/main/standards/frontend-conventions.md)
- Database: [standards/database-conventions.md](https://github.com/ndphon1003/tutor_kb/blob/main/standards/database-conventions.md)
- Verification: [standards/testing.md](https://github.com/ndphon1003/tutor_kb/blob/main/standards/testing.md)

Read the relevant owning pages and actual repository configuration; do not duplicate their rules here. Preserve approved behavior, scope, contracts, migration history and write-approval gates. If sources conflict or an applicable standard is unavailable, surface the discrepancy or evidence gap rather than guessing compliance.

## Normative language and exceptions

- **MUST / MUST NOT:** Mandatory. A material deviation requires explicit scoped approval before implementation; record the rule ID, rationale, impact, alternatives and mitigation. Approval of a ticket or plan is not an implicit exception. Security, integrity and confirmed requirements cannot be waived by a generic engineering exception.
- **SHOULD / SHOULD NOT:** Expected default. A justified departure is allowed within the approved scope; record material departures and tradeoffs in the plan or implementation report.
- **MAY:** Optional when useful; never add work solely to demonstrate compliance.

Apply rules to new and materially changed code, including affected interfaces and call sites. Do not mass-refactor existing code solely to conform. Flag pre-existing issues separately; address them only when necessary for the approved change or when separately authorized. Do not silently perpetuate a material defect in a changed path.

## General engineering principles

- **ENG-01 (MUST) Readability:** Use meaningful, consistent domain names and readable control flow; follow applicable language naming conventions. Avoid unexplained abbreviations, misleading names and unnecessary complexity.
- **ENG-02 (SHOULD) OOP:** Encapsulate important state and invariants, expose only needed operations, favor composition over inheritance and use polymorphism when behavior genuinely varies behind a stable contract. Use inheritance only for a valid substitutable IS-A relationship. Do not force object orientation onto declarative SQL or functional code.
- **ENG-03 (SHOULD) SOLID:** Keep responsibilities coherent (SRP); introduce extension points only for demonstrated variation (OCP); preserve abstraction contracts when substituting implementations (LSP); keep interfaces focused on consumer needs (ISP); depend on appropriate abstractions at important boundaries (DIP). Do not require an interface for every service or implementation.
- **ENG-04 (SHOULD) DRY:** Avoid duplicating authoritative business logic; extract shared behavior when its semantics and ownership are actually the same. Do not couple unrelated features merely to eliminate similar-looking code.
- **ENG-05 (SHOULD) KISS:** Choose the simplest coherent solution meeting functional and nonfunctional needs; prefer established project patterns unless a justified change is approved.
- **ENG-06 (MUST) YAGNI:** Do not implement unapproved features, speculative extension points or infrastructure.
- **ENG-07 (MUST) Separation of concerns:** Respect confirmed layer/module boundaries and dependency direction; keep business logic out of transport and generic utility layers.
- **ENG-08 (MUST) Fail fast:** Validate untrusted input and enforce relevant preconditions before unsafe or expensive operations. Handle expected failures according to confirmed contracts; do not bypass integrity or leak sensitive details.
- **ENG-09 (MUST) Single source of truth:** Keep each business invariant authoritative in its owning layer; complementary UI validation and database safeguards are appropriate but must not diverge from the authoritative rule.
- **ENG-10 (MUST) Security by design:** Enforce authorization at trusted boundaries, validate input, protect secrets and sensitive data, and assess new trust boundaries and abuse cases.
- **ENG-11 (MUST) Testability:** Design changed behavior for meaningful verification; isolate external dependencies where justified and follow project test/coverage gates. Do not manufacture abstractions solely for mocks.
- **ENG-12 (MUST) Compatibility:** Preserve existing supported API, data, UI and workflow behavior outside approved scope; identify migration and compatibility effects.
- **ENG-13 (SHOULD) Performance:** Avoid unnecessary computation, network requests, memory growth and database round trips; assess complexity, concurrency and resource bounds where material. Optimize based on evidence or clear requirements.
- **ENG-14 (MUST) No overengineering:** Do not introduce needless abstractions, patterns, frameworks, services or dependencies. Explain the concrete problem and tradeoffs for material architectural additions.

## Design patterns (MAY)

Use a pattern only if it solves a concrete problem more clearly than a simpler alternative. Examples, not mandated architectures:

| Pattern | Appropriate use |
| --- | --- |
| Strategy | Multiple real behaviors behind one contract |
| Factory | Nontrivial construction or actual object variants |
| Adapter | Translate a third-party boundary |
| Facade | Simplify interaction with multiple subsystems |
| Observer | Independent consumers react to an event |
| State | Complex state transitions with distinct behavior |
| Builder | Nontrivial construction with many options |
| Specification | Composable query predicates |
| Singleflight | Concurrent callers need the same in-flight result |
| Circuit breaker | Isolate repeated dependency failures |

For concurrency and resilience patterns, describe boundaries, failure behavior and verification; do not add infrastructure or change business behavior without approval.

## Workflow enforcement

- **Plan:** Read applicable standards, design responsibilities/dependency directions and relevant data, reliability and security safeguards; explain nontrivial patterns, tradeoffs and rule deviations. Include only relevant standards and validation; no generic checklist or code generation in the plan.
- **Implement:** Read applicable standards before the approval gate. Apply them during coding and perform a focused engineering self-review on changed code and relevant call sites before reporting completion. Run configured formatter, lint, static-analysis, build, test and coverage checks where applicable and available; report exact results and skipped checks. Do not add new tools/configuration or change CI without approval.
- **Review:** Independently inspect applicable engineering rules, code changes, relevant surrounding context and actual check evidence. Review naming, OOP/SOLID where applicable, DRY/KISS/YAGNI, architecture, maintainability, errors, security, integrity, concurrency, performance, compatibility and tests. Cite rule ID, exact evidence, concrete impact and minimal fix for findings tied to a rule; do not fabricate findings or block on harmless style preferences.

## Quality gate and severity

Follow the existing High/Medium/Low impact-based severity and verdict rules in `review-implementation`. A MUST violation requiring correction or a material unapproved exception prevents a compliant completion/approval until addressed; severity reflects real impact, not the MUST label. An approved exception must be verified against its scope and mitigation. A minor nonblocking issue can be recorded without preventing approval when it does not violate a mandatory rule requiring correction. SHOULD departures with adequate rationale are not automatically defects.

Report applicable checks, deviations, material unverified evidence and actionable findings concisely; no invented pass results. Do not claim automated enforcement for rules not actually covered by configured tooling. Human approval and independent review remain distinct.
