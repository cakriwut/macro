# Reusable repository-governance starter

This folder distills the practices that made this repository's coding-agent
guidance useful: one clear source of truth, architecture boundaries, scoped
rules, repeatable skills, checks that enforce important rules, and a reviewable
path from request to release.

It is a starting point, not a drop-in policy. Replace every example value,
remove guidance that does not apply, and add project-specific architecture,
commands, safety constraints, and release procedures before inviting agents to
make changes.

## Lessons from the source history

The source history illustrates governance growing with the project: setup
(`14352c3fb6`), an initial agent guide (`f10a85cb77`), a major backend
restructuring (`9169593158`), and later separation of rules, skills, and docs
(`99d8f220e4`). Further work paired testing rules with lint guardrails
(`b6c0241c04`), recorded lessons from fixes (`70443acd2b`), and constrained
guidance size (`0e9ee4b6dc`).

The reusable lessons are to start from real architecture and failures; separate
global contracts, scoped invariants, task workflows, and reference material;
and enforce important rules with checks where practical. The source history is
specific to this starter's origin, not to an adopting project's history.

## Adopt it

1. Copy every item, including hidden `.agents/` and `.github/` directories.
   Merge collisions manually; preserve existing project files. Do not copy
   this README over the target README—keep it temporarily or move it to
   `docs/repository-governance.md`.
2. Replace example values outside `.agents/templates/`, remove sections that
   do not apply, and adapt the repository map and architecture boundaries for
   the actual project shape (application, library, CLI, or monorepo). Remove or
   generalize the source history section before using this as the new project's
   own documentation.
3. Before inviting an agent to work, define the audit/review workflow, exact
   validation commands, CI expectations, and release authorization path. Wire
   enforceable invariants into tests, types, linting, or CI where practical.
4. Confirm `.agents/rules/README.md` and
   `.github/PULL_REQUEST_TEMPLATE.md` made it across. If required by project
   checks, add a sibling `CLAUDE.md` symlink to each subdirectory `AGENTS.md`;
   keep those guides within 50 lines and 3,000 bytes. Remove stale duplicates.

## Starter contents

| Path | Purpose |
| --- | --- |
| `AGENTS.md` | Entry point, contributor/agent contract, task lifecycle, and governance map |
| `CODING.md` | Language-independent correctness, maintainability, and testing principles |
| `.agents/rules/README.md` | Scoping rules and choosing prose versus enforcement |
| `.agents/templates/` | Templates for a rule, directory guide, and skill |
| `.agents/skills/README.md` | When and how to add reusable task workflows |
| `docs/README.md` | Documentation taxonomy and ownership |
| `docs/feature-workflow.md` | Feature planning, implementation, and verification |
| `docs/architecture/feature-boundaries.md` | Ports, adapters, cross-feature ownership, and incremental migration |
| `docs/guides/cross-functional-features.md` | Feature surface inventory, integration, and rollout |
| `docs/development/architecture-validation.md` | Risk-based test and enforcement evidence |
| `docs/release-workflow.md` | Review, merge, release, and operational safety |
| `.github/PULL_REQUEST_TEMPLATE.md` | Reviewable change description |
| `postmortems/README.md`, `postmortems/TEMPLATE.md` | Learning from fixes without turning history into policy |

These files are technology-neutral examples, not mandatory directory
scaffolding. Choose architecture and checks that fit the project; remove
inapplicable app, infra, database, or release details rather than inventing
them.

## Source guide provenance

The portable guides synthesize `docs/architecture/frontend-features.md`,
`docs/architecture/email-backend.md`, `docs/guides/add-entity.md`,
`docs/guides/add-http-endpoint.md`, `docs/guides/add-graphql-field.md`,
`docs/guides/add-kafka-event.md`, `docs/guides/new-service.md`,
`docs/development/database.md`, and `docs/development/ci.md`, plus the source
repository's hexagonal-architecture skill. These are source-repository paths,
not links required by an adopting project. Treat legacy examples and proposed
architecture in those sources as such, not as universally enforced behavior.
