# Workspace connectors: instance management and agent execution

**Status:** proposed; not implemented or approved. This describes a target
contract, not the behavior of the existing connector service.

## Outcome and scope

A **connector type** represents an existing integration, or one of two generic
types (HTTP API and MCP Server), and defines its capabilities, authentication
requirements and available tools. A person
creates multiple **connector instances** of a type, each with its own name,
purpose and server-managed authentication, under Settings > Workspace >
Connectors. An agent searches the purposes of instances it is authorized to
use with BM25, discovers the selected type's tools, and asks the server to
execute one using that instance's credentials. Credentials and provider
tokens never go to the agent or its sandbox.

```text
Integration catalog + adapter = connector type
        | capabilities, authentication, tools
        v
Connector instance A ----> protected credential A
Connector instance B ----> protected credential B
        ^
        | BM25 search -> select instance -> discover type tools -> execute
      Agent ------------------> server executor -> provider
```

The agent supplies a selected instance ID, tool name and parameters. The
server, not the agent, resolves the type, source and credential.

**Ownership assumption:** Workspace is the existing settings navigation
group, not proof of workspace-wide access. Version 1 instances are private
to the person who creates them; an agent acts with that person's access.
Workspace-owned/shared connectors require a separate authorization design,
including membership changes and credential delegation, and are not implied
by placement in this group. If workspace sharing is required at launch,
this proposal needs that design before implementation.

This is a general model for available integrations, not a Gmail feature.
It is not a replacement for existing integration catalog, credential,
OAuth, provider-specific services or agent permissions. Connecting an
account does not automatically grant every agent permission to use it.

## Repository findings

| What exists | Consequence for this proposal |
| --- | --- |
| Settings already has a Workspace group and an Integrations entry in [`settingsTabsConfig.tsx`](../../apps/web/src/lib/core/constant/settingsTabsConfig.tsx#L274-L297). The [integrations view](../../apps/web/src/features/settings/connections/integrations-view.tsx#L220-L228) combines email, connected apps and the catalog. | Add a sibling page, not another catalog or an unlabelled replacement for existing settings. Existing flows must keep working. |
| The catalog separates user-facing apps from source-specific serving rows. Existing connections resolve through their own source even after a catalog move; a serving row is for **new** connections ([runbook](../runbooks/connector-catalog.md#what-the-tables-mean)). | Persist the actual instance binding, including its source; do not re-resolve an existing instance to whichever source is serving today. Catalog availability and instance health are separate. |
| Connect storage gives `connector_connections` a `(user_id, provider_id)` primary key and stores grant references; `connector_grants` holds encrypted refresh credentials ([connections migration](../../crates/macro_db/macro_db_client/migrations/20261208160100_create_connector_connections.sql#L1-L14), [grants migration](../../crates/macro_db/macro_db_client/migrations/20261208160000_create_connector_grants.sql#L1-L11)). The [connection repository](../../crates/integrations/sources/source_macro_connect/src/connector_connections.rs#L120-L136) upserts by user/provider, while the source [reconnects](../../crates/integrations/sources/source_macro_connect/src/source.rs#L239-L279) and [disconnects](../../crates/integrations/sources/source_macro_connect/src/source.rs#L507-L532) by provider. Grant events and encrypted token reads are already grant-ID-addressed ([events](../../crates/integrations/sources/source_macro_connect/src/events.rs#L90-L107), [grants](../../crates/integrations/sources/source_macro_connect/src/grants.rs#L224-L251)). | A metadata row alone cannot make Connect multi-instance. Its connection key, OAuth callback, resolution and provider-wide management must become instance-aware. Retain the existing per-grant event and credential isolation; verify external Connect capabilities before committing to this adapter. |
| Code-mode [connected apps](../../services/agent_harness_service/src/code_mode/connected_apps.rs#L1-L7) use session egress for `tools/list` and `tools/call`; its module states credentials stay out of the sandbox. The [egress connector test](../../crates/ai/sessions/agent_egress/core/src/service/test/connector.rs#L103-L144) exercises server-side signing. | Extend the existing session and egress path with instance identity rather than inventing a sandbox-to-provider credential flow. An app slug alone must not select an arbitrary account. |
| The [permissions-gate architecture](../architecture/agent-permissions-gate.md) says its SDK gate is flag-dependent and does not cover connected apps or every caller. | Enforce connector authorization and any required approval on every execution path, regardless of that flag or the caller's entry point. Do not assume the SDK gate alone protects these calls. |
| Catalog search stores a GIN-indexed Postgres `tsvector` ([migration](../../crates/macro_db/macro_db_client/migrations/20261211225537_catalog_split_integration_apps.up.sql#L54-L70)). A separate TypeScript [teammate memory ranker](../../packages/teammate/behavior/capabilities/memory/search.ts#L22-L80) implements BM25. | Catalog full-text search is not BM25; the TypeScript ranker is a useful reference, not an existing Rust service or a drop-in backend index. |

Users can already add custom MCP servers. They authenticate with OAuth or
anonymously, or with one static token sent as bearer or in a named header
([models](../../crates/integrations/integrations/core/src/models.rs)), are
reached through an [address-guarded client](../../crates/integrations/integrations/outbound/src/guarded_http.rs),
and are stored one per user and URL
([migration](../../crates/macro_db/macro_db_client/migrations/20260512000001_add_mcp_servers_table.sql)).
The MCP Server type extends this. Username/password, several extra headers
and a generic REST executor are new work.

For example, Gmail already supports multiple inboxes in [Email settings](../../apps/web/src/features/settings/Email.tsx#L230-L299).
Its sign-in is linked outside the source catalog ([runbook](../runbooks/connector-catalog.md#what-serves-now)),
although `integration_apps` contains a [Gmail entry](../../crates/macro_db/macro_db_client/migrations/20261211225537_catalog_split_integration_apps.up.sql#L844).
This illustrates why an integration's display record alone does not prove a
generic connector adapter exists; it does not make Gmail the initial target.

## Model and boundaries

Use the existing integrations service/domain and catalog as the starting
point; add a connector-instance domain and storage there if dependency and
authorization review confirms it is the right owner. Do not reuse
`connector_connections` as the generic model: it is a particular source's
connection store, not every provider's metadata.

### Connector type

The existing integration ID and catalog remain the identity and discovery
source for an integration's connector type; do not create a second
independently maintained integration list. The two generic types below are
the only additions. Extend the integration/source adapter contract or its
registry to expose:

- type ID, display metadata and availability;
- capabilities and authentication method(s), required inputs and scopes,
  authorization/reconnection flow and source-specific limitations;
- allowed tool names, descriptions, structured argument/result schemas,
  side-effect classification and the source-specific executor;
- a version or fingerprint for tool definitions so changed schemas and
  approvals can be handled explicitly.

The actual available tools may depend on the bound source, granted scopes,
account, status or provider response. Type-level definitions describe what
is supported, not a promise that every instance can execute every tool.
Catalog entries currently supply display/serving data; a registered adapter
must supply the missing auth, tool and execution contract. An integration
without an adapter stays visible as unsupported or unavailable, rather than
being falsely presented as runnable. Resolve existing instances using their
bound source even if the catalog later selects a different serving source.

### Generic connector types: HTTP API and MCP Server

Besides every integration type, ship two built-in types for servers the
person configures. They are code-defined adapters in the same registry, not
catalog rows.

| Type | Person configures | Tools |
| --- | --- | --- |
| **HTTP API** (REST) | Base URL, authentication, optional extra headers | A server-defined `http_request`: method, path relative to the base URL, query, bounded JSON or text body. |
| **MCP Server** (Streamable HTTP) | Server URL, authentication, optional extra headers | The server's `tools/list` and `tools/call`. |

Both offer exactly one authentication method per instance:

| Method | Stored | Sent upstream |
| --- | --- | --- |
| No authentication | Nothing, apart from any extra headers | No credential |
| Bearer token | Token | `Authorization: Bearer <token>` |
| Username and password | Both | `Authorization: Basic` (RFC 7617) |
| Sign In (OAuth 2.0) | Client registration, access token, refresh token if issued, expiry, scopes | `Authorization: Bearer <access token>` |

OAuth uses the authorization code flow with PKCE, a Macro-owned redirect URI
and state bound to owner, instance and attempt. MCP instances first use
server metadata discovery and client registration, as custom servers do
today. A plain REST API has no discovery, so the person supplies the
authorization URL, token URL, client ID, optional client secret and scopes;
MCP offers the same fields when discovery or registration is unavailable.
Other grant types (implicit, password, client credentials) are out of scope.

**Extra headers** are an optional list of name/value pairs that combines with
any method, including none: for example a bearer token alone, or a bearer
token plus two headers. Rules:

- Treat every value as a secret: encrypted with the instance credential,
  write-only, never returned, logged or indexed. Reads return names only.
  An edit keeps, replaces or removes a header by name.
- Extend the existing static-header validation, which rejects control
  characters, invalid names and HTTP framing, hop-by-hop, cookie, proxy and
  MCP transport headers (including `accept` and `content-type`). The executor
  sets those two itself from the body kind.
- Also reject `Authorization`, which the existing validation instead treats
  as bearer authentication, and duplicate names (case-insensitive). A raw API
  key in a custom header such as `x-api-key` is "No authentication" plus
  that header.
- Cap the count and total size (proposed: 20 headers, 16 KiB).
- The agent cannot add, read or override configured headers, and
  `http_request` accepts no headers in version 1.

**Destination safety.** The person sets the URL; the agent never does.

- Require HTTPS and public addresses outside local development for the server
  URL and every OAuth endpoint, checked on the addresses actually connected
  to, as the existing guarded MCP client does.
- For `http_request`, reject absolute or scheme-relative paths, user info,
  and dot segments (including percent-encoded ones) that leave the base
  path. Verify the final URL's origin and path prefix after normalization.
- Do not forward credentials or extra headers on a redirect to another
  origin; version 1 returns redirects without following them.
- Token requests send the client credential only to the configured token
  URL. Extra headers go to the server or API URL, not to OAuth endpoints.
- Changing the URL, OAuth endpoints or authentication method requires
  re-entering credentials and advances the binding revision, so a stored
  secret is never sent to a newly edited destination.

**Approvals.** For HTTP API, `GET` and `HEAD` are classed as reads and other
methods as side effects requiring approval. This is a heuristic (a remote
`GET` can mutate), so say so in the UI. Scope approval to the method as well
as the instance. MCP tools are side-effecting unless policy classifies them
otherwise; remote annotations are not trusted to lower that.

**Existing custom servers.** `mcp_servers` is keyed by `(user_id, url)`, so it
cannot hold two instances of one URL with different credentials, and it has
one static token with one optional header name. Store generic instances by
connector ID. Attach existing custom servers without changing their behavior;
a custom API-key header maps to "No authentication" plus one extra header.

OpenAPI import, mTLS, request signing, file uploads, stdio and legacy SSE MCP
transports are not in version 1.

### Connector instance and credential

Each instance has:

- an opaque, stable `connector_id`, owner, integration type, display name,
  purpose description, timestamps and lifecycle state;
- exactly one server-owned binding to a source and a specific source
  connection or credential once connected;
- `credential_ownership`: `exclusive` for credentials created for this
  instance, or `attached` for an explicitly selected existing connection;
- a metadata version for conditional edits, separate from the binding
  revision and tool-definition fingerprint;
- a binding revision, advanced on rebind, reconnect or scope step-up, so
  approvals for an earlier credential binding cannot authorize the new one;
- derived availability/reauthorization information from that binding and
  source, separate from the catalog's serving status.

Each instance has a **logical credential binding**, associated with its
owner, connector ID, source and binding revision. An exclusive credential is
owned by that instance; an attached credential remains owned by the existing
connection. The binding represents the actual authorization for that
instance: securely stored access and refresh tokens
when the authentication method issues them, their expiry and granted
scopes, or the corresponding provider-specific credential. Providers that
do not issue refresh tokens cannot be assumed to have one. Access tokens may
be short-lived and cached or refreshed according to the existing credential
owner; the refresh credential must remain durably stored when required.
Credentials live in the source's existing protected store or credential
service, referenced by the instance, rather than being duplicated into a
general metadata table. Reusing an existing account binding is allowed only
with explicit authorization and reference-safe lifecycle; it must not
silently turn a shared legacy credential into an independently revocable one.
The adapter contract names the credential store and lifecycle for each type.

Use the existing provider-specific credential protection, such as Connect's
KMS-bound encrypted grant store, and enforce owner/source/instance binding at
credential resolution. If a new protected store is necessary, use the
repository's established KMS primitives, bind encryption context to the
owner and stable instance/credential identity, and record key ID and
encryption version for rotation. Existing stores keep their established
encryption context and must verify the instance-to-grant binding on every
resolution. No plaintext credentials in database metadata, API
responses, logs, traces, search indexes or agent context. OAuth codes and
tokens are handled by trusted backend flows. For types that require a
manually entered secret, provide a dedicated authenticated write-only setup
flow: only the person supplies it, the backend validates and protects it,
and subsequent reads return status, never the secret. An agent cannot
supply, retrieve or override provider credentials.

Refresh and token rotation belong to the server-side credential owner. Scope
refresh to the bound instance/grant, serialize or otherwise safely handle
concurrent refreshes, persist rotated credentials before discarding the old
state, and distinguish expired, revoked and missing-scope states. Do not
promise atomic recovery from provider-side rotation failures; require a
documented adapter-specific recovery or reauthorization path. Deleting or
reconnecting one instance must not overwrite or revoke a different
instance's credential.

IDs, not integration slugs, select instances. The same integration and even
the same account can have multiple descriptions only if the binding lifecycle
supports sharing safely: deleting one instance must not revoke a grant or
delete an inbox still used by another. Initially reject duplicate bindings
for one owner rather than sharing them, unless an adapter explicitly
implements reference-safe sharing. Multiple **different accounts** of one
type are the initial requirement. A source may limit accounts independently;
surface that limitation instead of pretending creation succeeded.

Bindings are typed server-side. For Connect, use its connection/grant
identity, not the provider as the unique key. Other sources retain their
own credential stores and authorization rules; the selected type's adapter
must know how to resolve and execute against that particular binding.

### Lifecycle

`pending` means authorization or linking is incomplete; `active` means the
binding is usable, subject to a fresh authorization check; `disabled` blocks
execution without disconnecting; `reauthorization
required` and `unavailable` are derived from the source; `deleting` blocks
new calls while cleanup is in progress. A failed or abandoned OAuth attempt
is not an active instance. Store an opaque attempt ID bound to owner,
instance and provider, and expiry. Preserve each adapter's existing callback
checks; for example, Connect uses a stored state/PKCE flow, owner and issuer
checks. Carry the instance ID in that stored Connect flow. Reconnect targets
exactly that instance and must not silently replace another account.

Creation is a server-side pending instance followed by source-specific
authorization; callback completion binds the resulting identity atomically
where possible. Where remote work and database transactions cannot be
atomic, persist an idempotent, retryable state transition and reconcile
orphaned pending attempts/grants. Detect a deleted or inaccessible
underlying connection and mark its instance unavailable; never revive it by
selecting another account.

Deletion first makes the instance inaccessible to search and new execution,
then performs binding-specific cleanup with retries. For a credential
created exclusively for this instance, deletion revokes it
when the source supports revocation, then removes the protected local
credential; if revocation fails, keep retryable cleanup state and report the
failure. If the provider offers no revocation API, remove the local secret
and clearly tell the user that provider-side authorization must be revoked
manually; do not report provider-side revocation as successful. For an
explicitly attached existing integration connection, removing the instance
never revokes or disconnects that connection: it remains
visible and disconnectable through its existing management flow. Record
which lifecycle applies at creation; do not leave invisible grants or revoke
shared credentials. Verify this for each adapter. Handle an already in-flight
provider call as potentially completed; deletion cannot undo its external
effect. Audit state transitions without recording secrets.

## API and agent contract

Routes below are proposed shapes, not existing endpoints; place them in the
owning service's authenticated API and generate clients/types from its
schema.

| Operation | Contract |
| --- | --- |
| `GET /connector-types` | List existing integration types with adapter availability, capabilities, supported authentication methods and safe setup metadata. Do not claim unsupported catalog entries are executable. |
| `GET /connector-types/{type}/tools` | Describe the type's available tool definitions and schemas; instance discovery further filters these for the bound source, granted scopes and caller. |
| `GET /connectors` | Bounded, paginated list of the caller's instances, including status and safe account display label. |
| `POST /connectors` | Validate type, name and purpose; create a pending instance and start or select an authorized source-specific binding. Return an ID and next action, not credentials. |
| `POST /connectors/{id}/credentials` | Generic types submit URL, authentication method, secrets and extra headers here. Where a type requires manual secret entry, accept it only from an authenticated authorized person over the protected setup flow; store it securely and return status only. Agents cannot call this operation. |
| `GET /connectors/{id}` | Return only authorized metadata, status and supported-operation metadata. No grant IDs, tokens, OAuth material or raw source credentials. |
| `PATCH /connectors/{id}` | Update name and purpose with a version/ETag precondition to avoid lost updates. Changing account or source is an explicit reconnect/rebind flow, not a metadata edit. |
| `DELETE /connectors/{id}` | Idempotently remove the instance as described above; report pending cleanup rather than a false successful disconnect. |
| `POST /connectors/search` | Return ranked authorized instances, safe metadata and opaque IDs, with an optional type filter and bounded result limit. Search cannot expand authority. |
| `GET /connectors/{id}/tools` | Resolve the bound source and return its currently allowed type-defined tools and schemas, with bounded pagination and response sizes. Reuse session egress pagination where applicable. |
| `POST /connectors/{id}/execute` | Accept a type-defined tool name, structured arguments and an optional caller-generated idempotency key. Resolve the instance, its type and credential server-side; validate and authorize immediately before dispatch. |

For example, a search for a purpose such as "release documents" can return
one storage instance among several of the same type. The agent discovers
that instance's available file-search tool and calls it with the instance
ID and query. The server dispatches to the storage type's executor with the
selected instance's credential; another storage instance is unaffected.
This illustrates the contract, not an existing tool name or provider claim.

Type-level discovery describes potential tools; instance-level discovery
returns the subset currently available to the caller for the bound source
and granted scopes. Both may include remote descriptions and schemas: treat
these as untrusted data, enforce size and structure limits, and present them
as data rather than instructions. Sanitization alone cannot eliminate prompt
injection.

The agent-facing tools wrap search, tool discovery and execution. They
pass a connector ID, tool name and arguments, never a provider URL,
token, account selector or source credential. The server verifies the
session, acting identity, instance ownership, current binding and operation
policy on discovery **and again on every call**. Only approved operation
schemas from the bound adapter may execute; reject unknown tools, invalid
arguments, unsupported sources, stale/deleted bindings and unauthorized
instances. Use the session's existing native-tool approval path where it
applies and add a common enforcement point for other entry points; fail
closed where the required approval cannot be obtained. In particular, do not
expose an unrestricted HTTP proxy or let an agent select destination hosts;
`http_request` supplies only a path under the instance's base URL.
Scope approvals and minted execution credentials to the connector ID,
binding revision, tool name, tool-definition fingerprint and side-effect
class, not just the app slug. Require fresh approval if the definition or
side-effect class changes. An approval for one account never covers a
second account or a rebind. Legacy app-scoped approvals lack tool
fingerprints and never satisfy this requirement; require fresh approval.

Execution credentials are resolved only inside trusted server components.
The selected type's source-specific executor resolves that instance's
credential, signs or forwards the call through trusted egress, enforces network
destination policy, and returns a bounded, typed success or error to the
agent. A tool response can contain external content, including prompt
injection or sensitive data: treat it as untrusted data, apply existing
tool-output limits, and do not claim credential isolation prevents an
authorized tool from returning sensitive provider data. Describe side
effects and require the appropriate approval for writes, deletes and sends.

Specify timeouts, concurrency, request/response size and schema limits per
adapter. Distinguish invalid arguments, forbidden, not found, reconnect
required, missing scope, unavailable, rate limited and upstream failure
without returning credentials or another person's metadata. An upstream
timeout after dispatch is **outcome unknown**, not proof of failure. Do not
automatically retry non-idempotent operations; an idempotency key is effective
only when the adapter/provider actually supports deduplication. Recheck
authorization after a held approval and before dispatch, so revocation while
waiting is effective. Already dispatched operations may still finish.

## Search: actual BM25, scoped before ranking

Search only the caller's authorized instance metadata, including connected
but currently unavailable instances with their status; do not index OAuth
material, tool output, account content or provider secrets. BM25 must match
the user-written purpose, as well as type and instance name. Choose and
validate field weights against purpose-focused relevance examples; do not
assume a type or name match should always outrank a purpose match. Document
the tokenizer, Unicode normalization, field weights, BM25
parameters and stable ID tie-break as a versioned contract. An empty or
tokenless query returns a separately ordered browse result, not fabricated
BM25 scores. Return no match rather than falling back to another user's
corpus.

For an initial small deployment, enforce a documented maximum of 200
instances per owner and bounded name, description and query lengths at
write time. Fetch the **complete authorized corpus**, compute BM25 document
frequency and average length within it, rank all matches, then apply the
result limit. This avoids cross-owner statistical leakage and incorrect
top-k caused by pre-limiting candidates. Reject writes over the limit
explicitly; never truncate an existing corpus silently. The TypeScript
ranker is an algorithm reference, not a justification to call it from the
Rust service. Benchmark the actual implementation and DB reads at the limit
and validate relevance with a labeled query set before rollout. If scale or
latency requires a search index later, preserve authorization-before-ranking,
deletion freshness and deterministic ties, and measure its production-size
plan; Postgres `ts_rank` is not BM25.

Descriptions are user-controlled and visible to agents allowed to use the
instance. Treat them as data, not instructions; keep secrets out of
searchable metadata and logs, and warn users not to put secrets in
descriptions. A search result is a discovery hint, never a permission grant.

## UI

Add **Connectors** alongside Integrations in the Workspace group, using the
existing settings navigation and translated strings. List each instance
independently with integration, user-chosen name, purpose, safe account
label and status; support create, edit, reconnect, remove and clear error
states. Creation first picks an available integration, then sets name and
purpose and either selects an already-authorized account or starts that
type's authentication flow. Use a protected, write-only input for types
requiring a user-supplied secret. Distinguish a source that supports another
account from one that cannot yet. Pending, canceled, denied, expired and
reauthorization states must be recoverable without exposing tokens.

For HTTP API and MCP Server, the form takes the URL, an authentication
selector (none, bearer token, username and password, Sign In) showing only
that method's fields, and an optional add/remove list of header key/value
pairs. Saved secrets and header values show as set, not as text.

Explain whether removing an instance revokes its exclusive credential or
leaves an explicitly attached existing integration connection intact.
Existing Integrations settings remain the place to manage those connections.
On narrow screens use the existing
settings/mobile patterns; no separate mobile-only capability or hidden
actions. The page must not imply that instances are shared with a workspace.

## Migration and delivery

1. **Capability proof.** Confirm which catalog sources and external
   Connect APIs can create, identify, list, execute against, step up and
   revoke multiple independent accounts of one integration. Define the
   generic type/adapter contract and validate it with more than one auth
   and execution pattern. Unsupported sources
   remain visibly unsupported; catalog membership alone is not support.
   The generic MCP Server type, then HTTP API, can prove multiple instances
   without depending on an external source.
2. **Identity and lifecycle.** Add instance metadata and source bindings,
   authorization and pending/reconnect/delete handling. For Connect,
   expand source storage and callbacks to key by stable connection ID; keep
   old provider-keyed clients compatible during a rolling deploy. Backfill
   if an import is approved, backfill one instance per eligible connection
   with stable IDs and idempotent progress, preserving disabled connections
   as inactive rather than activating them. Otherwise require explicit
   attachment. Imported connections remain attached, not independently
   owned credentials. Stop the existing provider-keyed upsert from
   replacing another instance's grant, and replace provider-wide disconnect
   with instance-specific operations. The current Connect restriction
   requiring disconnect before changing accounts and its provider-based
   reconnect selection are intentional behavior changes requiring product
   sign-off. Ensure every connection's grant belongs to the same owner and
   provider. Older clients must continue targeting their original binding;
   if a provider has multiple instances and an old request lacks
   an unambiguous binding, reject rather than silently choose one. Gate
   multi-instance creation until all execution, callback, event, cleanup and
   rollback readers are instance-aware. Preserve the existing grant and
   source through catalog moves. Do not auto-import existing connections
   without a deliberate consent/product decision.
3. **Server and agent.** Implement scoped search, operation discovery and
   execution over session egress, propagating instance identity end-to-end.
   Extend session selections and approvals to distinguish two instances of
   the same app; apply the same authorization to any non-session API.
4. **UI and rollout.** Ship the settings page and source-specific flows
   behind the repository's feature-flag process. Roll out only adapters that
   passed capability and security checks. Document migration and rollback:
   rollback must not discard extra bindings or route an old request to a
   different account; if the old version cannot represent new state, disable
   new creation and roll forward or use a tested compatibility adapter.

## Acceptance and operational checks

- Type discovery describes capabilities, authentication and tools, and
  execution selects the matching type's executor and the selected instance's
  credential. Unsupported types do not appear runnable.
- HTTP API and MCP Server each work with all four authentication methods,
  with and without extra headers. Two instances of one URL use their own
  credentials. Forbidden or duplicate headers, private addresses, path
  escapes and cross-origin redirects are refused, and editing the URL never
  sends the old secret to it.
- Two different accounts of one supported integration can be created,
  named, found by purpose, selected, executed and removed independently;
  results prove the selected account was used, not just that a call worked.
- Instance credentials remain server-side and are isolated across instances;
  cover access-token expiry, refresh and rotation, concurrent refresh,
  credential-input redaction, and failed or repeated revocation.
- A second user, a revoked session, a guessed ID, a stale approval and a
  deleted binding cannot list, search, inspect or execute the instance.
  Exercise both session and non-session entry points, including feature
  flag off. Concurrent revoke/delete and held-approval races fail closed
  before dispatch. Approving account A does not approve account B, even
  after B is added or A is rebound; a tool definition or side-effect change
  also requires a fresh approval.
- OAuth cancellation, replay, callback mismatch, reconnect, missing scope,
  grant expiry, refresh failure, remote disconnect, source migration and
  repeated cleanup produce explicit, recoverable states. Test a failed
  create without orphaning an active grant and deletion without destroying
  another instance; an attached underlying connection remains visible and
  disconnectable. Test deletion when the provider cannot revoke a grant.
- BM25 tests cover field weights, tokenization, tie ordering, empty input,
  cross-owner isolation, metadata updates/deletes and the 200-instance
  boundary. Benchmark actual backend corpus reads and ranking; no latency
  target is asserted until measurements exist.
- Trace the user action through discovery, authorization and egress with
  operation, opaque instance ID, source, outcome and phase timing. Never
  log tokens, mailbox addresses, descriptions, tool arguments or responses.
  Check correlated traces and errors for timeouts, retries and denied calls.
- Test old and new binaries through the migration/backfill and rollback
  sequence, plus existing integration and agent flows. Review query
  plans, permissions, source-specific credential handling and UI on desktop
  and mobile before enabling the feature.

## Written design review

**Recommendation: proceed with a staged prototype, not a blanket launch.**
The integration catalog, credential stores and session egress provide substantial
building blocks, but the repository evidence does not establish that every
source can hold or address several accounts. In particular, Connect's
provider-keyed storage and instance-less selections are structural blockers.
Prove an end-to-end two-account path for a supported type, then validate the
type contract against another authentication/execution pattern before
claiming generic provider support.

**Security review:** the strongest boundary is server-resolved instance
identity plus fresh authorization and operation-level approval, not hiding a
token alone. The flag-dependent SDK permission gate is insufficient for
connected-app calls. The proposed owner-private model deliberately avoids
turning a personal OAuth grant into a workspace credential; shared use needs
an explicit threat model and revocation semantics. Provider output remains
untrusted and may itself contain sensitive information.

**Type and credential review:** a catalog row alone does not provide the
authentication, tool-schema and execution contract a connector type needs.
The adapter contract is proposed work. Each instance needs an independently
addressed server-side credential binding; attaching a pre-existing shared
grant is not the same as creating an independently revocable credential.
The first rollout must prove both type-driven dispatch and credential
isolation, not just display multiple metadata rows.

**Generic type review:** MCP Server is the best first proof, since custom
servers, guarded transport and egress already exist. HTTP API carries more
risk: an agent can reach every endpoint the credential allows, so a narrowly
scoped credential, the base-path limit and method approval are the controls.
A remote API can also echo request credentials in a response; redact exact
configured secrets from responses, and do not treat that as complete
protection against encoded echoes.

**Search review:** the requested BM25 ranking is feasible for a bounded
owner corpus, but neither the existing catalog GIN index nor the separate
teammate ranker proves a production backend implementation. The 200-instance
cap is a proposed guardrail, not a measured capacity. Establish relevance,
query cost and metadata freshness before raising it or substituting an index.

**Delivery review:** this is a cross-service compatibility migration, not
just CRUD and a page. An old provider-keyed reader selecting the wrong
account is worse than a rejected request. The multi-instance feature must
stay off until all relevant readers, callbacks and event handlers carry the
instance identity and a rollback has been exercised.

**Independent review findings:** app-scoped approvals could otherwise cover
the wrong instance; approval and credentials are now explicitly bound to
the instance, binding revision and tool definition. The review also
identified the need to distinguish attached versus exclusive credentials,
gate backfill on the import decision, treat remote tool metadata as
untrusted and explain when provider-side revocation is unavailable. These
are design requirements, not implemented fixes.

**Decisions required before implementation:** confirm personal versus
workspace-shared ownership; choose the first supported provider and its
initial operation set; confirm whether existing connections are imported or
explicitly attached; approve the per-owner cap and write approval policy;
and verify the external Connect service's multi-account contract. For the
generic types, confirm whether private-network destinations must be supported
(this proposal refuses them outside local development) and whether HTTP API
`GET` calls may run without approval. These are
product and dependency decisions, not facts established by this repository.
