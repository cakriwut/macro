# Feature boundaries and shared capabilities

Use this guide when the project adopts ports-and-adapters architecture. Adapt
the directory layout to the project rather than creating empty layers for every
small change. The dependency direction and ownership are the important parts.

## Backend: ports and adapters

```text
inbound adapters --> domain models, use cases, and ports <-- outbound adapters
composition root --> inbound + domain + outbound implementations
```

An arrow means "depends on." A feature's domain owns its vocabulary, state
transitions, business and authorization policy, errors, and interfaces for
effects it needs. It must not depend on transport types, database drivers,
vendor clients, environment variables, or concrete adapters.

Inbound adapters authenticate or extract an already verified capability, parse
and validate the wire format, call a use case, and map results to the transport.
They do not implement business policy, run SQL, or orchestrate repositories.
Outbound adapters implement domain-owned ports and translate external data and
errors; they do not own use-case policy or import inbound adapters. A
composition root constructs real dependencies and connects the layers.

Authentication at the edge is not a substitute for authorization. Pass the
identity or a verified, appropriately scoped capability into the use case;
enforce additional operation-specific policy there. Test allow and deny paths
at the domain boundary and verify each externally reachable adapter enforces
the intended access contract.

## Sharing between features

- Identify the owner and meaning of a capability or data set before reusing it.
  Consumers call the owner's public service or port; they do not bypass it by
  writing another domain's tables or importing its private adapters.
- The consumer depends on a narrow stable contract, not another feature's
  transport, database schema, UI state, or composition root. The owning
  implementation remains replaceable. Do not repurpose an unrelated type or
  table merely because its shape fits.
- Extract genuinely common, domain-neutral behavior only after a real shared
  need exists. Dependencies point from specific to general; avoid generic
  repositories or wrappers that merely forward calls.
- Wire the required real capabilities in every production host. A default
  no-op publisher or authorizer must not silently disable required behavior.
  When different hosts compose the same feature, share wiring where appropriate
  and verify each entry point.

## Frontend features

Keep feature vocabulary and pure decisions independent of generated wire types
and app infrastructure. Adapters decode transport data and own query, cache,
and pagination mechanics. State/controllers own feature decisions;
presentational components render supplied values and callbacks; views compose
them. The host supplies navigation and other app capabilities at the mounting
boundary.

When meaningful behavior needs isolation, the feature owns a narrow capability
contract and the adapter implements it. Compose real clients outside shared
contracts and tests. Do not introduce a new interface for a static feature or
wrap an existing query library without a real need. Preserve lifecycle,
subscriptions, enabled conditions, cache semantics, and stale-result handling.

## Progress without drift

1. Map current owners, callers, dependency edges, and deployed behavior before
   moving code. Separate the desired boundary from legacy exceptions; document
   exceptions with an owner and removal condition.
2. Move one use case at a time: define its model and ports, move policy to the
   domain, adapt effects, then wire every host and migrate callers. Preserve
   externally observable behavior and deployed compatibility.
3. Add import/dependency checks, package-boundary rules, contract tests, or
   architecture tests in the project's existing validation tooling. Register
   every new feature path and language variant where checks are scoped.
4. Inspect transitive imports, aliases, re-exports, and runtime wiring as well
   as direct imports. A passing static check proves only what it covers.
5. Remove obsolete paths after consumers migrate, update the architecture
   documentation, and record any remaining gap and its owner. See
   [validation](../development/architecture-validation.md).
