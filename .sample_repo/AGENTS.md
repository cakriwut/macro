# Repository guide for coding agents

<Project> is <one-sentence product and architecture description>.

## Start here

1. Read [CODING.md](CODING.md), then the nearest applicable `AGENTS.md` and
   path-scoped rules. Read task-specific guides only when relevant.
2. Inspect the existing implementation, callers, tests, and source of truth
   before proposing or changing a design.
3. Preserve existing behavior unless the request explicitly changes it. Keep
   changes focused; state assumptions and risks rather than silently expanding
   scope.

## Repository map

| Path | Responsibility |
| --- | --- |
| `<src/>` | <application and domain code> |
| `<packages/>` | <shared libraries and clients> |
| `<infra/>` | <infrastructure definitions; deployment restrictions> |
| `<docs/>` | Architecture, development guides, and operational runbooks |
| `.agents/rules/` | Short, path-scoped invariants |
| `.agents/skills/` | Repeatable task workflows |
| `.agents/templates/` | Templates for repository guidance |

## Architecture and feature work

- Keep ownership and dependency direction explicit. Domain decisions belong to
  their domain; transport, persistence, UI, and vendor details stay behind
  boundaries appropriate to the project.
- Extend the existing path and source of truth. Do not add a parallel mechanism,
  duplicate shared logic, or a fallback that hides missing configuration or
  failed operations.
- A feature is not complete at the first working code path: cover every entry
  point, permission boundary, lifecycle transition, client contract, and
  platform that the feature actually supports.
- Make changes observable at the boundaries that matter. Never record secrets,
  private content, or personal data in logs or traces.
- When a behavior or architecture contract changes, update the owning docs and
  enforcement in the same change.

## Working agreement

- Do only the requested work. Ask before making a material product or
  architecture choice; for ordinary ambiguity, use a small, reversible
  assumption and state it.
- Never access production, deploy, publish, or perform destructive data
  operations without explicit authorization.
- Do not commit credentials, secrets, or private user/customer data. Use
  synthetic placeholders in examples and tests.
- Preserve unrelated work in a dirty worktree. Never overwrite or discard
  changes you did not make.
- Keep commits small and reviewable. Follow the repository's commit convention;
  push, publish, or open a pull request only when authorized.

## Plan, build, and verify

1. Identify the behavior, architecture owner, callers, failure modes, and
   acceptance criteria before editing.
2. Reuse local patterns and helpers. Make the smallest complete change, with
   explicit errors and type-safe contracts.
3. Add focused regression coverage for behavior that can break again. Avoid
   tests that merely restate implementation details.
4. Run the smallest relevant formatter, lint, type-check, tests, and integration
   checks; escalate when the change crosses boundaries or affects a release.
5. Review the diff for scope, security, compatibility, docs, and operational
   effects. Report actual checks and blocked checks accurately.

## Before handoff or release

- Run the repository's audit/review workflow and resolve findings that affect
  the change. Define and configure this workflow before adopting the starter.
- Ensure CI passed on the exact revision being handed off. Do not describe a
  skipped, unavailable, or stale check as passing.
- Confirm generated artifacts, migrations, release notes, and docs are
  up-to-date when applicable.
- Deploy/publish only through the approved release path and only with the
  required authorization.

## Keep guidance current

- Cross-project contracts live here; universal coding principles live in
  `CODING.md`; narrow file invariants live in `.agents/rules/`; repeatable
  workflows live in `.agents/skills/`; durable explanations live in `docs/`.
- Directory `AGENTS.md` files explain only local ownership, non-obvious
  boundaries, gotchas, and checks. Link to canonical rules instead of copying
  them.
- Prefer a test, type, lint, or repository check over adding another paragraph
  when the requirement can be enforced mechanically.
- Edit or remove stale guidance instead of layering on contradictory
  instructions. Keep every rule and guide short enough to be read and used.
