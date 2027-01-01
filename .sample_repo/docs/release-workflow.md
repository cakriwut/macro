# Release workflow

Replace this checklist with the project's actual versioning, artifact,
deployment, and rollback policy before using it.

## Before merge

- Confirm scope, compatibility, authorization, configuration, migrations, and
  operational effects.
- Run the required checks and reviews on the exact revision. Ensure CI is green.
- Update user-facing docs, changelog/release notes, and migration instructions
  when applicable.
- Verify secrets and private data are absent from code, tests, logs, commits,
  and review text.
- Ensure generated artifacts match their declared source of truth.

## Release

- Use the documented release identity, tag/version policy, and approved
  automation. Do not bypass required approvals.
- Confirm the artifact and target environment before a deployment or publish.
- Apply migrations only through the approved sequence, with the compatibility
  window and rollback plan understood.
- Observe health signals after release and record the outcome using the
  project's operational process.
- If release work is blocked, stop at the boundary and report what is blocked;
  do not improvise a production workaround.

## Rollback and incidents

- Prefer the established rollback mechanism. Verify data and schema
  compatibility before reverting code or migrations.
- Preserve relevant evidence without copying secrets or personal data into
  repository artifacts.
- Document root cause and prevention for fixes or incidents according to
  [`postmortems/README.md`](../postmortems/README.md).
