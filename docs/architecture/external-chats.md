# External chats

A chat from another messaging service that a person adds to Macro becomes an
`external_chat` entity: theirs, shared like any other entity, readable without
an account at the provider. There are two providers, usable side by side:
WhatsApp, whose accounts and messages are described in
[WhatsApp linked devices](whatsapp-linked-devices.md), and Telegram, in
[Telegram linked accounts](telegram-linked-accounts.md).

## Model

| Concept | Where |
| --- | --- |
| Entity | `EntityType::ExternalChat` (wire `external_chat`, GraphQL `EXTERNAL_CHAT`) |
| Provider | `entity_kind::ExternalChatProvider` (`whatsapp`, `telegram`); `label()` names it for people |
| Kind | `entity_kind::ExternalChatKind` (`group`, `direct`) |
| Chat | `external_chat`: `provider`, `remote_id` (the provider's id; WhatsApp: a JID, Telegram: `user:`, `chat:` or `supergroup:` and a number), `kind`, name, owner, `state`, history import (`backfill_*`) |
| People | `external_chat_person` (the provider's display name, verified Macro user); the provider names them and gives their picture for reads (`ChatProvider::people`) |
| Pictures | `picture_file_id` (a static file) on senders, people, members and the chat (`ChatProvider::pictures`): what the chat owner's provider account sees, `null` for initials. WhatsApp: `whatsapp_profile_picture`, imported to static files in DSS (`whatsapp_linked_core::pictures`) |
| Messages | `external_chat_message`: one row per `(chat, person, source id)`; `origin` is `remote`, `macro` or `history`; `kind` `message` or `system`; structured `rich` content and `mentions` (provider ids) |
| Reactions, poll votes | `external_chat_reaction`, `external_chat_poll_vote` (per person, latest revision wins) |
| Attachments | `external_chat_attachment` (one per source ordinal, a static file once `ready`); staged bytes in `external_chat_media_blob`; released files in `external_chat_file_deletion` |
| Read state | `external_chat_read_state` (monotone, per viewer) |
| Drafts | `external_chat_draft`: an agent's reply waiting for the person it acts for, at most one per person and chat; a closed one keeps its id without its text |

The provider owns everything about its accounts and transport (for WhatsApp:
`whatsapp_*` tables, including the per-account membership that decides who
may send; for Telegram: `telegram_*`). `external_chat_attachment` still carries
WhatsApp's download state (account, sealed locator, claims).

## Access

Viewing uses ordinary entity sharing: `entity_access` grants (people, teams,
and channels through mentions), link and team sharing on the chat's
`SharePermission`, and access requests at `/entities/external_chat/{id}/...`.
The database holds the one view rule, `external_chat_access_level(chat_id,
sources)`; `external_chat_can_view` and `entity_access`
(`ExternalChatAccessLevelExtractor`, path parameter `chat_id`) both call it.
Only the person who added the chat owns it: they change team and link
sharing and remove it. Mentioning a chat in a channel message shares it with
the channel's current members (View) through the reference-sharing path
(`ReferencedShareItemType::ExternalChat`). Viewing never needs an account at
the provider. Deleting a chat (`cleanup_external_chat`) deletes its grants,
entity record and sharing settings.

### Support-owned chats

A chat belongs to one person (`external_chat.user_id`) or to one Support
connection (`support_connection_id`), never both; Rust reads the pair as
`ChatOwner`. A Support chat has no generic access whatever grants or links
exist: it has no entity record, grants or `SharePermission`,
`external_chat_access_level` answers NULL for it, and `ExternalChatService`
refuses it even with a receipt. It is in nobody's External list and has no
sharing, mentions, access requests, uploads, `external_chat_changed` pushes or
`external_chat_message` notifications (its revisions count as published at
once). Support's routes authorize it by workspace role. A trigger records each
new `effect_revision` in `support_chat_changes` in the same transaction, which
Support projects onto tickets. Its attachments are stored as `failed` metadata
without a locator: static files cannot be revoked, so nothing is downloaded.

Support's retention sets `external_chat_message.purged_at` and empties the
row. The row's ids stay, so a replay, edit or history page finds it and
restores nothing. `deleted_at` still means the sender deleted the message.

## API

DSS serves the generic API at `/external-chats` (operation ids
`external_chat*`) and each provider's account API beside it (`/whatsapp`, `/telegram`).

| Route | Purpose |
| --- | --- |
| `GET /external-chats` | chats the caller can view, with unread counts and send eligibility |
| `POST /external-chats` | add `{provider, remoteId, kind}` from the caller's own provider account |
| `GET`, `DELETE /external-chats/{chat_id}` | detail (`members`, sharing, limits); stop syncing (owner) |
| `GET /external-chats/{chat_id}/messages[/{message_id}]` | newest-first pages (`before` cursor) |
| `POST /external-chats/{chat_id}/messages/attachments` | attachment states by message id |
| `POST /external-chats/{chat_id}/read` | advance the viewer's read position |
| `GET`, `PATCH /external-chats/{chat_id}/permissions` | the Share dialog |
| `GET`, `POST /external-chats/{chat_id}/sends` | open sends; send from the caller's own account |
| `POST /external-chats/{chat_id}/attachments` | stage one file for a send |
| `POST /external-chats/{chat_id}/delivery` | send progress by intent or message id |
| `GET`, `POST /external-chats/{chat_id}/draft` | the caller's waiting draft or `null`; an agent leaves one (`{text}`) |
| `DELETE /external-chats/{chat_id}/draft/{draft_id}` | the caller dismisses their draft |

Summaries and details carry `provider` and `kind`. When the viewer can't
send, `sendReason` says why: `no_account`, `disconnected`, `not_added` (their
account hasn't added this chat), `auto_delete` (Telegram only: messages here
delete themselves), `not_allowed` (not in it, or may not post now) or
`unavailable` (removed). While a provider can't be asked, its chats
are still listed, with `canSend` false and no `sendReason`, and the other
provider's are not affected. Sends and uploads take the person's session or
their own API credential, adding only their session; bots, harnesses and
internal callers never send. An agent's program (an agent-signed token or a code-mode
request) sends only with `userConfirmation` quoting the user's approval, as
for email; otherwise the send answers 403 `confirmation_required`. These rules
are the same for every provider: whatever may read or send in a WhatsApp chat
may do so in a Telegram chat it has access to. Only the person's own session
links an account, reads its codes, starts an import or disconnects. Agents,
routines, code mode, bots and API credentials are refused (`by_program`).

### Importing earlier messages

Adding a chat imports nothing; only its owner starts that. `backfill.state` says
where it stands:

| State | Meaning |
| --- | --- |
| `waiting_for_phone` | WhatsApp: the owner can import, with their phone |
| `waiting_for_message` | WhatsApp: nothing to start from until someone posts |
| `ready_to_import` | Telegram: the owner can import; no phone is needed |
| `pending`, `running` | importing |
| `done` | everything the provider had within the limits is here |
| `partial` | stopped at 500 messages or 90 days before the chat was added |

The web app shows the owner an **Import** bar in the two states that wait for
them.

### Drafts

An agent's program can leave a reply for the person it acts for instead of
sending: `POST .../draft`. It needs no `userConfirmation`, since nothing leaves
until the person sends it. Everyone else is refused: the person's own session or
API credential, owner routines, artifact pages, account managers, bots and
harnesses. The text is checked like a send's, and the person must be able to
send in the chat now, or the draft is refused as their send would be. A new
draft replaces the one that waits and gets a new id. Only that person reads or
dismisses it, in their own session; a draft that isn't theirs is a 404. Other
viewers and notifications never learn of it: viewers may re-fetch on the chat's
`external_chat_changed`, which names only the chat. No log holds its text; a
request's trace names its route, as for every request.

A draft is sent with `POST .../sends`, its id as the `idempotencyKey` and the
text as edited. The provider closes the draft in the transaction that records
the send (`external_chat_outbound::pg::close_sent_draft_in`), so either both
happen or neither, and a refused send leaves the draft waiting. Repeating the
send returns the original; other text with the same id is a `conflict`, as for
any key. A draft that was replaced or dismissed answers 409 `draft_closed` and
nothing is recorded: re-fetch the draft, and don't send its text under a new
key. A key that names someone else's draft, or one in another chat, is an
ordinary key.

Creating, dismissing and sending all lock the chat's row before the draft's, so
they happen one after another. A closed row stays without its text, to tell its
id from a new key, until the chat or the person is deleted. Support's sends
don't come this way; its drafts are its own.

## Live updates

Writes that change what a page shows signal `external_chat_changed` in the
writing transaction: `{scope: "chats", provider, account_id}` for an account's
own chat list, `{scope: "chat", chat_id}` for a chat. DSS coalesces a burst and pushes
a bare connection-gateway message `external_chat_changed` with
`{scope: "chats"}` to the account's owner or `{scope: "chat", chatId}` to
everyone who can view the chat; the page re-fetches. A `chats` signal without a
`provider` is WhatsApp's: its session service sent none before Telegram.

## Notifications

A new live message (origin `remote` or `macro`, not a system line) signals
`external_chat_effects`; DSS drains the outbox and sends an
`external_chat_message` notification (`{provider, chatName, messageId}`,
body "New WhatsApp message" or "New Telegram message", collapse key `external_chat:<id>`) to directly
shared users, team and channel members, and link viewers who have read the
chat, except the verified sender. History, system lines, replays, edits,
reactions and poll votes never notify. The message id is the notification id.

Released clients still name the pre-rename `WHATSAPP_GROUP` entity type and
`GraphqlWhatsappGroupMessageMetadata` in their GraphQL documents, so the
schema keeps both as inert stubs, marked for removal after 2026-11-30: the enum
value is rejected as input and the uninhabited type is never returned.

## Attachments

Bytes arrive in `external_chat_media_blob` (a provider download, or a file
staged for a send) and DSS stores them as a static file owned by the chat's
owner or the uploader, like Chat's media: anyone holding the file id can read
it, and unsharing doesn't take back an id already seen. A file no attachment
references any more is queued in `external_chat_file_deletion` by a trigger
and deleted from the static file service by DSS's drain.

## Deleting a user

Deleting a Macro user deletes their linked accounts without logging them out at
the provider, for WhatsApp and Telegram alike. Macro keeps no key to such a
session, but it stays in the person's list of linked devices until they end it
there or the provider does. Disconnect first to avoid that.

## Code

`crates/comms/external_chat` is the provider-neutral domain: timeline and read
state, sharing, sends, uploads, attachment import, notification effects, the
`external_chat_changed`/`external_chat_effects` signals, the
`/external-chats` router and the Postgres adapters for the `external_chat*`
tables. It reaches a provider only through its `ChatProvider` port
(accounts, who can send, members and names, adding and detaching, the send
outbox); `ExternalChatService<P: ChatProvider>` is generic over it, with no
trait objects or registry. DSS's `Providers` implements it for both: it matches
on the chat's provider, and splits a batch by provider and answers in the order
asked. `crates/comms/whatsapp/whatsapp_linked` implements the port
(`WhatsAppProvider`) and keeps everything WhatsApp: pairing, the account's
chat list (with saved contacts) and phone-number lookups, rosters, ingest,
dispatch and the `/whatsapp` router; its ingest
writes the generic tables with `external_chat_outbound::pg` helpers.
`crates/comms/telegram/telegram_linked` does the same for Telegram, behind
`/telegram`. Dependencies point from a provider to `external_chat`, never back.
DSS composes `ExternalChatService<Providers>` in `src/external_chat.rs`. The web app's conversation is
`features/external-chat`; the External tab lists every provider's chats
(`features/external-view`).

## Follow-ups

- Soup and search registration; External, links and notifications are the
  entry points.
