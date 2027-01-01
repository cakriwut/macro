# Postmortems

Use a short postmortem to preserve learning from a bug fix or incident that is
likely to recur. It should make the symptom, root cause, and prevention
discoverable for the next person working in the area.

## Practice

- Follow the project's policy for which fixes or incidents require a record.
- Write from evidence in code, tests, telemetry, and the change itself; mark
  unknown details as unknown rather than guessing.
- Keep the explanation blameless and concise. Describe the system behavior, not
  a person or customer.
- Include a concrete prevention measure when possible: regression test,
  invariant, check, alert, or architecture change.
- Link prior art only when it is relevant and verifiable.
- Keep secrets, personal data, and private support links out of the file.
- If postmortems are required, validate their metadata and required sections in
  CI so the convention does not depend on memory.

Use [`TEMPLATE.md`](TEMPLATE.md). Store records in a date- or area-organized
directory if volume warrants it. A simple filename convention is
`YYYY-MM-DD-<slug>.md`; adjust it to the project's tracking requirements.
