# Feature workflow

Use this sequence for a change that crosses more than a local implementation
detail. For small changes, keep the same checks proportionate to risk.
Use the [cross-functional feature guide](guides/cross-functional-features.md)
to enumerate affected surfaces and
[feature boundaries](architecture/feature-boundaries.md) when applying
ports-and-adapters.

## 1. Understand and plan

- Clarify the user-visible or caller-visible outcome and acceptance criteria.
- Trace existing behavior, callers, data ownership, authorization, error paths,
  and relevant tests. Search for prior fixes when addressing a bug.
- Identify affected boundaries: UI/API, persistence, async jobs, integrations,
  configuration, telemetry, migrations, generated clients, and release surface.
- Record material design decisions and compatibility implications. Ask before a
  choice that significantly changes scope, user behavior, or architecture.

## 2. Implement

- Follow the established ownership and dependency direction. Keep the domain
  contract separate from transport and infrastructure details where appropriate.
- Use the existing source of truth for schemas, configuration, feature flags,
  service addresses, and generated artifacts.
- Enforce authorization and validation at the authoritative boundary, not only
  in the client.
- Make repeated operations safe when callers can retry or redeliver.
- Add observability at important boundaries without recording sensitive data.
- Keep changes cohesive; do not bundle unrelated cleanup.

## 3. Verify

- Add focused coverage for new behavior and plausible regression paths.
- Run formatting, lint, type checking, and focused tests first; run integration,
  browser, migration, or full suites when the affected risk requires them.
- Verify docs, generated files, translations, and sibling entry points that
  changed behavior requires.
- Review the complete diff for correctness, access control, data safety,
  compatibility, performance, and accidental scope.
- Report evidence for each check; clearly distinguish pass, fail, skipped, and
  blocked.
- Choose layer and integration coverage using the
  [architecture validation matrix](development/architecture-validation.md).

## 4. Review and hand off

- Run the repository's required audit and specialized reviews.
- If an audit/review workflow or CI gate is not configured, stop and report the
  handoff as blocked; do not treat focused local checks as a passed gate.
- Resolve blocking findings and explain any deliberately accepted risk.
- Make a reviewer-ready change description: why, approach, meaningful changes,
  validation performed, and any follow-up intentionally left out.
- Ensure the reviewed commit is the one that passed CI. Do not publish, deploy,
  or release outside the authorized workflow.
