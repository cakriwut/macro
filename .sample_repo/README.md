# Reusable repository-governance starter

This folder distills the practices that made this repository's coding-agent
guidance useful: one clear source of truth, architecture boundaries, scoped
rules, repeatable skills, checks that enforce important rules, and a reviewable
path from request to release.

It is a starting point, not a drop-in policy. Replace every `<placeholder>`,
remove guidance that does not apply, and add project-specific architecture,
commands, safety constraints, and release procedures before inviting agents to
make changes.

## What this captures

The table below is a source-repository-specific example of how governance
evolved here. When adopting this starter, remove it or replace it with verified
milestones from the new repository; do not present these commits as the new
project's history.

| Milestone | What changed | Reusable lesson |
| --- | --- | --- |
| `14352c3fb6` · 2025-11-08 | Earliest repository commit added the initial Nix development setup; it did not yet have agent guidance. | Establish conventions from actual architecture and failures, not guesses. |
| `f10a85cb77` · 2026-01-09 | First `AGENTS.md` added development commands, local style, testing, and architecture boundaries. | Give agents a short entry point with concrete commands and local patterns. |
| `9169593158` · 2026-07-11 | Major backend restructuring introduced explicit package/layer boundaries. | Explain ownership and dependency direction, then make boundary violations detectable. |
| `99d8f220e4` · 2026-10-15 | Rules, skills, guides, and docs were reorganized by purpose and scope. | Separate global contracts, path-specific invariants, task workflows, and reference material. |
| `b6c0241c04` · 2026-12-02 | TypeScript test guidance was paired with rules and lint guardrails. | Turn recurring review advice into checks and focused test conventions. |
| `70443acd2b` · 2026-12-03 | Fix postmortems were made a durable, validated practice. | Capture root cause and prevention so future work can use prior art. |
| `0e9ee4b6dc` · 2026-12-04 | Guidance size limits and repository checks were added. | Keep agent context concise and enforce structural constraints automatically. |

The starter applies those lessons as a layered system: root contract, coding
baseline, scoped rules, skills, docs, review/release workflow, and postmortems.
Rules are strongest when paired with executable checks, tests, types, or
linting. Feature work includes adjacent contracts such as authorization,
configuration, observability, testing, docs, review, and release.

## Adopt it

1. Copy the contents of this folder into a new repository's root, then remove
   the outer `.sample_repo` directory.
2. Fill in the project map, language/toolchain commands, architecture, owners,
   deployment boundaries, release path, and security/privacy requirements.
3. Keep `AGENTS.md` as the short entry point and `CODING.md` as the universal
   coding baseline. Add only the path rules and skills that the project needs.
4. Define the project's audit/review workflow and exact validation commands,
   then wire the applicable checks into CI. A rule that matters should fail a
   check, test, type checker, or review gate where practical.
5. Review the guide when architecture or workflows change. Update the narrowest
   canonical source and remove stale or duplicated instructions.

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
| `docs/release-workflow.md` | Review, merge, release, and operational safety |
| `.github/PULL_REQUEST_TEMPLATE.md` | Reviewable change description |
| `postmortems/README.md`, `postmortems/TEMPLATE.md` | Learning from fixes without turning history into policy |

These files are intentionally technology-neutral. For example, choose an
architecture that fits the product rather than adopting a particular layering
pattern because this repository uses one.
