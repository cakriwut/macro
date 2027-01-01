# Task skills

A skill is a repeatable, task-specific workflow with a clear trigger, ordered
steps, safety boundaries, validation, and completion criteria. Use one when
agents repeatedly need the same non-obvious process or when a task has
important cross-cutting requirements.

## Before adding one

- Search existing skills, rules, guides, and scripts. Extend the canonical
  mechanism instead of creating a competing workflow.
- Separate what is invariant from what is a one-off task. Keep permanent
  architecture rules in `rules/`, and detailed stable explanations in `docs/`.
- Confirm the workflow can be completed with available tools and permissions.
  Never promise an operation that needs access the agent does not have.

## Authoring

- Give the skill a precise name and a description phrased as a task trigger.
- State when to use it, prerequisites, safety limits, ordered actions, checks,
  and what a successful handoff includes.
- Link to authoritative guidance; do not fork a copy of it.
- Make commands exact and bounded. Explain how to proceed on failures instead
  of suppressing errors or using success-shaped fallbacks.
- Keep it concise. Move large reference material into docs and enforce
  mechanical requirements in code or CI.
- Validate the skill against one representative task and review its trigger for
  accidental overlap with neighboring skills.

Start from [`../templates/SKILL.md`](../templates/SKILL.md).
