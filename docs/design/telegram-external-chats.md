# Telegram external chats

**Status:** Proposal. Nothing here is built. Calls marked **Decision** are
recommendations; [phase 0](#delivery) can overturn them, and the
[open questions](#open-questions) need an owner before phase 1.

Macro supports one [external chat](../architecture/external-chats.md) provider,
[WhatsApp](../architecture/whatsapp-linked-devices.md). There is no Telegram
support: `ExternalChatProvider` has only `WhatsApp`, the database allows only
`provider = 'whatsapp'`, and DSS composes
`ExternalChatService<WhatsAppProvider>`. This document adds Telegram as the
second provider with the same product shape: a person links their own account,
adds chats they already have, shares them like any entity, and sends from their
own account.

## Gate: Telegram's terms

The [Telegram API Terms](https://core.telegram.org/api/terms) bind any app that
uses the API. These shape the design, and legal review of them comes before any
code that stores Telegram content.

| Term | Consequence for Macro |
| --- | --- |
| No using, accessing or aggregating Telegram data to train, fine-tune or develop, enhance or **deploy** AI or machine learning models. | **Decision:** Telegram content is excluded from AI tools, agent context, embeddings and summaries, enforced in the backend, not by hiding UI. Only legal can relax this. |
| Use your own `api_id`. | One Macro application id per environment, stored in Doppler. |
| Don't act for a user without their knowledge and consent, or interfere with read or typing status. | Explicit linking, adding and sending only. Whether reading in Macro without marking read in Telegram is acceptable is an [open question](#open-questions). |
| Don't stop self-destructing content from disappearing. | Self-destructing messages are never stored. Chats with an auto-delete timer need their messages deleted on time, or cannot be added in v1. |
| Apps that show channels must support sponsored messages. | No channels in v1. |

WhatsApp chats keep disappearing messages permanently. Telegram chats must not
inherit that behaviour.

## Scope

| In v1 | Not in v1 |
| --- | --- |
| Link a personal account by QR, with the two-step verification password. | Bot accounts, phone-code login. |
| Add private chats, basic groups and supergroups. | Channels, secret chats, forum topics as separate chats. |
| Live messages, edits, deletions, reactions, text and media sends. | Sending polls, stickers, calls, scheduled or paid messages. |
| Owner-started history import. | Automatic history import. |

Content that Telegram marks as protected from saving or forwarding shows a
placeholder and is never stored.

## Options

### Which Telegram API

| Option | Reads a person's existing chats | Verdict |
| --- | --- | --- |
| **User account over MTProto** | Yes | **Decision.** Same product shape as linked WhatsApp. |
| Bot API | No. A bot sees only chats it is in. | A different product. |
| Business connected bot | Selected private chats of accounts that opt in; replies are time limited. | Too narrow: no groups, no history. |

### Which library

| | [`grammers`](https://codeberg.org/vilunov/grammers) | [TDLib](https://github.com/tdlib/td) |
| --- | --- | --- |
| What it is | MTProto client written in Rust (MIT or Apache-2.0) | Telegram's official C++ client library (BSL-1.0), JSON interface |
| Session state | A `Session` trait we implement over Postgres | An encrypted database and files on local disk |
| Fit with [linked devices](../architecture/whatsapp-linked-devices.md) | Same as `whatsapp_store_pg`: any replica can take an account | Needs a persistent volume with one writer per account |
| Update ordering, gaps, caching | Partly ours to handle | Handled by the library |
| Maturity | Small project, pre-1.0, breaking releases | Used by official and third-party clients |
| Build | An ordinary crate | C++ toolchain, or a prebuilt library in CI and images |

**Decision:** `grammers`, pinned to an exact version, behind a port of our own.
Macro runs session services as stateless Fargate replicas that hand accounts
over on deploy, with all session state in Postgres, fenced and envelope
encrypted. TDLib's on-disk database fights each of those. The price is that
`grammers` is less proven, so phase 0 must show it recovers missed updates
correctly. If it fails, use TDLib and give the service its own stateful
deployment; only the session service's outbound adapter and the infrastructure
change.

Bot-only libraries (`teloxide`, `grammY`) don't apply.
[Quill](https://github.com/shinycake/quill), a TDLib desktop client, is a useful
reference for the behaviour a user-account client must handle (authorization
states and updates that revise earlier messages). It is not a server, and
nothing is copied from it.

## Architecture

```
Web app ──REST──▶ DSS ──── MacroDB ◀──── telegram_session_service (N replicas)
                         rows + NOTIFY      one task + one client per leased account
                                                        │ MTProto
                                                        ▼
                                                     Telegram
```

The boundaries are those of WhatsApp. DSS authorizes people, serves `/telegram`
and `/external-chats`, records send intents and publishes notifications. The
session service holds each account's advisory lock, runs the client and writes
through the domain in-process. No service-to-service HTTP.

| Path | Holds |
| --- | --- |
| `crates/comms/telegram/telegram_linked/core` | Domain, ports, `TelegramProvider` (implements `ChatProvider`) |
| `crates/comms/telegram/telegram_linked/inbound` | `/telegram` router |
| `crates/comms/telegram/telegram_linked/outbound` | Postgres adapters for `telegram_*` |
| `crates/comms/telegram/telegram_store_pg` | `grammers` `Session` over Postgres |
| `services/telegram_session_service` | Leases and the MTProto adapter |
| `infra/stacks/telegram-session-service` | Deployment, following [the new service guide](../guides/new-service.md) |

Dependencies point from Telegram crates to `external_chat`, never back, and no
`telegram_*` SQL enters the generic crates.

## Making external chats multi-provider

This is the main work outside Telegram itself, and it lands first as
behaviour-preserving PRs.

- **Dispatch.** `ExternalChatService<P>` takes one provider. Add an enum in DSS
  that implements `ChatProvider` and matches on `ChatRef`'s provider; keep the
  no-trait-object, no-registry rule. Batch calls (`sending_facts`,
  `communities`, `pictures`) split by provider and return results in input
  order.
- **Port changes.** `account` and `validate_mentions` take no provider today;
  give them the provider or the chat. One rate limit budget per person and
  provider.
- **Capabilities and limits.** Text length, media size, mutation window and
  presentation kinds come from `capabilities`, not WhatsApp constants. Telegram
  limits are read from the account's server options.
- **WhatsApp wording.** Errors, the `WhatsAppCannotAdd` schema name, the
  timeline's participant fallback, read-only messages and `whatsapp.*` span
  names in generic crates become provider neutral or take
  `ExternalChatProvider::label()`. HTTP codes are API: change them only with the
  web app.
- **Notifications.** The body says "New WhatsApp message"; take the name from
  the payload's `provider`.
- **Web.** Extend the `Record<ExternalChatProvider, …>` entries in
  `features/external-chat/providers` so the compiler lists what is missing, and
  add the linking page.

## Data model

New provider tables mirror WhatsApp's: `telegram_linked_account` (lease epoch,
consent generation, state), `telegram_login`, `telegram_session` (encrypted keys
and update state), `telegram_chat` (the account's chat list),
`telegram_chat_membership`, `telegram_send`, `telegram_attachment_download`,
`telegram_inbound` (durable queue).

Changes to the generic tables, each safe against the code already deployed:

| Change | How |
| --- | --- |
| Allow `provider = 'telegram'` | Replace the `CHECK` with one added `NOT VALID`, then validate in a later migration. |
| Validate Telegram `remote_id` | A `telegram` check beside the WhatsApp one. |
| Attachments Telegram reports without a hash | Drop `NOT NULL` on `sha256`; require it from `downloaded` onwards. |
| Attachment download state | `account_id` references `whatsapp_linked_account`, so Telegram keeps its download state in its own table and leaves those columns null. |
| Backfill | Reuse the states; `waiting_for_phone` is never set, since history comes from Telegram's servers. |

Identity rules:

- Store peers as typed ids (user, basic group, supergroup) with the access hash
  per account. Access hashes are not portable between accounts.
- A basic group upgraded to a supergroup gets a new id and message sequence.
  The adapter moves `remote_id` on the migration service message, keeping the
  entity, shares and history. It also keeps the old peer in a provider table:
  Telegram leaves the earlier messages there, so history import reads the
  supergroup first, then the basic group, with the peer in its cursor. Every
  `source_id` carries its peer, so the two sequences never collide.
- Message ids in private chats and basic groups are per account. **Decision:** in
  v1 only the chat owner's account observes and sends in a chat, so
  `(chat, person, source id)` stays unambiguous.

## Behaviour

**Linking.** The same pairing flow and UI as WhatsApp. The session service
reports the QR token; if the account has two-step verification it asks for the
password, which DSS hands over sealed, is used once and is never logged or kept.
Disconnect logs the session out at Telegram, so it leaves the person's active
sessions list, then deletes the stored keys. A session revoked from another
device moves the account to `logged_out`.

**Receiving.** Only added chats are stored. Events are persisted before the
update state advances, so a crash replays them and ingest deduplicates. After a
reconnect or handover the client fetches the difference from the stored state;
a gap too large to recover marks the chat's history as partial and does not
silently skip. Edits and deletions follow the existing revision and tombstone
rules. A removal from local cache is not a deletion.

**Sending.** Reuse the intent rules: idempotency key, request digest, re-checked
facts at `begin_dispatch`, ten-minute expiry, and an `unknown` outcome that is
never resent. Each send carries an MTProto `random_id` stored with the intent
before dispatch. It lets Telegram reject duplicates and maps the reply to the
message id, but does not loosen the no-resend rule. Only the person sends:
never bots or internal callers, and an agent's program only with
`userConfirmation`. Editing and deletion follow what Telegram permits for the
message.

**Flood limits.** A `FLOOD_WAIT` is stored per account, survives handover and is
honoured; nothing retries in a loop. Contact lookup by phone number is not in
v1.

**Media.** As for WhatsApp: reserve per ordinal, download on the leased account,
stage in `external_chat_media_blob`, import as a static file. Files over the
existing 32 MiB blob limit show as `unavailable`.

**Access.** Unchanged. Sharing, viewing and `entity_access` are the generic
rules.

## Security and observability

- A session's authorization key is full access to the person's Telegram account.
  Encrypt session rows with KMS envelope encryption through `macro_kms`, bound to
  the account, readable only by the session service's task role.
- The sender's account comes from the authenticated person, never from request
  input. Linking and account controls require the person's own session.
- `api_id` and `api_hash` come through Doppler and `macro_env_var`.
- One trace per flow: `traceparent` in every `NOTIFY` payload, spans at dispatch,
  login, difference recovery and media. Telemetry carries opaque ids only, never
  Telegram ids, phone numbers, names or text.
- Monitors: unowned accounts, lease fences, flood waits, unknown sends,
  difference failures.

## Delivery

Each phase is one or more small PRs behind the `enable-telegram-linked` flag,
which is added to `feature-flags.json` and PostHog with the first web change.
Scaling the session service to zero stops all Telegram traffic without losing
accounts, history or access.

| Phase | Work | Done when |
| --- | --- | --- |
| 0. Spike | Legal review of the terms. Throwaway `grammers` client on a test account: QR and password login, custom Postgres session, kill and resume, difference recovery, group upgrade, `random_id` replay. | Legal agrees, and no message is lost or duplicated across forced restarts. Otherwise switch to TDLib or stop. |
| 1. Multi-provider | Dispatch, port changes, neutral wording. No schema or behaviour change. | WhatsApp tests pass unchanged. |
| 2. Accounts | Migrations, session store, service, infrastructure, linking UI. | Link, hand over between replicas, disconnect and revoke work locally and in dev. |
| 3. Read | Chat list, adding, live ingest, AI exclusion, read-only UI. | A shared chat stays current; a test proves AI paths cannot read it. |
| 4. Send | Intents, text, then media, edits, deletes, reactions. | Restart during dispatch never duplicates a send. |
| 5. History and rollout | Import, monitors, runbook, public docs. | Internal use is stable, then the flag widens. |

## Risks

| Risk | Mitigation |
| --- | --- |
| Terms forbid what Macro does with content. | Phase 0 gate; backend AI exclusion; no channels. |
| Telegram limits or bans accounts using a new client. | No bulk calls or unprompted traffic; honour flood waits; internal rollout first. |
| `grammers` bugs or churn. | Own port, pinned version, phase 0 restart tests, TDLib fallback. |
| Generic refactor regresses WhatsApp. | Ship phase 1 alone with no behaviour change. |
| Stolen session keys. | KMS envelope encryption, least-privilege role, logout on disconnect. |

## Open questions

- Does the AI clause also bar search indexing, or notifications that pass
  through a model? Can a person opt their own chats in? Assume no until answered.
- Is showing a chat in Macro without marking it read in Telegram acceptable?
- Is sharing a private chat with teammates acceptable under the terms?
- How should auto-delete timers be handled: delete on schedule, or refuse the
  chat?
- Should supergroups with forum topics be added whole, or wait for topic
  support?
