# Connectors

A connector is a person's named, described way to reach an outside system. It
holds or borrows a credential, and agents call the system through it without
seeing that credential. The code calls it a *connector instance*. The design and
how it differs from its proposal are in
[the design](../design/workspace-connectors.md); how to use the settings page is
in [Settings](../agent-guide/settings.md#connectors--appsettingsconnectors).

Two older features are separate and have their own storage: the app catalog
behind Settings → Integrations ([catalog runbook](../runbooks/connector-catalog.md))
and custom MCP servers added by URL ([below](#custom-mcp-servers)).

## Where things are

| Part | Where |
| --- | --- |
| Types, validation, search, OAuth, approval rules, ports | `crates/integrations/connector_instances/core` |
| Routes, wire bodies, refusals of programs and scoped credentials | `crates/integrations/connector_instances/inbound` |
| Postgres, sealing, the HTTP and MCP executor, account sources, AWS signing | `crates/integrations/connector_instances/outbound` |
| Composition | `services/document_storage_service/src/connectors.rs` |
| Asking the person after a program ends | `crates/ai/code_mode/agent_code_mode/core/src/connector_approvals.rs`, `services/agent_harness_service/src/code_mode/connector_approvals.rs` |
| Programs | `macro.connectors` in `packages/sdk/src/entities/connectors` |
| Settings page | `apps/web/src/features/settings/connectors` |
| Approval card | `apps/web/src/features/block-agent/components/connector-approval-card.tsx` |

Tables: `connector_instances`, `connector_instance_grants` and
`connector_instance_pending_approvals`.

## Types

The eight types are fixed in code (`core/src/models.rs`), not read from the
catalog.

| Type | Requests go to | Credential |
| --- | --- | --- |
| `http` | The instance's base URL | Entered by the person |
| `mcp` | The instance's URL, MCP over Streamable HTTP | Entered by the person |
| `azure` | `https://management.azure.com` | Attached account |
| `aws` | `https://{service}.{region}.amazonaws.com`, or `https://{service}.amazonaws.com` for `iam`, `cloudfront`, `route53` and `organizations` | Attached account; Macro signs each request |
| `gmail` | `https://gmail.googleapis.com/gmail/v1/users/me`, `GET` and `HEAD` only | Attached account |
| `azure_devops` | `https://dev.azure.com` | Attached account, or its own device-code sign-in |
| `m365` | `https://graph.microsoft.com/v1.0` | Attached account, or its own device-code sign-in |
| `github` | `https://api.github.com` | Attached account, or its own personal access token |

Every type but `mcp` has one tool, `request`. An `mcp` instance has its
server's own tools, read from the server each time they are listed.

## From agent to provider

```
program (macro.connectors) ──▶ document-storage-service /connector-instances
                                 1. scope and caller checks
                                 2. read the row and its credential together, owner-scoped
                                 3. refuse if disabled; validate the tool and its params
                                 4. a program's call that is not a read needs a grant
                                 5. resolve or renew the credential, check the binding again
                                 6. send through the address-guarded client
                               ──▶ provider
```

`ConnectorInstancesService::callable` does steps 2 to 5 for both `execute` and
`stream`. If the binding moved while a credential was resolved, a program's call
is judged again from step 2, three times at most. Calls do not pass through the
session egress proxy.

The provider's status and body come back unchanged, including its 4xx and 5xx,
except that the call's secrets are masked where they appear in the body. Masking
covers the plain value and common JSON spellings. It is a safeguard and does not
catch every encoding. An MCP call returns the server's JSON-RPC reply as the body.

## Routes

All are under `/connector-instances` on document-storage-service.

| Route | Does | Programs |
| --- | --- | --- |
| `GET /types` | Every type, whether this deployment offers it, and the OAuth redirect URI | Yes |
| `GET /types/{type_id}/accounts` | The caller's connected accounts of the type and which connector uses each | No |
| `GET /?q=&type=&limit=` | Search, or list by name without `q` | Yes |
| `POST /` | Create | `http` and `mcp` without `oauth` only, created disabled |
| `GET /{id}` | Read | Yes |
| `PATCH /{id}`, `DELETE /{id}` | Change, remove | No |
| `GET /{id}/tools` | The instance's tools with their argument schemas | Yes |
| `POST /{id}/execute` | Run a tool and collect the answer | Yes, with approval |
| `POST /{id}/stream` | Run a tool and pass the answer through as it arrives | Yes, with approval |
| `POST /{id}/oauth/authorize`, `POST /oauth/callback` | Start and finish an OAuth sign-in | No |
| `POST /{id}/sign-in`, `POST /{id}/sign-in/poll` | Start and poll a device-code sign-in | No |

Errors are `{message, code}`. The codes are in `ConnectorErrorCode`
(`inbound/src/dto.rs`).

## Who may do what

- **Owner only.** Every query filters by the owner. Someone else's connector
  answers 404, as a missing one does. There is no sharing with a team.
- **The person** is their own session in the app. Everything else that acts as
  them is a program: an agent, a routine, an MCP client, and a script with their
  API key or API token (`by_program` in `macro_authorization_inbound`).
- **Programs** may search, read and call connectors. They may
  not change, remove or sign in one, list accounts, or create one that uses an
  account or an `oauth` sign-in. They get 403 `program_not_allowed`.
- What a program creates stays disabled until the person turns it on. A disabled
  connector sends nothing, not even to list tools or fetch a token.
- **Scoped credentials** (a session that sends nothing, a dry run, an artifact
  page) and account managers are refused on every route.

## Approvals

The rules are in `core/src/approvals.rs`. They apply whatever the
`enable-agent-permissions` flag says. The person's own requests never ask.

A program's call passes as a read only when it is `GET` or `HEAD`, has no body,
and its query, the base URL's included, has no `$http…` key, no `action` key and
no GraphQL mutation. An AWS call that names an operation is never taken for a
read, and no MCP tool call is, whatever the server says about the tool.
This is a heuristic: an API that changes something on another `GET` is taken for
a read.

Any other call needs a grant that matches:

- the person, and the conversation (a subagent's run shares its delegating
  session's);
- the connector and its `binding_revision`;
- the tool and the action. The action is the HTTP method, or `call` for MCP. For
  AWS it also names the service, the operation, and the account and role the call
  gives.

| Grant | Covers |
| --- | --- |
| Once | The exact request (SHA-256 of tool and params), one time, within 10 minutes |
| Session | Every later call with the same tool and action on that connector in the conversation |

An AWS call whose operation cannot be known for certain can only be approved
once. Without a grant the call is not sent, answers 409 `approval_required`, and
is recorded with a preview; a run records at most five. Code mode asks about them
after the program ends ([the gate](agent-permissions-gate.md#connector-calls)).

With no agent session behind the program, nobody can be asked and the answer is
403 `approval_unavailable`. That is the case for a routine's code steps, for a
script with an API key, and for MCP clients outside a managed session.

Approvals cover calls made through a connector. The temporary credentials of
`macro.aws` and `macro.azure` are a separate feature.

### What voids an approval

`binding_revision` advances in the same write as any change to what the
connector reaches or acts as:

| Change | Voids approvals |
| --- | --- |
| Base URL, authentication kind, header name, username, OAuth settings | Yes |
| A new secret or token, even with the same URL and authentication | Yes |
| An extra header added, removed or given a new value | Yes |
| Another attached account | Yes |
| A new OAuth or device-code sign-in | Yes |
| A new key or sign-in of the attached AWS or Azure connection | Yes |
| Name, purpose, turning it off or on | No |
| An automatic token refresh | No |

This includes an approval still being waited on. The card stays up, but
answering it grants nothing once the revision has moved, and the agent is told
that the connector changed. A request already sent to the provider is not
recalled.

## Credentials

- **Sealing.** Secrets, tokens, extra header values and pending sign-in codes are
  sealed with the KMS key `CONNECTORS_KMS_KEY_ID` names. The encryption context
  holds the owner and the connector id, so a sealed value opens only for its own
  row. Reads return `hasSecret` and `headerNames`, never a value.
- **Attached** connectors store no credential. They ask the integration for
  exactly the account they name, on every call. If that account is gone or was
  replaced, the call is refused, never sent as another account.
- **Exclusive** connectors hold their own sign-in, deleted with the row. Signing
  in again must be as the same account.
- One account can back one connector per type and owner.
- **Moving a secret.** Changing the base URL, authentication kind, header name,
  username, token URL, authorization URL or client ID requires the secret again.
  Changing the base URL also requires every extra header value again.
- **Removing** a connector deletes its row, grants and waiting calls. Macro does
  not revoke anything at the provider.

### OAuth

`oauth` is the authorization code flow with PKCE (S256). `client_credentials` has
no sign-in. Both take their endpoints from the person; nothing is discovered, for
`mcp` either. A sign-in must finish within 10 minutes, by the person who started
it, and its response works once.

A token within 5 minutes of expiry is renewed before use. One caller renews at a
time; the others wait for its result. A refused refresh token is dropped and the
connector reads as needing a sign-in. Any other failure keeps it.

## Network rules

Base URLs and token URLs must be `https`. Hosts are checked when saved and again
on the address actually connected to. Outside local development only public
addresses are allowed; a stack that sets `MACRO_SELFHOST_PUBLIC_ORIGIN` counts as
outside. The authorization URL is opened by the browser, so only its form is
checked.

The agent supplies a path, never a host. The path is appended to the base path,
and `..` is refused however it is encoded. Only `if-none-match`, `range` and
`content-type` are forwarded from a call, and `x-amz-target` for AWS.

Redirects:

| Request | A redirect is |
| --- | --- |
| `http` and account types | Not followed. The agent gets the 3xx status and body |
| `mcp` | Not followed. During the handshake or tool listing it is `upstream_error`; on a tool call the agent gets the 3xx |
| OAuth token request | Not followed; `upstream_error` |
| Custom MCP server, connected to by Macro itself | Followed only for 307 and 308 to the same origin, 10 at most, through the guarded resolver |
| Custom MCP server, through session egress | Not followed; returned to the caller |
| Custom MCP server's OAuth requests | Not followed |

So an `mcp` connector needs the server's final URL, trailing slash included.

## Search

`search` in `core/src/service/search.rs` ranks with BM25 (`k1` 1.2, `b` 0.75)
over the owner's connectors alone, after any type filter. Fields are weighted:
purpose 3, name 2, type 1. Text is lowercased and split at anything that is not
a letter or digit. Ties go by name, then id. The result limit applies after
ranking. A query without words lists everything by name.

## Limits

| What | Limit |
| --- | --- |
| Connectors per person | 200 |
| Name, purpose, tool name | 100, 1,000 and 200 characters |
| Extra headers | 20, and 16 KiB together with their names |
| `execute` | 60 s, body cut at 1 MiB with `truncated` |
| `stream` | 5 minutes, ends with an error past 64 MiB |
| Connecting; one token request | 10 s; 30 s |
| MCP tool listing | 10 pages, 60 s in all |
| Listing one integration's accounts | 5 s |

Code mode also stops a program after 30 seconds. Connectors add no rate or
concurrency limit of their own.

## Configuration

There is no feature flag. Settings are read by document-storage-service.

| Setting | Effect |
| --- | --- |
| `CONNECTORS_KMS_KEY_ID` | Turns connectors on. Unset, no route is mounted and the settings page is hidden |
| `FRONTEND_ORIGIN` | Offers `oauth`, returning to `/app/connectors/oauth/callback` on that origin. Unset, `oauth` is not offered |
| `AZURE_ACCOUNTS_KMS_KEY_ID` | Offers `azure` |
| `AWS_ACCOUNTS_KMS_KEY_ID` | Offers `aws` |
| `M365_CLIENT_ID`, `M365_TENANT_ID`, `M365_KMS_KEY_ID` | Offer `m365` |
| `AZURE_DEVOPS_CLIENT_ID`, `AZURE_DEVOPS_TENANT_ID`, `AZURE_DEVOPS_KMS_KEY_ID` | Offer `azure_devops` |

`gmail` and `github` are offered wherever connectors are on. The connector key
should be used for nothing else.

## Custom MCP servers

Servers added by URL under Settings → Integrations are rows of `mcp_servers`, one
per person and URL. They were not moved to connectors and work as before.

Besides OAuth or an API key, a server can have up to 16 static request headers
(`crates/integrations/integrations/core/src/server_headers.rs`), each value at
most 4,096 bytes. Headers the transport sets itself are refused.

- The values are AES-256-GCM encrypted in `mcp_servers.headers` and never
  returned.
- They go with every request to that server, but not to its OAuth endpoints.
- An `Authorization` header is left out when the request already carries a
  bearer token.
- Adding the same URL again with headers replaces the whole list and keeps the
  sign-in. Adding it with neither a key nor headers changes nothing.

Their calls go through session egress and follow its approval rules, not the ones
above.
