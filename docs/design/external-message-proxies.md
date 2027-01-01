# Proxies for external message connections

**Status: proposed, not implemented.** The self-hosted source described by
[Self-hosted Macro](../architecture/self-hosted.md) is not in this branch.
WhatsApp code here is upstream; Telegram and Support are documented from the
self-hosted build. Verify the actual source and provider dependencies before
implementation. In particular, do not infer working Telegram proxy support
from the architecture documentation.

## Goal

Give each WhatsApp or Telegram connection an optional, dedicated egress
configuration. With no proxy selected, behavior stays as it is today. A
selected proxy carries the connection's provider traffic during linking and
afterwards. A user can register an existing proxy or provision a managed
relay, then assign it while connecting or to an existing connection.

This is per linked account, not per chat, message, workspace-wide process or
service replica. Proxies may be used by more than one connection only when the
operator explicitly chooses them; a dedicated proxy does not imply a dedicated
or stable exit IP. A proxy provider can rotate addresses. The relay provider
may also change the egress IP and country.

## Current boundaries

WhatsApp and Telegram have separate session services. Each holds a leased
account and owns its provider connection. DSS handles account controls and
persists intent; the services communicate through rows and notifications, not a
session-service HTTP API. WhatsApp has a per-client `Dialer`, but the checked-in
port does not implement proxies. Its media client and profile-picture HTTP
client are separate from the websocket dialer. Telegram uses `grammers` and
MTProto; its actual networking and media paths must be inspected in the
self-hosted source.

External personal accounts and Support connections have distinct owners and
authorization. Support has multiple named connections; do not assume one
account per provider or conflate a Support connection with a personal account.
The [WhatsApp](../architecture/whatsapp-linked-devices.md#ownership-and-fencing)
lease epoch and the
[Telegram](../architecture/telegram-linked-accounts.md#processes) lease and
timed hold already prevent simultaneous owners; proxy changes must preserve
them and existing send-dispatch and consent fences.

## User experience

Add **Proxies** to settings, with a list of name, masked endpoint, country,
type, health, assigned-connection count and provenance. Show connection
identities only to authorized connection managers. Register with a name and URL
including scheme, host, port and optional credentials. Support `http`, `https`
and `socks5` only once each protocol is implemented and tested
end to end for the selected provider. Parse credentials as URL components,
including percent-encoded characters and IPv6 hosts. Reject paths, queries,
fragments, unsupported schemes, missing hosts or ports, and oversized input.
Do not silently rewrite protocols.

Registration and checks make outbound connections to user-supplied endpoints.
Treat them as an SSRF boundary: resolve and validate every address actually
connected to, including after DNS changes, redirects and retries; prohibit
metadata, loopback and link-local destinations. Default to publicly routable
proxy endpoints. If a self-hosted operator needs private-network proxies,
require a separately configured administrator-controlled network allowlist,
never a per-user bypass. Apply the same restrictions to relay endpoints and
deployment inputs. Do not follow redirects to unvalidated destinations.

Country and type (`mobile`, `residential`, `data center`, or `unknown`) are
optional and editable. Show whether each value was supplied by the user or
inferred, plus the time and exit IP observed by the last successful check.
Inference is advisory, never a condition for connecting. A missing, ambiguous,
contradictory or stale result stays unknown; never present a guess as fact.

Add **Deploy relay** with provider-specific forms:

| Provider | Inputs | Result |
| --- | --- | --- |
| Cloudflare | Account ID, API token, Worker name | Managed relay and a proxy entry after verification |
| Deno Deploy | Organization token, organization/domain, app name | Managed relay and a proxy entry after verification |

Show the requested resources, permissions, likely provider charges, region/IP
limitations and ownership before an explicit deploy action. Credentials are
write-only. Show progress, failure and retry/cleanup actions, not a successful
proxy while deployment is still pending. Never automatically overwrite an
existing Worker or app with the same name.

In the External connection flow, offer **Direct (default)** and proxies the
user owns or can use through a share before starting WhatsApp pairing or
Telegram login. On each connected account's controls show its current route
and allow changing it or choosing Direct. Offer the equivalent control for an
authorized human managing a Support connection, including before pairing.
Changing the route warns that the connection will briefly reconnect; pending
work follows the normal send semantics. The UI shows desired versus active
route and failures, rather than
claiming a change is active immediately. Make selection and error recovery
usable on mobile as well as desktop; linking restrictions remain unchanged.

## Registration and classification

To find the *exit* IP, send an IP-discovery request through the registered
proxy or relay, not from DSS's ordinary network and not to the proxy hostname.
For managed relays, explicitly allowlist one fixed IP-discovery destination and
port as a diagnostic exception to the provider-only tunnel policy below.
Keep tunnel authentication and connection-time address validation in force;
callers must not be able to supply arbitrary discovery destinations.
Enforce a short timeout and bounded response, and do not forward user tokens or
other headers. An optional IP intelligence lookup then uses that observed IP.
For example, [IPinfo's Max API](https://ipinfo.io/developers/max-api)
documents carrier, hosting and residential-proxy signals; a basic `/json`
response is not guaranteed to include all three categories. Capability and
licensing depend on the chosen service and plan. Do not equate an ISP ASN
with a verified residential proxy or overwrite an explicit user choice.

Lookup failure, an unavailable token, rate limiting, a changing exit IP or
conflicting signals must not prevent manual registration. Report that the
check failed or the classification is unknown; do not substitute the server's
own IP or a previous result as a fresh observation. Treat the observed IP and
its metadata as potentially sensitive: disclose the third-party lookup, send
only the IP needed, set retention, and avoid logging either the IP or endpoint.
Rechecking is explicit or bounded and never changes a manual override.

## Authorization, storage and API

This proposal places proxy records, ownership, sharing, credentials and relay
provisioning in Rails; verify this boundary against the self-hosted source
before implementation. The checked-in architecture assigns account controls
and persisted route intent to DSS. Keep session services responsible for
provider transports. Define the Rails-to-DSS assignment handoff against the
self-hosted source before implementation.

A proxy belongs to the user who registered it or provisioned its relay. The
owner may keep it private, share it with specific people, or share it with a
team workspace. Sharing grants read-only metadata and lets an authorized human
recipient select the proxy only for connections they may manage. Only the
owner can change proxy metadata, endpoints, credentials, relay resources or
sharing, or delete the proxy; recipients cannot share it onward. A Support
assignment requires a workspace share and existing Support
connection-administration authorization. A shared chat alone does not grant
proxy access.

Recheck the owner/share and target connection authorization when assigning;
inaccessible IDs return the normal non-disclosing error. Programs cannot
manage proxies or read credentials. Share revocation or loss of connection
authorization blocks new assignments and invalidates affected routes through
the route-generation flow below. Close their active transports and keep them
disconnected until an authorized human explicitly chooses Direct or another
eligible proxy; never silently reroute.

Use a provider-neutral proxy domain in Rails with typed registration,
sharing, assignment-authorization, verification and relay-provisioning use
cases. Keep proxy authorization and lifecycle decisions there, HTTP adapters
thin, and database, KMS and provider calls behind ports. Store opaque IDs,
owner, share grants,
name, protocol, sanitized address, metadata and desired configuration version.
Each route assignment records the owner or share grant that permits it.
Encrypt URL credentials and relay access secrets with the existing KMS
abstraction, bound to proxy ID, owner and purpose. Only owner-authorized Rails
operations may change secrets; session services receive credentials only for
assigned accounts, and shared users never receive them. Neither list nor
detail responses return credentials, even to the owner; edits explicitly
replace or retain them. Never put full URLs, passwords, provider tokens,
pairing material or account identifiers in logs or traces.

Cloud provider deployment tokens are needed only for a deployment operation:
do not persist them by default. If a durable asynchronous deployment needs a
retry, use short-lived encrypted storage with a defined expiry and erase it
after completion, cancellation or expiry; ask for the token again afterwards.
Do not use the long-lived relay authentication secret as the provider token.

Use the repository's existing API/schema generation and human-only patterns.
Connect accepts an optional proxy ID; omitted means Direct. Persist selection
atomically with the new or resumed pairing/login before the session service can
connect. A resumed attempt with a different requested route must be explicitly
changed or rejected, never silently reuse the wrong route. Account responses
expose only authorized proxy ID/name, desired/active versions and sanitized
status. Manage assignments with a human-initiated, connection-authorized,
version-checked operation. Reject deletion of an assigned
proxy until each connection is explicitly moved to Direct or another eligible
proxy by an authorized connection manager. Credential or
endpoint rotation increments the proxy version and reconnects all affected
accounts; display their count before confirmation.

## Connection and failure semantics

The session service reads a consistent account assignment and proxy version
under its lease. It constructs per-account transports; do not mutate a
process-global proxy or accidentally route other accounts. For WhatsApp this
includes the websocket, media uploads/downloads and profile pictures, plus any
other provider-directed HTTP requests found in the implementation. For
Telegram it includes login, every data-centre connection and migration, media,
reconnect and logout. Internal Macro services, KMS and database traffic are not
sent through the external proxy. All DNS needed for provider destinations must
follow the selected proxy protocol's remote-resolution semantics; do not leak
provider destination lookups through the host resolver when proxied.

An assignment change increments an account route generation transactionally and
signals its lease holder. The holder stops initiating new provider work,
closes or cancels old transports, and only then connects with a fresh
configuration snapshot. Report the active generation only after the new
transport is established. Stale notifications, late connection results and
in-flight retries cannot restore the old route. Re-read desired state on
startup, lease takeover, reconnect and notification loss. Respect Telegram's
hold when changing routes or transferring leases. Existing consent and
dispatch fences still apply: an interrupted already-dispatched send remains
`unknown`, not retried just because the route changed.

When a selected proxy is unreachable, rejects credentials, fails DNS/TLS, or
KMS is unavailable, the account stays disconnected or degraded and retries
with bounded backoff. **Never fall back to direct egress** without an explicit
authorized change to Direct. Preserve linked-device and session keys on
ordinary proxy or KMS failures; do not turn an outage into a logout. Expose a
safe failure category and retry control. On Direct, retain current networking
and failure behavior. Apply the same rule to relays, pairing, background
downloads and logout, including after a restart.

## Managed relay design and feasibility gate

The managed relay is not assumed to be a conventional `http://` or `socks5://`
proxy. Use a distinct, versioned relay transport: the session service
authenticates over TLS to a deployed endpoint and multiplexes or opens bounded
bidirectional streams for allowed provider destinations. The relay opens the
outbound connection; provider TLS or its own end-to-end protocol remains
between the client and provider. Never intercept TLS. Bind the relay to an
explicit provider destination/port policy, enforce limits and timeouts, and
authenticate every tunnel. Protect against DNS rebinding and private, loopback,
link-local and metadata destinations at connection time; no arbitrary open
proxy. If provider endpoints change, update the policy deliberately. Revoke
relay access on deletion and never expose its access secret in the UI.

[Cloudflare's TCP API](https://developers.cloudflare.com/workers/runtime-apis/tcp-sockets/)
supports outbound sockets subject to restrictions; its
[inbound connect handler](https://developers.cloudflare.com/workers/runtime-apis/handlers/connect/)
requires Spectrum and does not turn an ordinary Worker URL into an HTTP
CONNECT proxy. A Worker URL therefore needs an explicitly implemented and
tested tunnel protocol, not a synthetic proxy URL. Cloudflare plan, resource,
connection duration, egress and port restrictions may limit it.
[Deno Deploy runtime documentation](https://docs.deno.com/deploy/reference/runtime/)
describes networking and WebSockets, and its
[deployment CLI](https://docs.deno.com/runtime/reference/cli/deploy/) describes
organizations and apps. Verify the current deployed runtime, supported
deployment API, token permissions, regions and connection limits; do not
assume an organization domain alone identifies a deployable app or grants a
stable exit. Neither provider is promised until a real end-to-end test proves
that long-lived WhatsApp websocket and Telegram MTProto streams, media paths,
timeouts and reconnects work under the intended plan.

Deploy with least-privilege, scoped credentials, a unique ownership marker and
idempotency key. A persisted operation tracks creating, deploying, verifying,
ready, failed and cleanup-required states. Perform provider calls outside DB
transactions; retry safely after crashes and reconcile resources created before
a lost response. Verify authenticated connectivity and the supported transport
through the new relay before atomically registering it. Report partial failures
and orphaned resources for retry or explicit cleanup; delete only resources this
operation demonstrably created. Deleting a proxy and deleting its remote app
are separate, confirmed operations. Never store or echo provider tokens in
errors.

## Rollout and acceptance

1. Inspect the actual self-hosted source and prove transport coverage and
   Cloudflare/Deno feasibility. If a relay platform cannot support a provider,
   show it as unsupported rather than offering a broken configuration.
2. Ship additive storage and readers first, with encrypted credentials and a
   nullable assignment. Existing rows remain Direct. Then enable management,
   session-service support and assignment behind a declared feature flag.
   The services themselves enforce the gate for new assignments.
3. Before rollback, stop new assignments and explicitly move every affected
   account to Direct or keep a compatible reader and relay; never roll back to
   a binary that silently ignores a persisted proxy. Keep credentials and
   compatible readers until all active assignments and queued deployments are
   drained.

Acceptance requires tests using fake proxies and provider servers, not real
accounts: no assignment preserves current egress; two accounts can use
different proxies; linking and existing connections use the chosen route for
all traffic; proxy failure never falls back to Direct; authentication,
remote DNS, media, logout, reconnect, updates, crash/lease takeover and
Telegram hold behave correctly. Cover concurrent assignment/rotation/deletion,
revoked permissions, stale results and dispatched sends. Verify plaintext
credentials and tokens are absent from API responses, logs and telemetry.
Check mobile and desktop selection and failed/degraded states. Exercise
deployment retries, collision protection, partial cleanup and failed
verification with provider fakes, followed by explicitly authorized real
provider integration tests before offering managed deployment. Include
blocked-address and DNS-rebinding cases for registration, checks and relay
traffic.

Trace management and reconnection as correlated flows using opaque account,
proxy and operation IDs, route generation, transport kind, phase duration and
safe outcomes. Never record URLs, exit IPs, credentials, provider tokens,
pairing data or message content. Alert on sustained route failures without
exposing secrets.
