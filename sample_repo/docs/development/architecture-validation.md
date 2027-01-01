# Architecture and feature validation

Adapt this matrix to the project's stack and put the exact commands and owners
in its development documentation. These are requirements to configure, not
claims that this starter ships a CI pipeline or enforcement scripts.

| Change or risk | Minimum evidence when applicable |
| --- | --- |
| Domain policy or shared capability | Focused behavior tests, including permitted and denied operations and relevant lifecycle/error cases |
| Adapter or integration | Contract tests for mapping, failures, and the real service/adapter wiring; a test double must not replace the behavior under test |
| New host, route, consumer, or registry entry | An integration or smoke check through the composed entry point, including required registration and non-no-op effects |
| UI or reactive feature | Pure behavior and decoder tests at their owning layer; real browser/integration coverage for important user interactions, state transitions, and host wiring |
| Schema or API | Compatibility against deployed readers and writers, migration/rollback sequence, and generated-artifact freshness |
| Database query or migration | Representative-size query plan and bounded/index-backed access; migration lock, rewrite, deployment-order, and data-safety review |
| Event or job | Full wire contract, audience, ordering where promised, duplicate/retry/cancellation behavior, consumer disposition, and shutdown/drain behavior |
| New or changed dependency boundary | Automated import/dependency check for every affected path plus review of aliases, re-exports, exceptions, and composition |
| User-visible or cross-service flow | End-to-end behavior and correlated trace across relevant boundaries, with outcomes and non-sensitive identifiers |

## Define and run gates

1. For each changed surface, identify the smallest meaningful local checks and
   the broader integration, database, browser, or performance checks required
   by its risk. Use the project's documented commands and owned test resources.
2. Add checks in existing tooling before relying on them: specify exactly which
   paths and languages are covered, what violations fail, and how CI runs them.
   Cover important registration and generated-file drift where possible.
3. Exercise real composition for cross-boundary behavior; unit tests with fake
   ports alone cannot show that a production host installed the right adapter.
   Test business rules with fakes at the domain boundary, wire and error mapping
   at adapter boundaries, and end-to-end behavior at an integration boundary.
4. Test failure and denial cases, retries, and stale or partial state where the
   change can affect them. Do not write tests that only mirror implementation
   details or mock away the behavior under test.
5. Run required checks on the exact revision handed off. Record each command,
   outcome, and any unverified surface; distinguish pass, fail, skipped, and
   blocked. A missing CI or review gate is blocked, never a pass.
6. Review coverage limits and documented exceptions after every architecture
   migration. A green lint or a local test is evidence for its scope, not proof
   that all runtime hosts, deployment versions, or imports are correct.

For rollout and authorization requirements, follow
[the release workflow](../release-workflow.md).
