# WhatsApp linked devices

The WhatsApp provider of [external chats](external-chats.md). Each person
links their own WhatsApp account as a device (QR), adds groups and direct
chats they already have, and each added chat becomes an independently shared
`external_chat` entity with provider `whatsapp`. Each person sends from their
own account. Ported from the domain logic of #8304; the Go session service and
its HTTP API were replaced. Sharing, the generic API, live updates,
notifications and attachment storage are in
[External chats](external-chats.md); this page covers the WhatsApp side.

## Processes

```
Web app ──REST──▶ DSS ──── MacroDB ◀──── whatsapp_session_service (N replicas)
                         rows + NOTIFY      one task + one client per leased account
```

- **DSS** serves `/whatsapp/*` (account, pairing, chat list;
  `crates/comms/whatsapp/whatsapp_linked/inbound`) and `/external-chats/*`
  (`crates/comms/external_chat/inbound`, with `WhatsAppProvider` from
  `crates/comms/whatsapp/whatsapp_linked/core/src/provider.rs` as its `ChatProvider`),
  authorizes people, writes chats and send intents, and publishes
  notifications.
- **Session service** holds each account's advisory lock, runs the WhatsApp
  socket, and calls `whatsapp_linked_core::session::SessionService`
  in-process. There is no service-to-service HTTP.

Every payload is JSON `{"id": "<uuid>", "traceparent": "…"}`
(`external_chat_changed`: `{"scope": "chats", "provider", "account_id"}` or
`{"scope": "chat", "chat_id"}`, plus `traceparent`), so the receiver's span
joins the sender's trace.

| Signal | Id | Sent by → read by | Meaning |
| --- | --- | --- | --- |
| `whatsapp_pairing_requested` | pairing | DSS → session | start, update or stop (cancelled) pairing |
| `whatsapp_send_requested` | account | DSS → session | claim pending sends |
| `whatsapp_roster_requested` | account | DSS → session | refresh the account's group list (at most every 30 s) |
| `whatsapp_lookup_requested` | account | DSS → session | answer pending phone-number lookups |
| `whatsapp_history_requested` | account | DSS → session | the owner started an import |
| `whatsapp_picture_staged` | account | session → DSS | a profile picture is ready to store |
| `whatsapp_account_changed` | account | DSS → session | consent or added chats changed; re-read |
| `whatsapp_account_released` | account | session ↔ session | lease handed over |
| `external_chat_effects` | message | session → DSS | a message notification revision is ready |
| `external_chat_media_ready` | blob | session → DSS | attachment bytes are ready to import |
| `external_chat_changed` | scope | session/DSS → DSS | something a page shows changed; DSS pushes it |

## Ownership and fencing

`whatsapp_linked_account.lease_epoch` is bumped by `begin_lease` when a replica
takes an account. Every session-service write locks the account row at that
epoch; a stale epoch fails with `Fenced` and the replica must stop the account.
`generation` is separate: it counts explicit consent (pairing, disconnect,
logout) and fences memberships and send intents.

## When KMS refuses

Each device's stored keys are sealed under a data key that KMS wraps. Only a
ciphertext KMS rejects, or a stored value that does not open, makes the device
unreadable (`is_unreadable_device` in
`crates/comms/whatsapp/whatsapp_store_pg/src/error.rs`). The account is then
`logged_out` and its owner links it again. Any other refusal, such as a missing
permission or a disabled or wrong key, is treated like an outage: the device
stays, the account is tried again, and it works once the key or permission is
put right.

## Support accounts

An account belongs to one person or to one Support connection
(`whatsapp_linked_account.support_connection_id`). `PgWhatsAppRepository`
implements Support's `support_core::ports::TeamAccounts` over the same tables,
signals and session service (`outbound/src/pg/team.rs`); callers check the
workspace role first.

- `identity_jid` is unique across both kinds. A number linked anywhere, now or
  before, is refused and the account that has it is not disturbed.
  Disconnecting does not free the number, unlike
  [Telegram](telegram-linked-accounts.md#one-user-one-connected-account);
  deleting the Support channel does.
- The device's data key is bound to the connection
  (`macro:support-connection-id`) where a person's is bound to their user id.
  Neither context may ever change.
- Only enrolled chats are observed. Enrolling again after leaving returns the
  same chat. Import starts for one chat at a time.
- Profile pictures are never tracked and attachments never downloaded.
- `enqueue` records one `whatsapp_send` per `support_command_id`, under the
  command's lock and only while it is `submitting`. `begin_dispatch` checks
  again, in the transaction that records the dispatch, that the command is
  still open (`submitting`, `queued` or `unknown`, with no disposition) and
  unexpired, the approver may send and has been a member since before
  approving, the connection is active at the approved generation, the chat is
  enrolled and the workspace exists. A refusal is final: the send becomes
  `failed` with a reason code and never returns to `pending`. Taking away a
  member's send permission cancels their replies not dispatched yet, so giving
  it back revives none.
- Lock order: member, connection, conversation, command, then the account and
  the chat. The workspace row is only read.
- The session service sends Support replies only while the service-wide
  `enable-support` flag is on (`outbound/support_flag.rs`; an unreadable flag
  is off), asked before each claim and each dispatch. A reply held back stays
  `pending` and expires 10 minutes after it was queued like any other. Intake
  goes on while the flag is off: messages of enrolled chats are stored and
  reach Support when it is on again, since WhatsApp does not deliver them
  twice. Personal accounts do not depend on the flag.
- A dispatched send without an outcome becomes `unknown` when the account is
  disconnected or logged out, or after 5 minutes (DSS's sweep). It never
  returns to `pending`; a later answer or echo still settles it. This holds for
  personal sends too.

- Deleting the channel ends the consent, cancels a live pairing and frees the
  number (`release`), but the account row stays while `whatsapp_device_linked`:
  the keys that can log the device out go with it. The device is stored before
  a pairing is confirmed to the phone, so a scan at that moment is caught too.
  Until the device is gone the account counts as needing a replica
  (`whatsapp_unlink_due`): one takes it, connects, logs out and lets it go, and
  the next rescan repeats a logout that failed.

### Messages missed while unlinked

WhatsApp does not deliver to a new device what was written while the old one
was logged out. When a Support account is unlinked, each active chat records
`external_chat.missed_since` (its last stored message) and `backfill_after`
(the import state to return to), and becomes `waiting_for_message`. After
pairing again, the phone's chat list makes the chat importable, or closes the
gap at once when its newest message is already stored, or when it names no
message and the chat was last active no later than `missed_since`. The
connection shows the gap (`TeamAccount::chats_to_import`) until every chat is
imported.

`import_history` then reads back to `missed_since`, without the limits of an
ordinary import, and answers `Conflict` when there is nothing to import. A page
excludes the message it starts from, so the newest missed one
(`missed_newest`) is requested by itself. WhatsApp stamps whole seconds: when
the chat list does not tell which of several messages of the newest second is
the last, each is requested (at most ten besides the first,
`MessageAnchor::same_second`). If the phone leaves that unanswered three times,
or it cannot be asked because a group message names no sender, the import ends
as `partial`. A page that brings nothing older than the last one is a repeated
answer and changes nothing; the request made since then stays open until it is
answered or times out. Imported messages from
`missed_since` on have `external_chat_message.missed`, and Support shows them
as new. Events stored but not applied before the logout wait and apply once
their chat is observed again. Personal accounts have none of this.

A direct chat enrolled while WhatsApp named the customer only by LID keeps that
address. Once the number is known, the chat list and history pages name both
(`alternate_jid`), and what they say is stored under the enrolled one, also
what the list said before under the other. If both addresses are enrolled, the
two chats stay apart: everything new belongs to the number's chat, the LID's
chat keeps what it has, and its imports end. The number's chat takes over the
LID's gap from the earlier `missed_since`; an administrator then imports it
again from the newest message. A page the LID's chat had asked for proves
nothing about the number's gap and is not counted.

### Senders known only by LID

A Support chat stores them at once under the LID instead of quarantining them.
When WhatsApp itself pairs the LID with a phone number (a message with both, or
the group's roster), the two people become one: messages, reactions and votes
move to the person with the number and keep their ids, and an edit or deletion
filed under the other address is applied. Names and equal message ids never
join people, and two people who each have a number stay apart. This holds in
Support's direct chats too, where the customer writes under the chat's own
address.

## Pairing

DSS `connect` creates or reuses the person's account (`pairing`, generation +1)
and a five-minute `whatsapp_pairing` row, then signals. The session service
sets whatsmeow's linked-device OS name to `macro-whatsapp`
(`whatsmeow::store::set_os_info("macro-whatsapp", [1, 0, 0])`) at startup so
new pairings appear as `macro-whatsapp` under WhatsApp → Linked devices instead
of whatsmeow's default `"whatsmeow"` (existing linked devices keep the name
recorded at pairing time until re-paired). The replica reports QR
or pairing codes with `update_pairing`; the browser polls `GET pairing/{id}`.
`Success` connects the account only if the identity matches a reconnect's
expected identity and belongs to no other person. Cancel and expiry end the
attempt and disconnect a pairing account. Codes are cleared when the
transaction ends.

## Groups and adding chats

`whatsapp_roster` is each account's view of its groups. The replica
rewrites it on connect and reconnect, updates single groups from live WhatsApp
group events (joined, left or removed, name or participant changes), and
refreshes the whole list when a page asks: opening the WhatsApp page
(`GET /whatsapp/chats`) or a chat (`GET /external-chats/{id}`) returns stored
data and signals `whatsapp_roster_requested`, which each account's runner honours
at most once per 30 s. There is no periodic refresh and no freshness rule:
adoption and can-send read the stored roster, and WhatsApp's own rejection of
a send is the final check.

Groups with disappearing messages are added like any other: Macro keeps their
messages permanently, the roster keeps WhatsApp's timer
(`GroupInfo.disappearing_seconds`, shown on the detail), and Macro's sends
carry it as `contextInfo.expiration` so members' phones expire them like their
own. A community's own entry (`community_parent`) has no messages and can't be
added; its groups and announcement group (`community_jid`, named on the chat
list and detail as `community`) are ordinary groups, the announcement group
under the usual admins-only posting rule.

Adding (`POST /external-chats` with `{provider: "whatsapp", remoteId, kind}`;
the kind must match the JID) makes the chat the adder's own entity: one live
`external_chat` per (owner, provider, remote id), so two people adding the
same WhatsApp group get two Macro chats, and adding it again returns the
existing one. No team is involved. It registers `EntityType::ExternalChat`,
grants the adder Owner through `entity_access`, and records their account's
`whatsapp_chat_membership`. The name always follows WhatsApp: the subject, or
for an unnamed group the other members' names ("Ana, Ben, +2"), updated when
the owner's account sees a change. `GET /whatsapp/chats` marks each WhatsApp
chat with the caller's own external chat (`added`) or, when they have none,
one shared with them by someone else (`shared`, with its owner).

`whatsapp_chat` is each account's chat list as WhatsApp Web shows it, groups
and direct chats: name, last activity, archived and pinned, and the newest
known message (the anchor). WhatsApp's history sync right after pairing fills
it (initial, recent and full bundles; push-name bundles rename direct chats);
live messages in any chat bump activity and add new chats; push-name, archive
and pin updates change existing rows. The phone's saved contacts (address-book
names from app state) are listed as direct chats with no activity, so the owner
can start a chat with someone never written to: all of them on connect and
after each app-state sync, each contact change as it arrives; a row that didn't
change signals nothing. It never holds message content.
`GET /whatsapp/chats` merges it with the roster (the roster names groups and decides
which groups can be added), newest first, and gives a direct chat's phone
number.

Anyone else is reached by phone number: `POST /whatsapp/lookups {phoneNumber}`
(E.164; the owner's own session only, at most 20 per account per hour, since
WhatsApp bans accounts that check many numbers) records a `whatsapp_lookup`
and signals `whatsapp_lookup_requested`; the session holding the account asks
WhatsApp once (`IsOnWhatsApp`, which also stores the number's LID pairing) and
records `found`, `not_on_whatsapp` or `failed`. A found number joins the chat
list as a direct chat by phone number, so the ordinary add accepts it; the web
polls `GET /whatsapp/lookups/{id}`, then adds and opens the chat. A lookup still
pending after 60 seconds reads as `failed`. Lookups are deleted an hour later,
and with the account's consent.

Profile pictures are stored per observing account and JID
(`whatsapp_profile_picture`), because WhatsApp's privacy settings show a
picture to some accounts and not others; a chat shows the pictures its
owner's account sees, as it shows that account's contact names. Only added
chats are tracked: the group or direct chat when it is added and each new
sender who is not a Macro user, never the unadded chat list (bulk picture
queries for strangers get accounts banned). Chats and people added before
pictures were tracked are backfilled the same way, all due at once for the
budget to pace. Detaching a chat stops tracking (and deletes the files of)
the pictures no other added chat of the owner shows. The session holding the account
checks due pictures one at a time, 3 s apart, within 60 per hour and 100 per
day per account (counted in Postgres, so the budget survives a replica move),
and pauses 15 minutes, doubling up to 6 hours, when WhatsApp answers 429. It
asks for the preview with the id it already stores, so an unchanged picture
downloads nothing, and downloads a new one at once (its URL expires),
staging the bytes on the row. DSS stores them as a static file owned by the
account's owner (`static_file_id`, the only column the read path joins on);
a replaced, hidden or removed picture's file is deleted like a released
attachment. Hidden (401) and unset (404) pictures show initials. Pictures
are checked again about weekly (hidden ones fortnightly), and at once when a
`picture` notification brings another id.

Direct chats are added like groups (`external_chat.kind = 'direct'`,
`remote_id` the other person's JID, by phone number when known) and named after the
person as the chat list names them. The owner's account is the only member: it
observes the chat from adoption on (renewed on every full roster refresh), and
only the owner sends; people it is shared with read. Someone else's chat with
the same person is their own conversation, never "shared with you". WhatsApp
addresses a direct chat by LID or phone number: each message carries the
chat's other address (`InboundEvent.chat_alternate_jid`, from the message or
the LID store) and the session gate files it under whichever the chat was
added by; history is requested in the chat as the phone keys it (by LID).
An account paired before the list existed only gets groups and chats with new
messages: WhatsApp sends the full list once, at pairing.

Earlier messages come only from the owner's phone, and Macro asks it only
when the owner presses **Import**. Every request wakes WhatsApp on the phone;
on iOS one it can't finish in the background shows "Syncing with WhatsApp on
Other device stopped", so nothing asks on a timer, on reconnect or on adding.
Adding a group sets `backfill_state = 'waiting_for_phone'` (the import needs the
phone) when a message of the chat is known to start from (the chat list's
anchor, or a stored message the account saw), else `waiting_for_message`:
nothing to import from until someone posts; the chat's first message (live,
history sync or chat-list update) makes it `waiting_for_phone`. A direct chat
with no known message (a saved contact or looked-up number) starts `done`:
there is nothing earlier to import, and its first message arrives live. If a
chat update later brings a message from before the chat was added (the phone
had history after all), it becomes `waiting_for_phone`.

The web shows the owner an import bar in each chat that is
`waiting_for_phone`, and on desktop a closable bottom-right prompt covering all
of them ("open WhatsApp on your phone … **Import**").
`POST /whatsapp/history-import` (the owner's own session) moves those chats
to `pending` and signals `whatsapp_history_requested`; the replica holding the
account then asks for the anchor message itself when it predates adoption (a
placeholder resend) and for pages of 50 messages before the oldest imported
one (history sync on demand), each answered page asking for the next, until
the phone has nothing older (`done`) or 500 messages / 90 days (`partial`). A
request unanswered for 60 s puts the chat back to `waiting_for_phone`, and the
prompt returns; it is never retried otherwise. WhatsApp's group info carries no
message id, so a quiet chat of an account paired before the chat list existed
has no other anchor. A resend is found by the message's key, so it needs the
author: history names none in a direct chat, where a message that is not the
account's own is the other person's; a group message without one is not asked
for, only the pages before it. Imported messages are ingested as history (origin
`history`): no notifications, no unread, deduplicated with live messages by
source id, and only into the owner's own chats, which replaces the
adoption-time boundary for them. The cursor (`backfill_cursor`) is WhatsApp's
`{id, at, fromMe, senderJid}`.

Viewing, sharing, live updates and notifications are the generic external
chat rules ([External chats](external-chats.md)). Viewing needs no connected
WhatsApp account or remote membership; leaving WhatsApp or disconnecting keeps
established access and history; roster updates never create sharing grants.

## Inbound, timeline and notifications

The replica keeps only events for added chats, persists them before ACK and
calls `ingest_event`. Unadopted events never enter storage. Every observer converges
on `(chat, verified person, source id)` in `external_chat_message` (origin
`remote`); messages do not reference native comms storage. Sender associations use verified phone/LID
aliases: WhatsApp's from-me flag makes the sender the account's own identity,
and the session service fills the other half of a sender's pair from the
account's LID store (ingest also from the account's roster). Identities still
ambiguous are quarantined and retried (personal accounts; see
[Senders known only by LID](#senders-known-only-by-lid)). Missing reaction/revision targets
are deferred. Edits follow source revision order; deletes are permanent tombstones.
Reactions and media live in `external_chat_reaction` and `external_chat_attachment`.
A sender's WhatsApp name (`external_chat_person.display_name`) comes from the
message, else from the account's contact store, which keeps the names WhatsApp
sends with history sync and earlier messages (history messages carry none).
Contact-store failures log a warning and leave the sender unnamed; they do not
prevent ingestion. Roster reads complete missing participant names from contacts.
Reads name people (senders, reactors, voters, members, mentions) in
`whatsapp_linked`'s `domain::people::ChatNames`: the chat owner's chat-list
name for any of their aliases (their address book), else that WhatsApp name,
else their phone number, so nothing needs backfilling when a contact is saved
or renamed.

Besides text and media, a message may carry structured content in
`external_chat_message.rich` (`external_chat_core::rich::RichContent`):
polls, locations, contact cards and WhatsApp events, plus `mentions` (WhatsApp
ids the text @-mentions) and `forwarded`. Poll votes are decrypted by the
replica with the poll's message secret and kept per voter in
`external_chat_poll_vote` (latest revision wins); history pages bring them
already decrypted. System lines (`kind = 'system'`) record what happened in a
group: live `w:gp2` notifications (subject, description, disappearing timer,
members added, removed, left, joined by link, promoted, demoted; each gets a
stable synthetic source id), group icon changes, pins, call logs and the stub
messages of history pages (including group creation). They never notify and
never count as unread. The timeline resolves the ids in mentions, system lines
and votes to names (people seen in the group, then the roster, then the phone
number). View-once media is kept and shown like any media (marked
`view_once`); shapes Macro does not read stay readable placeholders. Attachments keep WhatsApp's declared width, height and length,
and whether WhatsApp shows them as a sticker, GIF or voice note.

Reads, unread counts and notifications follow the generic rules
([External chats](external-chats.md)).

## Sending

DSS records a `whatsapp_send` intent (idempotency key, request digest, chat
sequence, the request's `traceparent`) only while the sender's account is
connected, observing and allowed to post. A request repeating an intent key
returns the stored send, whatever changed since; a different payload with the
same key conflicts. The dispatch span joins the recording request's trace. The replica claims pending sends in chat order, calls
`begin_dispatch` with the WhatsApp message id it will use (all facts are
re-checked; this is the point of no return), submits, then calls
`record_send_outcome`. An acceptance writes the group message with the
sender's identity; the later echo converges on it. A replica that dies after
`begin_dispatch` leaves the send `unknown`; it is never sent again, and a later
echo settles it. Unattempted intents expire after ten minutes. Edits and
deletes are limited to the sender's own messages for ten minutes.

## Rollout and incidents

The web flag `enable-whatsapp-linked` is the only rollout gate; DSS always
serves `/external-chats` and `/whatsapp`. To stop all WhatsApp traffic (receiving and sending),
scale the session service to zero tasks: accounts stay `connected`, history and
access are kept, and sends recorded meanwhile expire unsent after ten minutes.
Replicas pick every account up again when scaled back. Prod runs two replicas
and dev one (`infra/stacks/whatsapp-session-service/service.ts`); with two, a
deploy hands every lease to a running replica. A deploy restores the task
count. Prod deploys with each published release.

## Media

Inbound attachments are reserved per ordinal at ingest, with the download
locator sealed by the session service under the observing account's key. That
account's replica claims the download (`claim_media_imports`), checks the
SHA-256 and hands over the bytes (`complete_media_import`), which wait in
`external_chat_media_blob` until DSS (signal `external_chat_media_ready`) stores
them as a static file ([External chats](external-chats.md#attachments)).
Ready bytes are never rewritten. Failures retry with backoff and then expose
an `unavailable` attachment state; message bodies remain plain WhatsApp text.

Outbound: the attachments route stages one file per send in the blob table;
`ReplyContent::Media` names it, the replica fetches it with `outbound_media`,
and on acceptance it is imported as the message's static file, owned by the
sender.
Staging reads the file's pixel size and length from its headers
(`domain::shape`: image headers, MP4 `tkhd`/`mvhd`, Ogg/Opus granule); the
sent WhatsApp message and the stored attachment carry them like received ones.
A text send may @-mention participants (`ReplyContent::Text.mentions`, their
WhatsApp ids; the text names each as `@<digits>`); the replica sends them as
the message's `mentionedJid`.

## Passkey pairing

When WhatsApp asks for a passkey, the replica reports `PairingUpdate::Passkey`
with the WebAuthn request options, shown as `PairState.challenge`. The owner's
native authenticator posts the assertion to `pairing/{id}/passkey`; DSS stores
it on the pairing row and signals; the replica takes it once
(`take_passkey_response`) and forwards it.

## Durable inbound

The replica persists each event with `enqueue_inbound` before acknowledging it
to WhatsApp, then ingests asynchronously with `replay_deferred`.

## Send request budget

DSS accepts at most one deliberate WhatsApp send request per second per
user, shared across chats and DSS replicas through its existing Redis rate
limiter. The domain consumes the budget before evaluating a new send (a replayed
intent key does not); requests that later fail still count. Exhaustion returns `429` with code `rate_limited` and
`Retry-After: 1`; an unavailable counter fails closed with `503`. This does not
retry a send or change its idempotency key or unknown-outcome reconciliation.

Only the person who owns a connection sends from it, using their session or their
own API credential, including a verified Macro API JWT with signed agent attribution.
The domain resolves the sending account from the authenticated person, never from
the chat owner or request input. Media uploads follow the same owner policy.
Bot, harness and internal principals never send, including bots acting for a user.
Pairing reads (including QR codes and passkey challenges) and account/access
controls require the person's bearer session; API credentials cannot perform them.

## Follow-ups

- Participant receipts are stored but not shown.
