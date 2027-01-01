# Workspace connectors

**Status:** built, with differences from the proposal listed below. How the
running system works, with its routes and limits, is in
[Connectors](../architecture/connectors.md).

## Outcome

A person creates any number of **connector instances** under Settings → Workspace
→ Connectors. Each has a **type**, a name, a purpose and its own credential. An
agent searches them by purpose, reads one's tools and runs a tool. The server
picks the credential; the agent never receives it.

```text
connector type (fixed in code): address, authentication, tools
        |
Connector instance A ----> credential A
Connector instance B ----> credential B
        ^
        | search -> pick an instance -> list its tools -> execute
      Agent ------> document-storage-service -> provider
```

"Workspace" is only the settings group. An instance belongs to the person who
made it, and an agent uses it with that person's access.

## Design

### Types

There are two generic types, `http` and `mcp`, where the person enters an address
and a credential. Six more act as an account at a fixed address: `azure`, `aws`,
`gmail`, `azure_devops`, `m365` and `github`. All are used the same way. Every
type but `mcp` has one tool, `request`, which sends one HTTP request. An `mcp`
instance has its server's tools.

`gmail` is read only for every caller, because a raw send would bypass Macro's
review of outgoing mail.

### Identity and credentials

The instance id selects the credential, never the type or an app name. Each
instance is bound to one credential in one of two ways:

- **Attached** uses an account connected in Integrations. Removing the instance
  leaves that account connected.
- **Exclusive** holds a credential made for this instance, deleted with it.
  Azure DevOps, Microsoft 365 and GitHub offer this because Integrations keeps
  only one account of each per person.

Two instances of one owner cannot use the same account of a type.

A `binding_revision` counts changes to what the instance reaches or acts as.
Approvals name the revision they were given for, so a changed instance asks
again.

### Calls

The agent gives an instance id, a tool name and arguments. It cannot give a host,
a credential or a header the instance sets. The server checks the owner, the
state of the instance, the arguments and the approval on every call, then sends
the request through a client that refuses non-public addresses and follows no
redirect.

The provider's answer is passed through instead of being mapped to Macro's own
errors, so the agent reads the provider's own status and message.

### Approvals

Reads pass. Everything else a program calls needs the person's approval for that
one instance: once for the exact request, or for the conversation. A refused call
is recorded, the program ends, and then the person is asked. An approved call is
not sent automatically; the agent sends it again. This runs in document storage,
so it does not depend on the agent permissions flag or on how the program was
started.

### Search

Ranking is BM25 over the caller's own instances, computed in memory. The limit of
200 instances per person is what makes reading and ranking the whole set on each
search reasonable. Purpose weighs most, then name, then type.

## Proposal against implementation

Paths are relative to `crates/integrations/connector_instances` unless they start
at the repository root.

| Proposal item | Status | What the code does |
| --- | --- | --- |
| Instances private to their owner | Implemented | Every query filters by `user_id`; another owner's id answers 404. `outbound/src/lib.rs`, `inbound/src/error.rs` |
| One type per catalog integration, through an adapter registry | Differently | Eight types fixed in code, six of them integrations. The picker lists other integrations as not supported. `core/src/models.rs`, `apps/web/src/features/settings/connectors/type-choices.tsx` |
| Generic HTTP API type | Implemented | One tool, named `request` instead of `http_request`. `core/src/models.rs` |
| Generic MCP Server type | Implemented | Streamable HTTP; `tools/list` and `tools/call` on the server. `outbound/src/lib.rs` |
| Many instances per type, also for one URL | Implemented | Rows are keyed by id; only the name is unique per owner. `crates/macro_db/macro_db_client/migrations/20261228120000_create_connector_instances.sql` |
| None, bearer, username and password, OAuth sign-in | Implemented | `none`, `bearer`, `basic`, `oauth`. `core/src/service.rs` |
| API key in a named header as "none" plus an extra header | Differently | A separate `header` kind; the extra-header way also works. `core/src/models.rs` |
| Client credentials out of scope | Differently | Built as `client_credentials`. `core/src/service/oauth.rs` |
| Authorization code with PKCE; state bound to owner, instance and attempt | Implemented | S256, 10 minutes, single use, refused if the instance changed meanwhile. `core/src/service/oauth.rs` |
| MCP OAuth by discovery and client registration | Not implemented | `mcp` takes the same typed endpoints and client ID as `http`. `core/src/service/oauth.rs` |
| Extra headers: secret, names only, keep, replace or remove by name | Implemented | `core/src/service/headers.rs` |
| 20 headers, 16 KiB; reserved, `Authorization` and duplicate names refused | Implemented | Method-override headers are refused too. `core/src/service/headers.rs` |
| No request headers from the agent | Differently | `if-none-match`, `range` and `content-type` are forwarded, plus `x-amz-target` for AWS. Any other is refused. `core/src/models.rs` |
| HTTPS and public addresses, checked on the address connected to | Implemented | Also on self-hosted stacks. The authorization URL, opened by the browser, is checked for form only. `outbound/src/lib.rs`, `crates/platform/http/public_address/src/guarded.rs` |
| Paths cannot leave the base URL | Implemented | Encoded `..` is refused and the final origin and path are compared. `core/src/models.rs` |
| Redirects returned, not followed | Implemented | For `http`, `mcp` and token requests. Custom MCP servers keep their own rule. `crates/platform/http/public_address/src/guarded.rs` |
| A new destination needs the credential again | Implemented | Also the extra header values, when the base URL changes. `core/src/service.rs`, `core/src/service/headers.rs` |
| Attached and exclusive credentials | Implemented | Exclusive for `azure_devops`, `m365` and `github`; the other account types attach only. `core/src/service/accounts.rs` |
| Duplicate bindings refused | Implemented | Unique index on owner, type and account. `crates/macro_db/macro_db_client/migrations/20261230150000_connector_instance_accounts.sql` |
| An account is never silently swapped | Implemented | A missing or replaced account is refused. `outbound/src/accounts/` |
| Binding revision | Implemented | Advances also when only the secret or an extra header is replaced, and on a new sign-in. `outbound/src/lib.rs`, `crates/integrations/aws_accounts/outbound/src/connections.rs`, `crates/integrations/azure_accounts/outbound/src/lib.rs` |
| Encryption bound to owner and instance, with key id and version | Implemented | KMS envelope with both ids in its context. `outbound/src/lib.rs` |
| Serialized refresh; rotated tokens kept | Implemented | One renewer at a time; the write of new tokens is tried three times. `core/src/service/oauth.rs` |
| Lifecycle states | Differently | `active`, `disabled`, `reauthorization_required`, `unavailable`. No `pending` or `deleting`. `core/src/models.rs` |
| Conditional edits with a version or ETag | Partial | The server re-validates an edit when the row moved, but a client cannot send the version it read. `core/src/service.rs` |
| Deletion revokes at the provider, with retries | Not implemented | The row and its secrets are deleted at once. Nothing is revoked at the provider, and the dialog does not say so. `outbound/src/lib.rs` |
| Deleting one instance leaves other credentials alone | Implemented | `outbound/src/lib.rs` |
| Routes | Differently | One prefix, `/connector-instances`; search is `GET ?q=`; secrets go in create and change instead of a separate route; added routes for streaming, accounts and sign-in. The list is capped at 200, not paged. `inbound/src/router.rs` |
| Tool listing bounded, with schemas | Implemented | 10 pages of an MCP server's tools, then `truncated`. `outbound/src/lib.rs` |
| Arguments checked against the tool's schema | Partial | `request` params are validated. MCP arguments must be an object; the server checks the rest. `core/src/models.rs` |
| Agents cannot supply credentials or change instances | Differently | A program cannot change, remove or sign in one. It may create an `http` or `mcp` one with a credential it already has, which stays disabled until the person turns it on. `inbound/src/router.rs` |
| Execution over session egress | Differently | Programs call document storage through the SDK. The code gives no reason for the change. `packages/sdk/src/entities/connectors/request.ts` |
| Approval for writes on every entry point, flag or not | Implemented | Checked in the service for `execute` and `stream`; refused when nobody can be asked. `core/src/service.rs` |
| `GET` and `HEAD` are reads, MCP tools are not | Implemented | Stricter: a body, an `action` or `$http…` key, a GraphQL mutation or a named AWS operation asks. `core/src/approvals.rs` |
| The UI says that a `GET` may change something | Not implemented | Only the user guide says it |
| Approval scoped to instance, revision, tool and method | Implemented | For AWS also service, operation, account and role. `core/src/approvals.rs`, `outbound/src/approvals.rs` |
| Approval scoped to a fingerprint of the tool definition | Not implemented | No fingerprint is stored. A session approval goes by tool name. `core/src/approvals.rs` |
| Authorization checked again after a held approval | Implemented | The agent sends the call again, and it passes every check again. `core/src/service.rs` |
| Distinct errors | Partial | Invalid, not found, disabled, sign-in, approval, upstream and timeout have codes. Rate limits and missing scopes are the provider's own answer. `inbound/src/error.rs` |
| A timeout after sending is "outcome unknown" | Partial | It answers `upstream_timeout`; the SDK guidance tells the agent to read the state first. `packages/sdk/src/entities/connectors/namespace.ts` |
| Idempotency key | Not implemented | The request has only `tool` and `params`. A call is sent again only when an MCP server answers 404 for an expired session. `inbound/src/dto.rs`, `outbound/src/lib.rs` |
| Configured secrets masked in answers | Implemented | Also in streams and tool descriptions. `outbound/src/lib.rs` |
| BM25 over the owner's whole set, limit last | Implemented | Weights 3, 2 and 1 for purpose, name and type. `core/src/service/search.rs` |
| 200 instances per owner | Implemented | Counted under a lock, so concurrent creates cannot pass it. `outbound/src/lib.rs` |
| Settings page beside Integrations | Implemented | `apps/web/src/features/settings/connectors/connectors-page.tsx` |
| Warn against secrets in a purpose | Partial | The SDK guidance tells agents; the form does not. `packages/sdk/src/entities/connectors/namespace.ts` |
| Behind a feature flag | Differently | On when `CONNECTORS_KMS_KEY_ID` is set. `services/document_storage_service/src/connectors.rs` |
| Existing custom MCP servers attached as instances | Not implemented | They stay in `mcp_servers`, unchanged but for optional extra headers. `crates/integrations/integrations/core/src/server_headers.rs` |
| Connections imported only with consent | Implemented | Nothing is imported; the person picks an account. `core/src/service/accounts.rs` |
| Audit of state changes | Partial | Trace spans with the instance id, no audit record. `core/src/service.rs`, `outbound/src/lib.rs` |

## Not built

- Connectors for catalog apps, Outlook, IMAP, Slack, Linear, Notion and Granola.
- Connectors shared with a team.
- OAuth discovery and client registration for `mcp` instances.
- Revoking an authorization at the provider on removal. Revoke it in the
  provider's own settings.
- Detecting that an MCP server changed a tool after it was approved for a
  session.
- Idempotency keys and client-side edit preconditions.
- A move of existing custom MCP servers to connectors.
- OpenAPI import, mTLS, file uploads, and stdio or legacy SSE MCP transports.
- A labelled relevance set or a benchmark for search. Ranking has unit tests only.
