# Support management

Status: proposed; not implemented or approved for rollout.

## Summary

Add **Support**, a team-owned workspace for handling customer requests in Macro.
Requests arrive through WhatsApp, Telegram, or Azure DevOps Work Items.
WhatsApp reuses Macro's existing linked-device/session and external-chat
foundation, enhanced for a dedicated team-owned support account. Telegram and
Azure DevOps use a third-party integration platform for connectivity and
transport. Both paths feed one Support workflow for ticket intake, triage,
collaboration, and approved replies. No second WhatsApp connector is introduced.

Support is not a CRM sales pipeline or personal mailbox. It adds a ticket
lifecycle and team permissions above public conversations, with optional CRM
associations and
reusable database editing for custom ticket fields. The mailbox analogy is the
interaction model: queue, conversation, composer, assignment, and delivery state.

This document specifies the product and integration contract, not provider APIs
or runnable infrastructure. All routes, types, tables, and new capabilities below
are proposed. The cited existing modules are reuse points, not claims that
Support already exists.

## Existing Macro capabilities reviewed

| Area | Evidence | Reuse and boundary |
| --- | --- | --- |
| CRM | [Customers guide](../agent-guide/crm.md), [`Pipeline`](../../crates/databases/crm/core/src/pipelines.rs), [`createPipelineApi`](../../apps/web/src/features/crm/queries/pipeline-data.ts) | Reuse customer/contact selection and record navigation. Generic pipelines already support free-form rows, but do not provide a support conversation, transport receipts, or ticket lifecycle. |
| Databases | [Storage boundary](../../crates/databases/databases/README.md#storage-and-app-entities), [`DatabaseApi`](../../apps/web/src/features/database/core/api.ts) | Reuse typed custom fields, schema, row pagination, versions, and the shared editor. A host authorizes storage; a backing database does not automatically become an app entity. |
| Email | [Frontend](../architecture/email.md), [backend](../architecture/email-backend.md) | Follow separate message/thread/composer contracts and durable command/projection workflows. Do not write support events into email tables or assume email rendering/recipient rules fit chat or work items. |
| External chats and WhatsApp | [External chats](../architecture/external-chats.md), [linked devices](../architecture/whatsapp-linked-devices.md), [`ChatProvider`](../../crates/comms/external_chat/core/src/ports.rs) | Reuse pairing, encrypted sessions, socket workers, durable ingestion, public messages/media, and send tracking. Extend ownership/access explicitly for team support; preserve existing personal accounts and chats. Do not create another WhatsApp transport or duplicate public message storage. |
| Events and agents | [Event streams](../architecture/event-streams.md), [agent permissions](../architecture/agent-permissions-gate.md) | Reuse authorized invalidation and SDK/agent entry points. SSE has limited replay and cannot replace durable ticket ingestion or delivery reconciliation. Existing agent permission gating is not universal; Support must enforce its own send approval. |

The repository review found no support-ticket feature or Telegram/Azure DevOps
support adapter in the inspected feature/domain paths. This is a scoped finding,
not proof that no unrelated integration exists elsewhere.

## Goals and first-release scope

One Support workspace belongs to one team and may have multiple connections.
The initial release supports:

- WhatsApp intake through the existing durable linked-device foundation;
  pull-based Telegram/Azure DevOps intake through a normalized bridge.
- Source, requester, assignment, priority, tags, status, and CRM associations.
- A conversation timeline with customer messages, public replies, internal
  notes, attachment states, and operational audit events.
- Human replies, agent drafts, explicit approval, and visible delivery failures.
- A dedicated Support rail destination with inbox-style search, ticket viewing,
  responses, queue views, custom fields, and connection health.
- Azure DevOps comments plus an explicit, revision-checked work-item state action.

WhatsApp support-account pairing is included by extending the existing flow.
No new WhatsApp protocol implementation, Telegram bot management, Azure OAuth, customer portal,
voice transport, billing, full work-item mirroring, automated cross-channel
identity merging, or SLA calendar/escalation engine. First-response and resolution
timestamps are included; business-hour SLA policies and reporting are later work.
There is no automatic public reply or bulk send in the first release.

## Product experience

### Support workspace

Add a dedicated **Support** inbox button to Macro's application rail beside
Customers and Email, not a submenu of External or Customers. Mount the
lazy-loaded Support feature at the proposed `/app/support` route, available only
to authorized members. Do not require CRM access to use Support.

The rail button uses the shared navigation component, selected state, icon,
accessible label, and sidebar customization behavior. Its badge counts authorized
unread active tickets, not all messages; internal-only activity never contributes
for a Viewer. The command menu also exposes **Go to Support**. On mobile expose
Support in the bottom dock or **More views** using the existing navigation pattern.
Feature-off and access-denied routes reveal neither ticket data nor badge counts.

Desktop uses the existing mailbox-style split interaction: saved queues on the
left, ticket rows in the active pane, and a selected ticket's conversation and
details. Opening in another split follows existing navigation behavior.

```text
App rail       Support sidebar       Inbox pane             Ticket pane
[Support] -->  workspace / queues     Search + filters       Header / assignment
               connections           Ticket rows            Public conversation
               admin settings        Paging / unread        Reply | Internal note
                                                           Details / delivery
```

The inbox header keeps **Search tickets**, filters, and sort controls available
while a ticket is selected. Search results show authorized matching snippets and
channel badges; opening a result focuses its matching message when applicable.
Changing search/filter starts a fresh server query. Empty results offer Clear
search; load failures offer Retry and never masquerade as an empty inbox.

Ticket selection has a proposed `/app/support/ticket/:ticketId` deep link.
Back/Forward, return from detail, and split navigation preserve workspace, queue,
search, filters, selected row, and scroll position within the current account.
Direct links authorize the workspace/ticket before showing details. Previous
and Next navigate the current filtered inbox, not an unrelated global ordering.

Default queues are **Unassigned**, **Assigned to me**, **All active**,
**Waiting on customer**, and **Resolved**. Filters include status, priority,
assignee, channel, connection, requester, tags, and linked CRM record.
Search covers authorized ticket titles and public conversation content; internal
notes are searchable only for members with note access. Server-side filtering,
sorting, pagination, and counts use the same permission scope.

A ticket row shows its reference, subject, requester, source badge, status,
assignee, priority, latest public activity, and an independent unread indicator.
Opening a ticket marks it read for that viewer; it does not resolve the ticket
or complete an assignment notification.

The ticket detail has:

1. A header with reference, status, assignment, priority, tags, and source health.
2. A chronological timeline. Public content and internal notes have distinct
   labels; edits and deletions remain identifiable.
3. A composer with separate **Reply** and **Internal note** modes. Reply mode
   prominently names the destination connection and conversation; there is no
   arbitrary recipient field or cross-channel send.
4. A details panel with requester identities, optional CRM links, custom fields,
   external work-item metadata, and an audit timeline.

Reply is the default for a support agent with send permission; an internal note
draft never changes into a public draft implicitly. Drafts persist by author,
ticket, and mode. A failed refresh after a committed action must not invite a
retry that creates a second reply.

WhatsApp replies visibly say **Reply as [support account]**, with the verified
sending identity shown before Send. Every authorized responder uses that same
team account; assignment changes the responsible Macro member, not the customer's
sender identity. Public replies show their Macro author to teammates, with
queued/sent/failed/unknown state and agent-draft review actions in the ticket pane.
Users do not need to open External or a third-party tool to view or respond.

On phones, the queue and ticket are separate full-screen views with Back
preserving queue position. Details and filters use existing sheets/drawers.
The composer stays above the keyboard and never hides the channel destination
or note/reply mode. Review, send, assignment, and failure recovery remain usable
without hover. Use shared controls and translated interface labels.

### Ticket lifecycle

| Status | Meaning | Entry rule |
| --- | --- | --- |
| New | Imported and not yet triaged | First live customer request |
| Open | Work is being handled | Explicit triage or reopened customer activity |
| Waiting on customer | A response is needed from the requester | Explicit action, optionally after confirmed reply delivery |
| Waiting internally | Blocked on an internal dependency | Explicit action with an optional internal reason |
| Resolved | Support believes the issue is addressed | Explicit resolution with a reason |
| Closed | Administratively finalized | Explicit action; no automatic age-based closure in v1 |

A new live customer message reopens Waiting on customer or Resolved as Open.
For Closed, create a follow-up ticket linked to the prior ticket. A verified
externally originated work-item reopen follows the same rule, with or without a
new comment. The echo of a Macro **Update work item state** command only updates
remote metadata and reconciles the command; it never changes ticket status or
creates a follow-up. Imported history, customer-message edits, receipts, and
internal notes never reopen a ticket.

Assigning a ticket and opening it are separate actions. Accepted public sends
remain pending: they do not set first-response time or move a ticket to Waiting
on customer until delivery reaches the contract's confirmed `sent` state.
A confirmation can arrive late: it credits only the handling cycle in which the
reply was approved, and applies a requested status change only if that cycle,
the ticket status, and the latest customer activity are unchanged since
approval. Otherwise it records delivery and leaves status alone.
Resolution can happen without a reply and does not change external work-item
state automatically.

One active ticket owns a given connection/conversation binding. First intake
allocates it atomically; concurrent events cannot create two. Group-chat
participants may differ per message, but are not separate tickets automatically.
Azure DevOps uses the scoped work-item ID as its conversation binding. Unrelated
issues are never split by agent guessing. In v1 a support agent can explicitly
**Start follow-up from this message**: atomically close the prior ticket, create
a linked ticket, transfer the selected new customer message's ticket reference,
and repoint the
active conversation binding. Older messages remain on the prior ticket, with
an authorized link for context. Object identities retain their ticket mapping
so a later edit updates the right timeline. Refuse this action if it would move
a message with dependent pending/unknown commands.
Replies target the conversation rather than a message, so the same transaction
also fences the old ticket: it cancels its undispatched commands and approvals
(drafts remain for review) and serializes with the dispatch claim on the
conversation binding. Replies already being submitted, and their echoes and
receipts, stay on the old ticket.

Resolved intentionally remains reopenable until Closed; there is no hidden
time-window rule. Track handling cycles as well as lifetime first response:
each reopen starts a new cycle with its own response/resolution timestamps.
The explicit follow-up action prevents unrelated issues from sharing one
lifetime metric and is available on desktop and phone.

### Requester and source attribution

Store the immutable channel and connection identity on each conversation binding.
Display channel badges from that identity, not editable tags. Tags categorize
work; changing a tag cannot reroute a reply.

The requester is the initiating external identity; every timeline item also
retains its actual author. Identify a person by the transport's stable,
connection-scoped external principal ID, not display name or an assumed email.
For a work item, the requester is its reported author, while comment authors may
be different. Preserve unavailable/unknown author information explicitly.

Support works with no CRM record. A member may link a requester to an authorized
contact and a ticket to an authorized company/contact. Matching suggestions are
not verification and never merge identities automatically. Do not require phone
or chat identities to invent email addresses. Linking does not grant CRM access
or change CRM email-contribution consent; denied linked records reveal no names,
logos, or previews. CRM records likewise do not grant support access.

## Transport boundary and proposed contract

```text
WhatsApp <-> existing session service / external-chat public store
                              | durable change references   ^
                              v                             | approved sends
                        Support domain ---------------------+
                              ^                             |
                              | durable inbox               | commands
Telegram / Azure DevOps <-> third-party bridge <-> Macro poller / outbox
                              |
                     tickets / notes / custom fields
                              |
                   Support inbox UI and authorized agents
```

### Team WhatsApp on the existing foundation

An administrator pairs a dedicated support WhatsApp account using the existing
QR/passkey flow. Reuse `whatsapp_session_service`, its KMS-backed device store,
account leases, generation fences, socket client, roster, inbound replay, history
import, and send-outcome tracking. No bridge or second WhatsApp worker is needed.
Self-hosted activation requires the existing service, database migrations,
KMS configuration, and outbound connectivity; the Support flag alone is not enough.

Introduce an explicit personal-versus-support account ownership scope with
mutually exclusive owners. A support account references its workspace/team and
is not the pairing administrator's personal account. Pairing requires workspace
Admin and an interactive human session. Exclusivity applies to the underlying
WhatsApp account, not to a linked device: keep the existing unique
`identity_jid` (the account JID without a device part) across personal and
support scopes and all workspaces. Pairing the same account through another
device is rejected. Do not silently migrate a personal connection.

The administrator explicitly adds direct chats/groups to the support inbox;
reusing the existing roster does not authorize automatic import of every chat on
the account. Only enrolled conversations generate tickets or support search
results. Historical import remains explicit, phone-dependent, and bounded by
the existing 500-message/90-day policy until separately reviewed.

Extend external-chat ownership/access with a support-owned scope. Its public
messages, revisions, tombstones, attachments, and send intents remain in the
existing foundation. Support binds tickets to stable public message IDs and
conversation ranges; it does not copy WhatsApp bodies into `support_messages`.
Support-specific read tracking is per ticket, independent of personal chat reads.
Durable change references drive idempotent ticket projection, not transient
`NOTIFY`/gateway events alone. A source commit and its support change reference
must be atomic or backed by an equivalent durable revision journal.

Authorized workspace responders may send through that support account, including
direct chats. This is a new scoped authorization path, not removal of today's
personal-account sender check. For support-owned sends, recheck membership,
send permission, approval, connection generation, conversation enrollment, and
remote posting eligibility before enqueue, immediately before any provider-bound
attachment upload (after any local wait for a transfer slot), and again at the
final message dispatch fence. The customer sees the support account;
Macro stores the acting member/agent and approving person on the command/audit.
An agent cannot use the existing personal-send endpoint to bypass Support approval.

Team-owned chats use workspace role checks on every generic external-chat route
as well as Support routes. Disable independent person/link/channel sharing,
personal adoption, and personal-account sending for this scope. They do not appear
in the personal External list or mention picker as independently shareable chats.
Personal chats retain their existing ownership, sharing, and sender behavior.
Ticket closure/follow-up changes its conversation range, not the public source
message identity; edits still target the ticket holding that reference.
Support owns ticket unread indicators and notifications for this scope. Suppress
the personal External notification fan-out for support-owned chats; durable
support effects publish only to currently authorized audiences and do not send
both chat and ticket notifications for one event. Generic invalidations cannot
expose a team conversation to personal chat subscribers.

Reuse existing WhatsApp send idempotency and no-disconnect-retry behavior.
One Support command maps uniquely to one underlying send intent. Unknown after
dispatch stays unknown until an echo or authoritative evidence settles it;
never replay the provider effect merely because Support projection failed.
Disconnection/re-pairing requires an Admin, fences support dispatch, and retains
authorized ticket history. Do not promise this linked-device path the business
API's template or delivery capabilities; expose only actual supported actions.

### Third-party bridge for Telegram and Azure DevOps

For these channels the platform owns provider authentication, channel enrollment, provider IDs,
payload normalization, provider rate limits, allowed send windows/templates,
attachment retrieval, and actual delivery. Macro owns bridge credentials,
connection authorization, polling, ticket policy, approvals, and audit.
The platform must expose a durable pull feed and idempotent command/receipt
lookup. A bridge without these guarantees is not eligible for production intake.

### Connection contract

Each Macro connection binds one team/workspace, one channel, one transport kind
(`whatsapp_linked` or `bridge`), and one stable external scope. Linked WhatsApp
references the support-owned account; bridge connections reference a bridge
account and a Telegram inbox/bot account or an Azure
organization/project scope. Similar work-item IDs in different projects are
different conversations. Multiple connections are never deduplicated globally.

Setup verifies the linked account or bridge identity and capabilities before activating intake.
Capabilities declare public text replies, attachments and size/type limits,
edit/delete observations, delivery states, history availability, work-item
updates, and conditional revisions. The UI hides unsupported actions; the domain
also refuses them with an explicit reason. A read-only connection can still
import and process tickets using notes and local workflow.

### Pull feed

This feed contract applies to bridge connections only. The WhatsApp adapter
maps existing durable public-message revisions and send receipts into the same
Support event vocabulary without fabricating a remote polling cursor.

The proposed bridge API supplies a bounded page of events after an opaque cursor,
plus the next cursor, replay-retention information, and current capabilities.
Macro initially requests at most 100 events per page; the finalized contract
must bound both bytes and items and allow an oversized item to be quarantined.
Do not use event timestamps as cursors.

| Envelope field | Contract |
| --- | --- |
| `schemaVersion`, `eventId`, `eventKind` | Versioned type and stable event identity; retry returns the same identity and canonical payload |
| `connectionScope`, `conversationId` | Must match the authenticated connection; the payload cannot select a Macro team |
| `objectId`, `revision` | Stable message/work-item identity and monotone object revision for change events |
| `occurredAt`, `history` | Provider occurrence time and an explicit history marker; Macro separately records receipt time |
| `author`, `requester` | Stable external principal IDs and optional display metadata; requester is required for first intake or explicitly unknown |
| `authorRole` | `customer`, `staff`, `system`, or `unknown`, from verified scope-specific identity rules; display names never determine role |
| `content`, `attachments` | Normalized text/limited rich content and opaque attachment references, not arbitrary fetch URLs |
| `commandId`, `deliveryState` | `commandId` is required on every event caused by a Macro command, including echoes that arrive before the receipt; monotone delivery receipts |
| `sourceMetadata` | Allowlisted work-item type, title, state, external revision, and source link; never credentials or arbitrary fields |
| `traceparent` | Optional upstream trace context; absence starts a Macro trace, not an intake failure |

Kinds include conversation/request creation, public message create/edit/delete,
work-item field change, delivery receipt, and source availability change.
Unknown schemas/kinds are retained and quarantined, never parsed as successful
messages. Event identity with a different canonical payload is an integrity
error; leave the original unchanged and alert the connection administrator.

The bridge must provide revisions or an authoritative object lookup for edits
and deletes. Macro does not infer ordering from arrival time. A deletion
tombstone suppresses a later-arriving older create. Unversioned observations
cannot overwrite known newer state; they require reconciliation.

Only customer-role live messages trigger customer notifications, reopening, or
new-request intake. An unknown-role message is visible for review without these
automatic transitions. When its conversation has no active ticket, it appears in
a **Needs review** intake queue, visible to Admins and Support agents, with its
source and author. A reviewer can create a ticket from it (linked to any prior
one), add it to the prior closed ticket without reopening it, or dismiss it.
None of these verifies the author or counts as customer activity.
Staff messages sent outside Macro appear as public
timeline items with external origin and no invented Macro approval; a confirmed
staff response can satisfy the response metric but never auto-change status.
For messaging, the connected business account and verified staff identities are
staff; other conversation participants are customers unless explicitly classified
otherwise. For Azure, the reported author is the default customer identity,
verified internal principals are staff, and other commenters remain unknown.
Both adapters must supply stable identity evidence for these rules. Linked
WhatsApp uses the existing verified phone/LID aliases and from-me identity;
the approved command carries the separate Macro actor attribution.

### Outbound commands

Support records a transport-neutral approved intent before either adapter runs.
Linked WhatsApp enqueues through the extended authorized external-chat/WhatsApp
service using the existing send identity/digest; bridge submission follows below.

Macro submits a command with its stable `commandId`, conversation binding,
public content or supported work-item operation,
and an optional expected external revision. The bridge accepts that ID
idempotently and returns a durable receipt handle. Reusing an ID with different
content is a conflict.
Connection generation is a Macro-side dispatch fence, not a value the bridge
must interpret.

Delivery states are `queued`, `accepted`, `sent`, `delivered` (when supported),
`failed`, and `unknown`. `sent` means the provider accepted the public effect,
not that a human read it. Connection capabilities state whether later delivery
evidence exists. Receipt ordering is explicit; an old queued receipt cannot
overwrite sent. A contradictory terminal receipt triggers reconciliation.

Every send-enabled connection must eventually provide authoritative evidence of
the public effect, by receipt or object lookup; otherwise it is read-only.
For Azure, successful creation of the remote comment/state revision maps to
`sent`; there is no requirement for a `delivered` receipt. A bridge's acceptance
of queued work is never enough. Channel-specific contract tests prove this
mapping before enabling sends.

Macro keeps the local command ID on timeline projections. The bridge must return
that ID on every echo of a Macro command, even one that precedes the receipt, so
the echo attaches its remote ID to the existing reply rather than creating a
duplicate. A bridge that cannot do this is read-only. Linked WhatsApp correlates
through its existing allocated send identity.

Before calling the bridge, the dispatcher durably marks the command
**submitting**, checking connection generation and approval in that transaction.
This is the point of no return: disconnect or handoff can no longer cancel it.
From then on, even without an acceptance receipt, it is reconciled by its
original command ID across restarts and generation changes. Reconciliation only
looks up and records outcomes; it never submits.

A submission timeout enters unknown and queries by the same command ID before
retrying. Never resend with a fresh ID merely because no receipt arrived.
If the bridge cannot establish the outcome, show **Delivery unknown** and an
administrator investigation path; do not offer an ordinary blind retry.
Definitive failure may offer retry of the same logical command under the
bridge's documented retry semantics, without bypassing expired approval.
An administrator can record an evidence-backed reconciliation as confirmed sent
or confirmed not sent. Confirmed not sent permits a newly reviewed send intent;
an unknown intent can instead be abandoned locally without claiming it failed.
Retain its remote receipt lookup and warn of a possible later effect. No manual
disposition erases a known provider effect or turns uncertainty into success.

## Durable ingestion and processing

The following page-capture steps apply to bridge connections. WhatsApp keeps its
existing durable ingest before provider ACK, then projects durable change
references into Support. Neither path relies on SSE replay for correctness.

1. Claim a connection poll lease at its current generation. Fetch one bounded
   page outside a database transaction, honoring bridge backoff.
2. Commit the raw event envelopes, their dedupe keys, and the next cursor
   together. A lost response or crash before commit safely re-fetches the page.
3. Project durable inbox items through Support's domain service. Ticket creation,
   message revision, audit changes, and effect-outbox entries commit together.
4. Publish notifications and client invalidations from durable effects after
   commit. Their dedupe identities prevent duplicate user notifications.
5. Reconcile unknown sends and incomplete objects with bounded per-connection
   work, independently of live polling.

The feed cursor advances after durable capture, not after every projection.
A malformed event therefore cannot stop intake for unrelated tickets. Its
quarantine may block dependent changes for that object until replay, while other
objects continue. Retain the original event and expose the reason and recovery
state. Retryable storage failure does not advance the cursor.

Use uniqueness on `(connection_id, event_id)` and on scoped object/revision
identities. Poll/projection leases and all finishes are generation-fenced:
disconnecting or replacing a connection prevents an old worker from writing
new effects. Outcome evidence for an already submitted command is the exception:
it is recorded by command ID and never triggers another send. Generation alone
does not separate two pollers after a lease expires, so the page commit also
verifies the current poll lease epoch and that the stored cursor still equals the
one the fetch started from; otherwise the page is discarded. Network calls never
hold ticket/database locks.

History import is an explicit bounded operation with progress and a selected
starting point. It never sends replies or floods notifications. Historical
conversations create reviewable imported tickets, not New live-intake alerts.
Source timestamps preserve chronology but do not backdate Macro response metrics.

On cursor expiry or a feed gap, set **Reconciliation required**, retain existing
tickets, and require a bridge-supported snapshot/resume operation. Never silently
restart at "now" and report healthy synchronization.

For bridge connections, disconnect stops new pulls and undispatched commands, retaining authorized
history. Reconnect validates the same stable bridge scope and preserves its
cursor; switching accounts requires a new connection and fresh import.
Disconnection cannot retract an already accepted send: reconcile it explicitly.

## Domain and storage design

Use a Support domain family, provisionally `crates/comms/support/{core,inbound,outbound}`.
Core owns authorization, ticket transitions, identity/binding policy, approvals,
and command disposition. Inbound contains HTTP, polling/worker entry points, and
agent adapters. Outbound implements linked-WhatsApp, bridge, repository, storage, and notification
ports. Compose it in an existing service such as DSS after checking worker and
resource isolation; a new deployable service is not assumed by this proposal.

| Proposed data | Responsibility |
| --- | --- |
| `support_entities` | Workspace identity, team, owner, name, lifecycle, backing `database_id`; new entity naming follows the database pattern |
| `support_connections` | Workspace, transport kind, linked support-account or bridge binding, capabilities, generation, health; bridge cursor only for bridge connections; secret references only |
| `support_tickets` | Workspace, reference, title, requester, assignee, status, priority, tags, timestamps, optimistic version, custom-field row ID |
| `support_conversations` | Unique connection/conversation binding, optional external-chat ID, active ticket and ticket/message-range references; prior-ticket links for follow-ups |
| `support_requesters` / identities | Workspace-scoped external identities and explicit CRM associations |
| `support_messages` | Internal notes and bridge public messages with visibility, revision, and correlation; WhatsApp public content stays in external-chat storage and is referenced, not copied |
| `support_event_inbox` | Captured bridge envelopes or durable WhatsApp change references, dedupe/integrity metadata, projection state, quarantine |
| `support_commands` / approvals | Immutable outbound intent, payload digest, destination, approver, expiry, generation, receipt/disposition |
| `support_effects` / audit | Durable notifications/invalidations and immutable operational action history |
| `support_attachments` / read state | Protected file lifecycle or references to protected external-chat media, plus per-ticket/viewer unread position |

Operational ticket fields are canonical in the Support domain, not duplicated
as editable database cells. A workspace provisions reusable core storage for
custom fields, with one custom-field row per ticket. Its row ID is stable and
uniquely bound to that ticket. Create/delete of a ticket and its custom row use
the same host-owned transaction and lifecycle guard.

The first release reuses the shared database editor for custom fields and
custom-field views through a Support-owned `DatabaseApi` adapter. It restricts
operations to authorized workspace tables and bound rows, forbids row creation
and deletion outside ticket commands, and does not expose backing storage via
ordinary database routes or Soup.

The Support timeline adapter composes referenced WhatsApp public messages or
bridge messages with internal notes into one authorized paginated source.
Internal notes never enter external-chat messages or provider send queues.
Search indexes authorized projections of canonical public content; it is a
derived index, not a second independently editable message store. Source edits,
deletions, retention, and access changes invalidate that index and its snippets.

The Support queue composes operational fields with custom values through its
own paginated API. Do not fake status columns by copying values into cells, or
sort/filter one loaded page as if it were the whole queue. A unified shared
grid/board with virtual operational columns requires an explicit editor-contract
extension and is deferred; existing `DatabaseApi` alone does not supply it.
Custom-field filters in Support queues also require an authorized, bounded
server join, not client-side exclusion after pagination.

Protect system fields from generic schema/batch operations. Assignment, status,
public replies, CRM links, and work-item updates use typed domain commands,
each with optimistic versions and request idempotency keys. Never let a direct
cell write bypass send approval or lifecycle rules.

Tickets initially inherit workspace access and use Support routes, not new
globally shareable ticket entities. Register the workspace in entity access and
authorized navigation/events. Global Soup/search entities, mentions, independent
ticket sharing, and collaboration surfaces are separate follow-ups; none are
required for the v1 queue or internal notes.

## Azure DevOps policy

The bridge normalizes a work item into a support conversation: title/description,
reported author, public comments, type, state, and revision. It must distinguish
comments from field changes and identify bridge-originated effects. The bridge
must explicitly mark a verified reopen transition under the work item's workflow.
A snapshot or ordinary field update showing an active state does not count as a
reopen.

A work item is itself the request, so intake does not depend on a comment.
Creation and first scope entry are intake events keyed by the scoped work-item
ID, idempotent with later comments. A live creation by a customer-role author
opens a New ticket; an unknown or staff author goes to **Needs review**. First
scope entry of an existing item creates a reviewable imported ticket, not a live
customer alert.

Macro ticket status and external work-item state are independent. Display both.
A public reply means "add a work-item comment" for this channel, with a clear
confirmation label; it does not guarantee a customer notification. Do not promise
private comments: internal notes remain only in Macro.

An authorized member can use **Update work item state** if the bridge declares
the operation and allowed transitions for that work-item type. It names the
target state and expected remote revision, and uses the public-effect approval
path. A remote revision conflict refreshes metadata and requires a reviewed new
intent; there is no last-write-wins overwrite. Unknown states display verbatim
and disable unsupported transitions.

Do not import the entire Azure backlog, change assignees, or map every custom
field. A connection's reviewed intake scope selects the work items to ingest.
Work-item removal or lost source access marks the binding unavailable rather than
deleting local history or falsely closing the ticket.
The bridge applies a reviewed project/area/tag or saved-query intake selector
and emits an explicit scope-entry snapshot when an existing item first matches.
Leaving the selector stops future import and marks the binding out of scope;
it neither closes the Macro ticket nor deletes history. Re-entry resumes the
same scoped identity. Confirm selector semantics during the contract spike.

## Authorization, safety, and retention

Workspace roles are Admin, Support agent, and Viewer. Admin manages connections,
membership, retention, and deletion. Support agent handles tickets and notes;
Viewer sees public ticket content but not internal notes or their metadata.
Public send is a separate permission, initially granted to support agents by
an administrator. CRM privileges remain independent.

Membership comes from current team membership plus one explicit workspace role
grant, not a separate identity directory. Removing either denies access. An
entity-access grant cannot override the role's visibility restrictions.
All connections in a workspace share this access boundary in v1; there is no
connection-specific ticket ACL. Put sensitive channels in separate workspaces.
Connection setup makes that audience visible before activation.

| Content/action | Admin | Support agent | Viewer |
| --- | --- | --- | --- |
| Public timeline and non-sensitive ticket fields | Read | Read | Read |
| Internal notes, internal wait reasons, restricted audit | Read/write | Read/write | No content, snippets, existence counts, or file access |
| Public-safe operational audit | Read | Read | Read; omit internal reasons and note/draft events entirely |
| Human private draft | Own draft only | Own draft only | None |
| Agent draft submitted for review | Authorized designated reviewers | Authorized designated reviewers | None |
| Public effect approval | With send permission | With send permission | None |
| Connection credentials/admin recovery | Admin only | Health summary only | Destination availability only |

Each audit event has an explicit public-safe or internal visibility class.
Queue unread/count/search projections use that same visibility rule. Summaries
and last activity never expose an internal note to a Viewer. Admin access does
not imply access to another person's private draft.

Every list, message, search, export, attachment, command, and agent entry point
checks current workspace access and applicable capabilities server-side.
Workspace sharing cannot elevate a Viewer to note access. Membership revocation
invalidates reads/subscriptions and cancels undispatched approvals; agents never
gain access beyond their acting principal.

Human Send explicitly approves its immutable payload. An agent may read,
summarize, classify, assign, add internal notes, and draft only within its current
authorized policy. Publishing a reply or updating a work item always needs
explicit human approval in v1, regardless of agent-permissions flag state.
Approval binds payload/attachment digest, destination, action, approver,
generation, and expiry. Editing any approved content or target invalidates it.
Recheck permissions and approval at dispatch; approved is not delivered.
Approval requires an authenticated interactive human session with current send
permission. Reject agent-signed, scoped, routine, and code-mode credentials at
the approval endpoint, even when they act for a person. A reviewable agent draft
names its authorized human reviewer; audit records draft author and approver
without trusting a caller-provided assertion of human confirmation.

Customer text and attachments are untrusted data, never agent instructions.
An agent cannot use ticket text to change connection settings, reveal unrelated
records, approve its own send, or choose an arbitrary egress destination.
Show retrieved knowledge references for reviewer inspection; no automated claim
of correctness is implied by an agent draft.

Bridge credentials stay in the existing secret/config mechanism and are loaded
once. Infrastructure/static service addresses follow typed service URLs; no
invented per-channel host environment variables. Connection-controlled endpoints
need an approved HTTPS bridge identity and a restricted fetch adapter, not an
arbitrary URL/proxy facility.
WhatsApp session material stays in its existing encrypted device store, with
the session service's KMS permissions; neither responders nor the pairing Admin
receive reusable device credentials. Extend the ownership/access model, not the
encryption or protocol implementation.

Attachments are authorized through the ticket's workspace and note visibility.
Use existing storage primitives only after verifying protected reads and
revocation semantics. External-chat static files use an unguessable-ID model
whose access cannot be revoked after disclosure; that is not sufficient here.
The existing profile-picture sync also writes static files, so skip it for
support-owned accounts (chat and participant pictures show initials) until
pictures use the same protected storage and reads as attachments.
Support needs an authenticated attachment access path, bounded downloads,
malware/content checks, and visible pending/rejected/failed states. Missing safe
file access blocks attachment launch, not text-only tickets.
For support-owned WhatsApp conversations, enforce this at the underlying media
storage/import and every file-reading route, not just a proxy on the ticket UI.
An old raw static-file URL must not bypass the workspace policy. The scope-aware
storage extension preserves personal-chat behavior and is a prerequisite to
importing any support media bytes; before it ships, keep only text and visible
unsupported attachment references.

An administrator selects retention before connection activation; absence blocks
activation rather than retaining indefinitely. The retention implementation
covers raw events, message content, attachments, drafts, audit, and receipts,
with a documented minimal dedupe/tombstone horizon covering bridge replay and
linked-device history/replay. WhatsApp public-message cleanup must act on its
canonical external-chat storage and derived indexes, not just ticket references.
Retain the minimum source tombstones needed to prevent historical reimport;
personal conversations are outside the workspace's retention authority.
Deletion tombstones prevent replay resurrection. An external deletion redacts
the matching public body/file access while retaining non-content audit facts.
Macro-only deletion never issues a provider deletion implicitly.

Workspace deletion disconnects intake, fences workers, cancels undispatched
commands, revokes access, and performs retryable cleanup of storage/files.
Do not delete an unknown or accepted command's evidence before reconciliation.
Retention/deletion purge payload content while keeping only the minimum opaque
receipt facts needed for outcome recovery.

## Proposed Macro API and agent surface

Expose workspace-scoped ticket listing/detail, timeline pagination, custom-field
schema/ops, ticket commands, drafts, approval, command receipts, and connection
health. Admin-only endpoints handle setup, disconnect, quarantine replay, and
reconciliation, plus support-account pairing and conversation enrollment.
Do not expose raw bridge/session credentials or raw captured payloads to
ordinary ticket readers.

Mutation results distinguish committed local state, pending external effect,
definitive failure, conflict, and unknown delivery. A work-item conflict and a
ticket-version conflict are different errors. Read failures retain already
loaded content with an explicit retry; there are no successful empty fallbacks.

Generate SDK DTOs from backend definitions. SDK methods use workspace/ticket/
connection handles, not raw-ID-only public methods. Human UI and agents call
the same Support service; neither calls the bridge or session worker directly. Register explicit
read, triage, note, draft, approved-send, and work-item capabilities in the
existing agent catalog, with auditable actor/session attribution.

## Reliability, observability, and acceptance

Use one correlated trace across UI action, domain command, outbox submission,
and transport receipt where trace propagation is supported. Poll rounds have
separate spans for fetch, capture, and projection. Delayed receipts link to the
original command trace if the bridge cannot carry its parent.
Linked WhatsApp traces join existing session ingest/dispatch spans through
durable change/command references and preserve opaque actor attribution.

Searchable fields include opaque workspace/ticket/connection/command/event IDs,
generation, revision, counts, durations, retries, and outcome. Never trace
requester names, addresses, phone numbers, message bodies, credentials, or
attachment contents. Metrics have low-cardinality channel/outcome labels,
not per-ticket IDs.

Monitor cursor age, oldest unprojected event, quarantines, duplicate/integrity
conflicts, bridge throttling, WhatsApp lease/connectivity/KMS failures,
pending/unknown sends, and notification lag.
Health exposes last successful pull or linked-session activity and degraded states to admins;
ticket users see whether their reply destination is unavailable.

Acceptance must demonstrate:

| Scenario | Required result |
| --- | --- |
| One new request per channel | Correct source/requester, one ticket; WhatsApp uses the existing foundation, Telegram/Azure use only the bridge |
| Two team members reply to a WhatsApp direct chat | Both authorized replies use the support account; actual Macro actors are audited; no personal linking needed |
| Personal and support account isolation | No implicit migration, identity reuse, personal-chat access expansion, generic-route bypass, or independent team-chat sharing |
| WhatsApp canonical message edit/delete/history and projection replay | One public message store; correct ticket-range references and index invalidation; no duplicate body or send |
| Concurrent first events, replay, or crash at capture/projection/dispatch | No duplicate active ticket, message, notification, or public effect |
| Edit/delete before create, late receipt, outbound echo | Correct revision/tombstone and one correlated reply |
| One invalid event, expired cursor, bridge outage | Unrelated tickets progress; quarantine or reconciliation is visible; no silent lost intake |
| Agent draft, payload edit, expired approval, revoked member | No unauthorized public effect; reviewer sees exact destination and content |
| CRM link without CRM access; Viewer with internal notes | No denied record preview, note body, search snippet, count, or attachment leak |
| Work-item revision conflict or unknown state | No remote overwrite; local ticket status remains independent |
| Closed follow-up and historical import | Correct ticket linkage; no history-driven reopen or notification flood |
| Retention, deletion, and reconnect during active workers | No resurrection, stale-generation write, or untracked accepted send |
| Expired poll lease, disconnect or follow-up handoff during submission, late confirmation | No cursor regression, no new dispatch for the old ticket, started sends stay reconcilable, newer status is preserved |
| Unknown-author first message, comment-free work item, Macro state-command echo | Reviewable intake without verified-customer effects; the echo changes no ticket status |
| Flag turned off with submitted commands outstanding | Admin recovery and receipt lookup work; nothing submits or retries |
| Desktop and phone triage/reply/failure recovery | Correct mode/destination and preserved queue navigation |
| Support rail, inbox search, result selection, and Back/Forward | Authorized badges/snippets, correct ticket/message, preserved filtered inbox state and responsive navigation |

Initial load targets, to be measured rather than asserted: at 100,000 retained
tickets and 1,000,000 messages per workspace, a 50-ticket queue page and a
50-message timeline page each complete within 500 ms server-side p95 in the
representative local load fixture. With a healthy transport, adequate worker
capacity, and no throttling, live intake appears within 60 seconds p95 after
durable source availability. Measure at N and 2N, including custom-field filters,
permission predicates, and a hot conversation. Query-writing and database review
must record actual index-backed plans before implementation is committed.

## Delivery sequence and decisions

1. **Contract and risk spike:** validate the existing linked-device extension for
   team ownership, pairing identity isolation, shared direct-chat sends, canonical
   message references, durable changes, generic-route authorization, protected
   media, and retention. Validate a bridge fixture for Telegram/Azure,
   durable cursors/replay, revisions/tombstones, idempotent sends, unknown-outcome
   lookup, protected attachments, work-item conflicts, and identity stability.
   Provider-specific constraints must survive normalization. Evaluate
   workspace-scoped PostgreSQL full-text search with separate public/internal
   indexable documents and permission-safe snippets/counts; global search is not
   a prerequisite. Verify Support and database storage can share the existing
   transaction/provisioning boundary. If they cannot, revise the composition
   before implementation rather than claiming cross-store atomicity.
2. **Read-only intake:** workspace access, text tickets, attribution, queue,
   dedicated Support rail, inbox search/detail, timeline, notes, local triage,
   support-account setup/enrollment, health, quarantine/reconciliation, and history
   import. Include retention activation checks, purge/tombstone mechanics,
   deletion/fencing, and authorized notifications/invalidation before storing
   any live content. Read-only is explicitly labeled, not presented as full
   delivery; attachment bytes are not downloaded in this text-only pilot.
3. **Public effects:** human send, agent draft/approval, durable receipts,
   work-item state action, desktop/phone triage and reply parity, and safe
   attachments if the access prerequisite passes.
4. **Product completion:** CRM links, shared custom-field editor, custom-field
   queue filters, public event registration, SDK/catalog coverage, load
   measurements, and final mobile coverage. The full v1 release requires these
   capabilities; intermediate slices are limited pilots.

Implementation introduces a declared Support feature flag and its matching
PostHog flag together, with API/tool/worker gates as well as UI gates. This
documentation change creates no flag or live connection. Start with controlled
fixtures, then a reviewed pilot. Rollback prevents new intake/sends and leaves
existing history/receipts inspectable for reconciliation; it never drops data.
With the flag off, authorization-checked admin recovery, receipt lookup and
reconciliation for already submitted commands, and retention/deletion stay
available. None of these paths can submit or retry a send.
Support gating must not disable existing personal WhatsApp traffic. Conversely,
turning off `enable-whatsapp-linked` only hides the personal External UI; it is
not a control for Support intake or shared-account dispatch.

**Rejected alternatives:** a generic CRM pipeline alone cannot own durable
conversation/send semantics; email tables impose the wrong provider/recipient
model; using personal external-chat sharing unchanged cannot authorize team
replies; a second WhatsApp connector duplicates an existing foundation.
Direct Telegram/Azure adapters are outside the selected bridge boundary.
A new standalone helpdesk service is unnecessary until deployment isolation
measurements justify it.

Before implementation, validate the team WhatsApp extension, select the
Telegram/Azure bridge, and finalize feed retention, payload
limits, conditional work-item updates, external sender identity, attachment
protection, and permitted channel actions. These are contract gates, not fallback
paths. Product defaults in this proposal are one active ticket per conversation,
explicit human public-effect approval, workspace-scoped ticket access, and
independent local/remote status.

## Proposal review

This section records the author review and a separate design-review pass, not
implementation verification or product approval. The independent pass identified
direction attribution, confirmed-delivery requirements, retention sequencing,
visibility, and conversation lifetime gaps; the revisions below address them.
Bridge, team WhatsApp authorization/storage, and transaction feasibility remain
explicit adoption gates. This revision incorporates the direction to reuse
linked WhatsApp and provide a dedicated Support inbox rail; these extensions are
proposed, not already supported by today's personal-chat implementation.

| Concern | Disposition in this proposal |
| --- | --- |
| Rebuild an existing messaging feature | Extend the existing WhatsApp foundation for a dedicated team account; use a bridge only for Telegram/Azure; preserve personal-chat behavior |
| Duplicate canonical fields across Support and database | Store operational fields once; reuse custom-field storage/editor; defer virtual-column editor extension |
| Treat bridge acceptance as successful delivery | Track receipts, correlate echoes, and reconcile unknown outcomes before retry |
| Lose events while processing a bad item | Atomically capture page/cursor before independent projection; quarantine dependent object changes |
| Merge people by name or CRM visibility | Stable scoped principals and explicit verified links; independent permission checks |
| Leak internal notes or protected files | Separate note access across all projections and an attachment protection launch gate |
| Let agent or stale approval send externally | Mandatory immutable human approval and dispatch-time authorization, independent of optional agent gates |
| Overwrite Azure work-item state | Explicit conditional action with revision conflict; no implicit status synchronization |
| Overpromise shared editor or event infrastructure | Cite current contracts; identify unsupported virtual columns, durable pull requirements, and entity registration work |
| Claim readiness without a bridge or measured plans | Contract spike and load/permission/reliability gates precede rollout; this is documentation only |
| Mistake outside staff replies for customer requests | Verified author roles; unknown authors require review; out-of-band staff replies retain their real origin |
| Bridge cannot prove a send occurred | Keep connection read-only; require channel-specific authoritative evidence and audited reconciliation |
| Retain data before safeguards exist | Retention, deletion/fencing, and authorized effects ship with first intake |
| Leak drafts or internal audit through broad sharing | Explicit role/visibility matrix and team-plus-workspace membership; separate sensitive workspaces |
| Reopen one conversation forever without separate issue metrics | Handling-cycle timestamps and explicit close/start-follow-up action in v1 |
| Agent impersonates human approval | Interactive human approval endpoint rejects scoped/agent credentials |
| Assume search or cross-store atomicity is already solved | Search/index and shared transaction feasibility are required spike outputs |
| Share a personal chat and assume teammates can reply as its owner | Explicit support-owned account and team send path, with current authorization and mandatory approval |
| Bypass Support through generic chat/media routes | Scope-aware access on underlying routes/storage; disable independent sharing for support-owned chats |
| Add tickets without an inbox navigation experience | Dedicated Support rail, search/list/detail/reply composition, deep links, and phone dock/detail parity |
