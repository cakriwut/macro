# Deliver a cross-functional feature

Use this guide for a feature that crosses a domain, service, UI, storage,
integration, or operational boundary. Start with an existing comparable
feature, but verify its ownership and current rules: old code can be legacy.
Decide which capabilities apply; record intentional omissions rather than
assuming every feature needs every integration.

## Map the change before implementation

| Surface | Decisions and evidence to collect when applicable |
| --- | --- |
| Domain and access | Owner, use cases, identities, permission levels, lifecycle, and allow/deny paths for each entry point |
| Persistence | Data owner, schema and indexes, transaction boundaries, migration compatibility, cleanup, and query bounds |
| API and clients | Routes or schema, authentication and authorization, wire shape and errors, compatibility, generated artifacts, web/SDK/other consumers |
| Events and jobs | Producer and all composition roots, consumers and registrations, audience, delivery/retry/idempotency and ordering contracts, shutdown behavior |
| Frontend | Host and feature boundary, loading/error/empty states, responsive and accessible behavior, query/cache invalidation, navigation and rollout |
| Operations | Configuration source, secrets, service discovery, startup/health, tracing, deploy order, rollback, and ownership |

Search sibling implementations and registries as well as compiler-reported
matches. Allowlists, wildcard branches, generated catalogs, and host wiring can
silently omit a new kind even when the code compiles. Enumerate every relevant
entry and consumer and record why an optional surface is not applicable.

## Implement in dependency order

1. Establish the owning domain contract, lifecycle, and access policy; add
   storage or outbound ports only where needed. Keep shared storage usable
   without a particular host or app entity when it is intended to be reusable.
2. Add inbound adapters and compose real dependencies into every host. Register
   routes and schemas; generate clients from their authoritative source and
   update callers and caches together.
3. Add feature behavior and UI against feature-owned contracts. Add an existing
   rollout gate where appropriate; keep an incomplete path inaccessible until
   its dependencies are ready.
4. For asynchronous effects, specify whether publication is atomic with the
   write or best effort; publish only committed facts. Define message identity,
   ordering scope, retry and poison-message policy, and how duplicate delivery
   and cancellation are handled. Update every interested consumer and avoid
   reporting a committed write as a retryable failure.
5. Stage incompatible changes across deployed versions: add compatible schema
   or contracts, migrate readers and writers, then remove old paths only after
   all deployed consumers have moved. Document rollout and rollback constraints.

## Verify the complete path

Exercise success and denial through each affected entry point, including the
real composition and registration. Verify generated artifacts are current,
related consumers and clients are updated, and lifecycle cleanup works.
Test retries and duplicates when applicable. Check telemetry across hops without
recording sensitive data. Use the
[architecture validation matrix](../development/architecture-validation.md)
to choose checks, capture evidence, and identify missing gates.
