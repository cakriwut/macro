# Telegram linked accounts

The Telegram provider of [external chats](external-chats.md). A person links
their own Telegram account by QR code and adds private chats, basic groups and
supergroups they already have. A [Support](support.md) connection links an
account the same way. Sharing, the generic API, drafts, notifications and
attachment storage are in [External chats](external-chats.md). Why it is built
this way, and what was left out, is in the
[design record](../design/telegram-external-chats.md).

## Processes

```
Web app ──REST──▶ DSS ──── MacroDB ◀──── telegram_session_service
                         rows + NOTIFY      one MTProto client per leased account
```

- **DSS** serves `/telegram` (`crates/comms/telegram/telegram_linked/inbound`)
  and `/external-chats`, authorizes people and records send intents.
- **Session service** (`services/telegram_session_service`) holds each account's
  advisory lock, runs its client and writes through the domain in-process. It
  has no HTTP API besides `GET /health`. The supervisor, locks and listener are
  `crates/comms/linked_session`, shared with WhatsApp's service.

| Signal | Id | Meaning |
| --- | --- | --- |
| `telegram_login_requested` | login | start, update or stop an attempt to link |
| `telegram_send_requested` | account | claim pending sends |
| `telegram_chats_requested` | account | read the chat list again (at most every 30 s) |
| `telegram_history_requested` | account | the owner started an import |
| `telegram_account_changed` | account | consent or added chats changed |
| `telegram_account_released` | account | another replica may take the account |

Telegram ends a key that two connections use at once. So besides the lock and
the `lease_epoch` that fences every write, the account row holds `held_until`: a
replica extends it by 30 seconds at a time, and gives the account up 10 seconds
before it ends if it can't. The next replica does not connect before then
(`services/telegram_session_service/src/domain/hold.rs`).

## Stored session

`crates/comms/telegram/telegram_store_pg` keeps data centre keys, peers with
their access hashes, and the update state in Postgres, sealed under a data key
per session. KMS wraps that key, bound to the account and its owner (a user or a
Support connection). Access hashes never leave the session service.

Only a ciphertext KMS rejects, or a stored value that does not open, makes a
session unreadable. It is then logged out if its key still works, and the
account must be linked again. An outage, a missing permission, or a disabled or
wrong key changes nothing stored: the account is tried again.

## Linking

`POST /telegram/connect` starts an attempt of five minutes, or returns the live
one. The code changes about every 30 seconds. An account with two-step
verification moves to `password_required`:

- DSS seals the password with KMS, bound to the account and the attempt.
- The session service takes it from the row once and opens it. Telegram gets a
  proof, not the password.
- A wrong one sets `passwordRejected`, and the person can try another.

The account connects only after the key, home data centre, identity and first
update state are stored. Only a person links: `/connect`, `/login/{id}` and its
password refuse every program.

### One user, one connected account

A Telegram user is connected once across people and Support connections. A
refused login names its reason in `failure`:

| `failure` | When |
| --- | --- |
| `account_in_use` | another account is connected as this user now |
| `different_account` | the account was linked to another user before, and this is a plain reconnect |

Disconnecting, or a logout by Telegram, is enough to link the user elsewhere, so
an account moves between External and Support that way. Its chats do not move:
they stay with the old account and go on only if that one is linked again as the
same user. Linking on purpose as another user (`replace`) stops syncing the
private chats and goes on with the groups; all history stays.

### Disconnecting

`POST /telegram/disconnect` ends consent at once: sends not yet dispatched fail
and dispatched ones become `unknown`. The session service then logs the session
out at Telegram and drops its keys. A logout that fails keeps the keys and is
tried again. If the stored session can't be read, only the person can remove it,
in Telegram under Settings → Devices.

## Chat list and adding

`telegram_chat` mirrors the account's list, main and archive. It holds no message
content. Broadcast channels, bots, secret chats and Telegram's own service
account are not listed.

Adding takes a chat from that list and never joins or creates one. It is refused
for the chat with oneself, a group the account is no longer in, and a chat with
an auto-delete timer. Only the owner's account observes and sends in an added
chat, groups included.

| `remote_id` | Chat |
| --- | --- |
| `user:<id>` | private chat |
| `chat:<id>` | basic group |
| `supergroup:<id>` | supergroup |

A basic group that becomes a supergroup stays the same Macro chat, with its
shares and history. `telegram_chat_peer` keeps the old peer, and an import reads
the supergroup first and then the basic group. If the owner had added the
supergroup too, both chats stay and the old one takes no more sends.

A supergroup with forum topics is added whole. Topics are not shown, and a send
names none.

## Receiving

The service keeps only events of added chats, and stores them in the same
transaction as the update state that covers them (`telegram_inbound`). A crash
replays them; it does not skip. Private chats and basic groups number messages
per account, so `telegram_message_ref` maps an id to its chat when Telegram
deletes a message without naming one.

When Telegram no longer has the updates in between, the affected chats can be
imported again (see [History import](#history-import)).

Text is kept plain, and a link behind text is written out after it. Polls,
locations, contact cards and lines about the group are shown. Macro never marks
a chat as read in Telegram.

### Auto-delete, self-destructing and protected content

WhatsApp's disappearing messages are kept; Telegram's are not.

| Case | What happens |
| --- | --- |
| Adding a chat with a timer | Refused (`auto_delete`), and checked again under the account's lock |
| The timer goes on after adding | The chat stays and can be read. Messages already stored stay |
| A message with a timer, live or imported | Stored as the notice "Self-destructing content isn't kept in Macro", without text or file |
| A stored message later turns out to have a timer | The notice replaces its text and files |
| Sending while the timer is on | Refused: `sendReason` is `auto_delete`. A send already queued fails with `chat_auto_deletes` |
| Telegram says a message just sent deletes itself | The notice takes its place; its text and staged file are removed from the send too |
| The timer goes off | Sending works again |
| Someone else's protected content | Stored as "Protected content isn't kept in Macro". The account's own messages are kept. A group not known to be unprotected counts as protected |

## History import

Telegram's servers hold the history, so no phone is needed and a Telegram chat is
never `waiting_for_phone`. The state that waits for the owner is
`ready_to_import`. These set it, in
`crates/comms/telegram/telegram_linked/outbound/src`:

| Set by | When |
| --- | --- |
| `pg/adoptions.rs`, `pg/team.rs` | the chat is added or enrolled |
| `missed_in` in `pg.rs` | the account is disconnected or logged out, or Telegram no longer has the updates in between |
| `failed` in `pg/backfill.rs` | Telegram refused the history |

Nothing imports by itself. In External the owner starts it from the **Import**
bar, which posts `/telegram/chats/{chat_id}/history-import`. In Support an
administrator uses **Import earlier messages** beside an enrolled chat. That
button does not depend on the state; the server refuses when there is nothing to
import.

The import becomes `pending`, then `running`, and reads pages of 100 from the
newest message back. It ends `done` at the beginning of the history, or
`partial` at 500 messages or at 90 days before the chat was added. Imported
messages are not unread and do not notify.

After a gap, a personal chat is read again from the newest message under the same
limits, so a longer gap can stay incomplete. A Support chat reads back to the
last message it received live, without those limits, and then returns to the
state its own import was in. Until then a connected channel is `degraded`
(`messages_missing`). Neither recovers a missed deletion. An edit of a message
older than the pages read, or one made in the same second as the stored edit,
stays missed too.

## Sending

Intents, replays and the ten-minute expiry are those of
[WhatsApp](whatsapp-linked-devices.md#sending), in `telegram_send`.

- Before submission, one transaction checks every fact again and stores the
  destination and a `random_id` of our own. Nothing submits the send after that.
- An answer that is lost or unclear is `unknown`. So is a dispatched send without
  an outcome after five minutes. A later update or echo can settle it; a retry
  never does.
- A wait Telegram asks for is stored as `flood_wait_until` and survives a
  handover. Until it passes, no send is claimed and no import, download or list
  read starts. Queued sends still expire. The send that was told to wait fails
  with `rate_limited`.
- Support replies check the approval again in the same transaction, and need the
  service-wide `enable-support` flag, as for WhatsApp.

| Limit | Value |
| --- | --- |
| Text | 4,096 UTF-16 units |
| Caption | 1,024 UTF-16 units |
| File, in and out | 32 MiB, one per send |
| Editing or deleting one's own message | 48 hours |
| Mentions | can't be sent |

## Running it

| Setting | Read by |
| --- | --- |
| `TELEGRAM_API_ID` | DSS and the session service |
| `TELEGRAM_API_HASH` | the session service only |
| `enable-telegram-linked` | the web app, and DSS for new links |
| KMS key `alias/telegram-session-service-<environment>` | DSS seals passwords with it; the session service opens them and wraps session keys |

Without both app settings the session service is healthy and runs no account.
`DATABASE_URL` must reach the database instance, not a transaction pooler, which
drops advisory locks and `LISTEN`.

The service is in `docker/docker-compose.yml`. There is no stack for it under
`infra/stacks`, and `.github/services-config.json` marks it `bootstrap_pending`.
`infra/stacks/monitoring` has no Telegram monitors. The service logs events a
monitor could read, such as `telegram_session_health`, `telegram_flood_wait` and
`telegram_send_outcome`.

### Linking switched off

New accounts can be linked only by people for whom the flag is on, and only while
DSS has a numeric `TELEGRAM_API_ID`. DSS checks both; a flag it can't read is
off. Otherwise `POST /telegram/connect`, and Support's routes that create, reopen
or start to link a Telegram connection, answer 503 `linking_unavailable`. An
attempt already begun goes on, and asking to connect again returns it. DSS does
not know whether the session service has its settings; without them an attempt
just expires.

Accounts already linked keep receiving, importing and sending. The web app hides
Telegram in External, so the owner can't see or disconnect the account in Macro
until the flag is on again. Support keeps showing linked channels.

Turn the flag on only when every service runs a release that knows Telegram.

### Rolling back

After the first link, don't roll back to a release without Telegram. It can't
read a list that has a Telegram chat or connection in it. Turning the flag off
stops new links but does not make such a rollback safe.

## Limits

- Member lists, profile pictures and poll votes are not read from Telegram.
- Only the file types Macro can send are downloaded. Others show as unsupported.
- Support chats keep attachment metadata only.
