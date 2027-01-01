# Coding baseline

Read this before changing code, then read the applicable directory guide and
path-scoped rules.

## Design and implementation

- Make the simplest complete change that fits the existing architecture.
- Follow neighboring code and reuse existing libraries, types, and helpers;
  verify their purpose before reusing them.
- Keep dependencies pointed toward stable, general contracts. Do not make a
  shared layer depend on a feature-specific implementation.
- Model invalid states out of the system when practical. Prefer explicit,
  narrow types and exhaustive handling over casts, unchecked assumptions, or
  broad fallbacks.
- Keep errors visible and actionable. Do not silently drop failures or return
  success-shaped defaults.
- Keep configuration and generated contracts at one source of truth. Do not
  invent a second environment-variable fallback, hand-maintained generated
  type, or hardcoded service address.
- Make retryable, cancellable, and repeated operations safe to repeat.
- Treat authorization as an invariant at every applicable entry point, not as
  a UI-only restriction.
- Instrument meaningful cross-boundary work with timing, outcome, and
  non-sensitive identifiers. Never log secrets, prompts, private content, or
  personal data.
- Avoid speculative abstractions and optimization. Extract shared code when
  there is a real second use, not merely a theoretical one.
- Keep comments for non-obvious constraints and rationale; do not narrate code.

## Correctness

- Trace the behavior through all callers, adapters, asynchronous work, and
  state transitions before editing.
- Guard asynchronous writes against stale or superseded results.
- Clean up partial work when a multi-step operation fails; do not leave
  orphaned state or allow deleted state to reappear.
- Make new permissions, feature gates, and caller restrictions consistent
  across sibling routes and entry points.
- Preserve compatibility at real deployed boundaries. Do not add migration
  machinery for formats that have never shipped.
- Update docs that describe changed behavior in the same change.

## Tests and checks

- Test behavior and contracts, not names, implementation shape, or trivial
  accessors.
- Add a regression test when it exercises a plausible recurrence and fails
  without the fix. Prefer an existing focused test suite.
- Keep unit tests close to pure logic; use integration or browser suites for
  real boundaries and user-visible interactions. Avoid mocks that erase the
  behavior under test.
- Run the project-provided format, lint, type-check, tests, and relevant
  integration checks. Use documented commands; do not substitute a different
  toolchain without a reason.
- Report the exact checks that ran and any checks that were skipped or blocked.

## Project-specific additions

Add language/framework guidance below only when it applies repo-wide. Put
subtree-specific details in a scoped rule or directory guide.

- Formatter and lint: `<command>`
- Type-check and tests: `<commands>`
- Required architecture constraints: `<links>`
- Generated code or schema source of truth: `<links>`
