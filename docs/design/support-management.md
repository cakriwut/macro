# Support management

**Status:** Built, behind `enable-support`. Attachments, public events and a
production bridge are not built: see [Not built](#not-built).

Support is a team's workspace for customer requests. Customers write over
WhatsApp, Telegram or Azure DevOps work items. Members triage tickets, write
internal notes and approve every public reply.

This page holds the product rules, the bridge contract and what became of each
proposal item. [Support architecture](../architecture/support.md) explains how
the running system fits together, and the
[walkthrough](../agent-guide/support.md) how to operate it.

Paths starting with `support/` are in `crates/comms/support/`.

## Channels

| Channel | How it connects |
| --- | --- |
| WhatsApp | An account the team links, over the existing [linked devices](../architecture/whatsapp-linked-devices.md) |
| Telegram | An account the team links, over the [Telegram provider](telegram-external-chats.md), or a bridge |
| Azure DevOps work items | A bridge |

The proposal wanted Telegram through a bridge only. Both ways are built. The
Telegram design chose user accounts because a bot sees only the chats it is in.

**No bridge to Telegram or Azure DevOps is part of this code.** It has the client
(`support/outbound/src/bridge.rs`) and an in-memory test fixture
(`crates/testing/support_bridge_fixture`). Azure DevOps intake therefore needs a
bridge somebody else runs. The Azure DevOps connector that Reviews uses is
separate and feeds no tickets.

One workspace can have any number of connections, and every member with a role
sees all of them. Put a sensitive channel in its own workspace.

## Tickets

| Status | Meaning | How a ticket gets there |
| --- | --- | --- |
| New | Not triaged | It was opened |
| Open | Being handled | A member, or customer activity on a ticket that waits on the customer or is resolved |
| Waiting on customer | The requester has to answer | A member, or a confirmed reply sent with **Then wait on customer** |
| Waiting internally | Blocked inside the team | A member, with an optional reason |
| Resolved | Believed solved | A member, with a required reason |
| Closed | Final | A person, never a program; or a follow-up |

- A conversation has one current ticket. Every public message of a group joins
  it, whoever wrote it. The first live customer message opens it, and its author
  is the requester.
- A live customer message reopens a ticket that waits on the customer or is
  resolved. After Closed it opens a linked follow-up instead.
- History, edits, receipts, notes, staff and unknown authors never reopen one.
- Each reopening of a resolved ticket starts a handling cycle with its own first
  response and resolution times.
- Nothing closes by age.

### Follow-ups

**Start follow-up** closes the ticket, opens a linked one and moves exactly the
chosen customer message. Every other message stays where it is, later ones
included, and new messages join the new ticket. There is no time cutoff. A
message whose own send is still unsettled cannot move.

Replies of the old ticket that Support has not submitted never go out. A manual
follow-up cancels them. After an automatic one, the dispatcher refuses them as
`ticket_closed`. A reply already handed to a bridge, or queued for a linked
account, is not withdrawn: it may still go out, and its outcome stays on the old
ticket.

### Who wrote it

Identity comes from the channel's stable id, never from a display name.

| Author | Linked account | Bridge |
| --- | --- | --- |
| Staff | The account itself, or a person Macro knows as a workspace member | `authorRole: staff` |
| Unknown | Somebody writing as a Telegram group or channel | `unknown`, or no role |
| Customer | Everyone else | `customer` |

A first message from an unknown author opens no ticket. It waits in the
**Needs review** queue, which administrators and agents see. So does a live staff
message in a conversation without a ticket, and what a customer wrote while the
account was unlinked when no ticket is being worked. A person creates a ticket
from it, adds it to the conversation's last ticket without reopening that, or
dismisses it. None of this notifies anyone.

A staff message sent outside Macro counts as a response and changes no status.

### Work items

A work item is a request by itself, so it needs no comment.

| Event | Result |
| --- | --- |
| Created live by a customer | A New ticket |
| Created live by anyone else | Needs review, with the title as text if it has no description |
| Entered the intake scope, or imported | A ticket marked as imported, which alerts nobody |
| Left the scope or became unreachable | The ticket stays; replies are blocked |
| Reopened outside Macro, as the bridge verified (`reopened: true`) | Counts as customer activity |
| The echo of Macro's own state change | Settles that command and updates the item; the ticket's status stays |

The ticket's status and the work item's state are independent. A reply is a
comment on the item. Changing the state is a separate approved action from the
revision the person saw; if the item changed since, nothing is overwritten.

## Roles

A role is given to a current team member. Losing either ends access.

| | Administrator | Agent | Viewer |
| --- | --- | --- | --- |
| Public conversation, ticket fields, public history | Yes | Yes | Yes |
| Notes, reasons, review queue, internal history | Yes | Yes | Never learns they exist |
| Triage, notes, custom-field values, private drafts | Yes | Yes | No |
| Approve replies and work-item changes | With the send permission | With the send permission | No |
| Connections, members, retention, field definitions, recovery, deletion | Yes | No | No |

Everyone with a role sees a connection's name, health and sending identity; only
administrators see its address, backlog and error reasons. A private draft is its
author's alone. An agent's draft is visible to its named reviewer alone.

Programs read, triage, write notes and field values, and ask for a review. They
never send, approve or close. See
[who may do what](../architecture/support.md#who-may-do-what).

## Replies

A reply is text only, to the ticket's own conversation. Sending is the approval
of exactly that text, destination and connection for ten minutes. Any change
needs a new approval. A command's states are `pending`, `submitting`, `queued`,
`accepted`, `sent`, `delivered`, `failed`, `conflict`, `unknown` and `cancelled`.

- Only `sent` or `delivered` confirms a reply, whichever comes first, and only
  once per command.
- A confirmation sets the first response of the cycle the reply was approved in,
  even if the ticket reopened since. It moves the ticket to Waiting on customer
  only when its cycle, status and last customer activity are unchanged.
- An unknown outcome is never sent again. A lookup or echo can settle it, or an
  administrator records `confirmed_sent`, `confirmed_not_sent` or `abandoned`
  with a note. An abandoned send is still looked up.
- If two sources contradict each other about a finished send, the first stays and
  the history records the contradiction.

## Bridge contract

Protocol version 1, as `support/core/src/bridge.rs` and
`support/outbound/src/bridge.rs` read it. Macro calls the bridge, over HTTPS with
a bearer token. It follows no redirects and accepts answers of at most 1 MiB.

| Request | Purpose |
| --- | --- |
| `GET /v1/connection` | `schemaVersion`, `scope`, `channel`, `sendingIdentity`, `capabilities`. Scope and channel must be the configured ones |
| `GET /v1/events?cursor=&limit=` | `schemaVersion`, at most 100 `events`, `nextCursor`, `hasMore`, and optionally `capabilities` |
| `POST /v1/snapshot` | A `cursor` to resume from after a gap |
| `POST /v1/commands` | One approved effect: `commandId`, `conversationId`, `kind`, and `text` or `targetState` with `expectedRevision` |
| `GET /v1/commands/{id}` | The receipt of a command |

### Events

Required in every event: `schemaVersion`, `eventId`, `eventKind`,
`connectionScope`, `conversationId`, `occurredAt` and `history`.

| Kind | Also needs |
| --- | --- |
| `conversation_created` | Nothing; a title or text for it to be a request |
| `message_created`, `message_deleted` | `objectId` |
| `message_edited` | `objectId`, `revision`, `content` |
| `work_item_changed` | `sourceMetadata`: type, title, state, revision |
| `delivery_receipt` | `commandId`, `deliveryState` |
| `availability_changed` | `available` |

- The same `eventId` with the same content is ignored. With other content, the
  copy is set aside and the original stays.
- An event without an `eventId` is kept under an id derived from its content and
  set aside. The feed goes on.
- An edit replaces the text and attachments it describes. One without
  `attachments` removes them: partial fields are not merged.
- An edit that arrives before its message waits for it. A deletion is final, even
  before its message. Otherwise only a newer `revision` counts.
- An unreadable event is set aside and holds back later events of the same object
  only. An administrator replays or discards it.
- A whole event may take 256 KiB of JSON. A bridge replaces a larger one with its
  envelope and `oversized: true`, which is set aside.
- A cursor the bridge no longer serves (`410`, or `cursor_expired`), or a single
  event over the answer limit, stops intake until an administrator resumes the
  channel from a snapshot.

### Commands

- The bridge accepts a `commandId` once. Macro submits it once.
- A receipt has `commandId`, `state`, `order` and `occurredAt`. One whose `order`
  is not above the last is ignored.
- Every event a command caused carries its `commandId`, even before the receipt.
  Macro attaches it to the existing reply, so the reply is shown once. An echo
  without `deliveryState` is itself the public effect.
- `409` with `revision_conflict` means the work item changed. Another `409`, a
  `408`, a `5xx` or no answer leaves the outcome unknown. Any other `4xx` is a
  refusal.
- Only `404` with `{"code":"command_not_found"}` on a lookup says that the bridge
  never accepted a command, and it must refuse that id from then on. Macro
  believes it from ten minutes after submitting.
- A command the bridge forgot, or that stays `queued` or `accepted` for a day,
  becomes unknown (`transport_lost`).

A connection sends only if it declares `commandLookup` and `commandEcho`, plus
`textReplies` or `workItemStates`. Otherwise it is read-only, and its tickets
still take triage and notes.

## Retention

An administrator chooses 1 to 3650 days before any channel can be connected.
After that many days from arrival, even on open tickets, message and note text,
attachment names, drafts, event contents, settled replies and history details are
emptied. A title taken from a message goes with it. Ids and digests stay, so no
replay restores anything. Unsettled sends keep their evidence. Contact and chat
names can stay until the channel or workspace is deleted.

Deleting in Macro never deletes at the provider.

## Proposal against implementation

| Proposal item | Status | What the code does |
| --- | --- | --- |
| WhatsApp on the existing foundation, team-owned | Implemented | Accounts and chats have one owner, a person or a connection; message text is referenced, not copied. `crates/comms/whatsapp/whatsapp_linked/outbound/src/pg/team.rs` |
| One WhatsApp account linked once | Implemented | `identity_jid`, without a device part, is unique across people and workspaces. `crates/comms/whatsapp/whatsapp_linked/outbound/src/pg/session.rs` |
| Telegram through a bridge only | Implemented differently | Also by linking the team's account. `crates/comms/telegram/telegram_linked/outbound/src/pg/team.rs` |
| Azure DevOps through a bridge | Partial | Client and intake rules exist, no bridge does. `support/outbound/src/pg/changes/events.rs` |
| Pull feed with an opaque cursor | Implemented | A page and its cursor commit together; lease, generation and old cursor must still match. `support/outbound/src/pg/connections/feed.rs` |
| Quarantine, replay, resume after a gap | Implemented | `support/outbound/src/pg/connections/quarantine.rs`, `support/core/src/connections.rs` |
| Statuses, reopening, cycles | Implemented | `support/core/src/policy.rs`. Cycle times are in the API and SDK; the app does not show them |
| Follow-ups, manual and automatic | Implemented | `support/outbound/src/pg/tickets/triage.rs`, `support/outbound/src/pg/changes.rs` |
| Follow-up withdraws undispatched replies | Partial | Those Support has not submitted; not those queued for a linked account. `support/outbound/src/pg/tickets/members.rs` |
| Needs review for unknown authors | Implemented | `support/core/src/intake.rs` |
| Work items without comments, scope entry, verified reopen | Implemented | `support/outbound/src/pg/changes/events.rs` |
| Revision-checked work-item state change | Implemented | `support/core/src/service/replies.rs` |
| Immutable approval, checked again at dispatch | Implemented | Part of the command row, not a table of its own. `support/outbound/src/pg/connections/dispatch.rs` |
| No blind resend, lookups, recorded dispositions | Implemented | `support/outbound/src/pg/connections/outcomes.rs` |
| Late confirmation credits its own cycle | Implemented | `support/outbound/src/pg/connections/outcomes.rs` |
| Roles and a separate send permission | Implemented | `support/core/src/policy.rs` |
| Viewer sees destination availability only | Implemented differently | A viewer also sees a connection's health and sending identity. `support/core/src/connections.rs` |
| Human approval only | Implemented | `support/inbound/src/caller.rs`, and again in `support/outbound/src/pg/connections/commands.rs` |
| Private drafts, and agent drafts for a named reviewer | Implemented | `support/outbound/src/pg/tickets/drafts.rs` |
| Queues, filters, search, paging on the server | Implemented | Search is Postgres full text within a workspace. `support/outbound/src/pg/tickets/queue.rs`, `support/outbound/src/pg/tickets/search.rs` |
| Custom fields on database storage | Implemented | One table per workspace, one row per ticket. Filters take checkbox, number, text, select and link fields. `support/outbound/src/pg/fields.rs` |
| CRM company and contact links | Implemented | Each read checks the viewer's own CRM access. No suggestions. `services/document_storage_service/src/support/crm.rs` |
| Unread badge and mark as read | Implemented | Counts active tickets with unread public activity. `support/outbound/src/pg/tickets/members.rs` |
| Notifications to current members only | Implemented | Recipients are chosen at publishing. `support/outbound/src/pg/connections/effects.rs` |
| Support rail, deep links, kept inbox state | Implemented | `apps/web/src/features/support/route-views.tsx`, `apps/web/src/features/support/persistence.ts` |
| Phone triage and replies | Implemented | `apps/web/src/features/support/views/mobile/ticket.tsx` |
| Connection health | Partial | The app shows state, health, last activity, set-aside events and unknown sends. Backlog and reason are in the API only. `apps/web/src/features/support/views/shared/settings-connections.tsx` |
| Protected attachments | Not implemented | Only names, types and sizes are kept; nothing is downloaded or uploaded. `crates/comms/whatsapp/whatsapp_linked/outbound/src/pg/media.rs` |
| No profile pictures for Support | Implemented | Checks skip Support accounts. `crates/comms/whatsapp/whatsapp_linked/outbound/src/pg/pictures.rs` |
| Retention before activation | Implemented | `support/core/src/connections.rs`, `support/outbound/src/pg/connections/purge.rs` |
| Workspace deletion with send evidence kept | Implemented | Waits at most seven days for open sends. `support/outbound/src/pg/connections/purge.rs` |
| Deleting one channel | Added | Not in the proposal. `support/outbound/src/pg/connections/deletion.rs` |
| SDK and agent access | Implemented | Reads, triage, notes, fields and review requests; no sending or administration. `packages/sdk/src/entities/support/namespace.ts` |
| Workspace registered in entity access | Implemented differently | Reachable only through `/support`, by role. `support/outbound/src/pg/tickets/members.rs` |
| Flag with recovery while off | Implemented | `support/core/src/delivery.rs`, `services/document_storage_service/src/support/gate.rs` |
| Traces across approval and submission | Implemented | The command keeps its `traceparent`. `support/outbound/src/trace.rs` |
| Monitoring metrics | Not implemented | Jobs have spans and logs (`services/document_storage_service/src/support/jobs.rs`), and a connection has counters |
| Load targets | Partial | Only search has recorded [timings](../architecture/support.md#limits), from a debug build. There is no recorded result for the p95 targets of the queue, timeline and intake. `support/outbound/src/pg/tickets/search.rs` |

## Not built

- A bridge service for Telegram or Azure DevOps.
- Downloading, showing or sending attachments.
- Metrics for cursor age, backlog, quarantine or send outcomes.
- Support tickets as public events, in Soup, global search or mentions, and
  sharing a single ticket.
- One grid that mixes ticket fields with custom fields.
- SLA calendars, escalation, reports, bulk or automatic replies, a customer
  portal, and matching one person across channels.
- A send budget of Support's own, per person or per account.
