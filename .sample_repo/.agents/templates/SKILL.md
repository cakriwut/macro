---
name: <skill-name>
description: <Specific task trigger and outcome.>
---

# <Skill title>

## Use when

<Exact situations that should invoke this workflow. State nearby cases that
should use another skill when that distinction prevents misuse.>

## Preconditions

- <Required context, access, or tools>
- <Safety and authorization boundaries>

## Workflow

1. <Inspect the source of truth and relevant callers.>
2. <Make the focused change using repository conventions.>
3. <Run the appropriate checks and handle failures.>
4. <Report results, limitations, and any required handoff.>

## Completion criteria

- <Observable result>
- <Required validation and output>

Keep the skill procedural and bounded. Link canonical rules and deep reference
docs rather than copying them. Never include credentials, private data, or
instructions that bypass a denied permission.
