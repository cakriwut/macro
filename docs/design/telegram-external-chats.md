# Telegram external chats

**Status:** Built, behind `enable-telegram-linked`, with two large differences
from the proposal: programs can read Telegram chats, and there is no hosted
stack. This page records the decisions. How the system works is in
[Telegram linked accounts](../architecture/telegram-linked-accounts.md).

Telegram is the second provider of
[external chats](../architecture/external-chats.md), beside
[WhatsApp](../architecture/whatsapp-linked-devices.md). A person links their own
account, adds chats they already have, shares them like any entity and sends from
their own account. [Support](../architecture/support.md) connections link
accounts the same way, which the proposal did not ask for.

## Telegram's terms

The [API terms](https://core.telegram.org/api/terms) bind any app that uses the
API.

| Term | What was decided |
| --- | --- |
| 1.5: no using Telegram data to develop, enhance or deploy AI. | The proposal excluded Telegram content from AI. The deployment's owner decided otherwise and accepted the risk: programs reach a Telegram chat or ticket exactly as they reach WhatsApp's. Telegram can restrict the application or the account over it. |
| 2.1: use your own `api_id`. | Each environment sets its own. Without it nothing can be linked. |
| 1.4: no acting without consent, and no interfering with read or typing status. | Linking, adding, importing and sending are explicit. Macro never marks a chat as read in Telegram. |
| 1.4: don't stop self-destructing content from disappearing. | Its content is not stored; a notice takes its place. |
| 3.3: apps that show channels must show sponsored messages. | No broadcast channels. |

## Decisions

| Decision | Reason |
| --- | --- |
| User accounts over MTProto | A bot sees only chats it is in |
| `grammers`, pinned to 0.12.0, used only by the session service and its store | Its session state fits Postgres and replicas without a disk; TDLib needs a local one |
| Our own update loop over `MessageBoxes` and raw differences | Updates and the state that covers them must be stored together |
| Raw send calls with our own `random_id`, and no automatic retries | A send must never be submitted twice |
| One supervisor, lock and listener for both session services | They hold no provider logic |
| One `TeamAccounts` port in Support, chosen by the stored transport | Every lifecycle operation is the same for both providers |
| A state `ready_to_import` | `waiting_for_phone` would be false for Telegram, whose servers have the history |
| Only the owner's account observes and sends in a chat | Message ids of private chats and basic groups are per account |

## Proposal against implementation

Short paths: `linked` is `crates/comms/telegram/telegram_linked`, `pg` is
`linked/outbound/src/pg`, `session` is `services/telegram_session_service/src`.

| Proposal item | Status | What the code does |
| --- | --- | --- |
| Telegram excluded from AI tools and agents | Not built, by decision | One set of rules for both providers: `crates/comms/external_chat/inbound/src/router.rs`. `crates/testing/backend_integration_tests/tests/telegram_linked/http.rs` asserts the same answers for every credential |
| Link by QR with the two-step password | Built | `session/outbound/telegram/login.rs`, `linked/outbound/src/password.rs` |
| Disconnect logs out at Telegram, then deletes the keys | Built | A failed logout is tried again: `session/domain/account.rs` |
| A session revoked elsewhere becomes `logged_out` | Built | `pg/session.rs` |
| Private chats, basic groups, supergroups | Built | `linked/core/src/ids.rs`, `session/outbound/telegram/people.rs` |
| Live messages, edits, deletions, reactions | Built | `pg/ingest.rs`, `pg/ingest/message.rs`, `pg/ingest/changes.rs` |
| Chats with an auto-delete timer deleted on time, or not added | Built, second choice | They can't be added. One that gets a timer later can be read but not sent to: `linked/core/src/service.rs`, `pg/dispatch.rs` |
| Self-destructing messages never stored | Built | Only a notice is kept: `session/outbound/telegram/events/content.rs`, `pg/ingest/message.rs` |
| Protected content shows a placeholder | Built | For other people's messages; the account's own are kept: `session/outbound/telegram/events/content.rs` |
| Owner-started history import, no automatic one | Built | 500 messages or 90 days: `pg/accounts.rs`, `pg/backfill.rs`, `session/domain/account/history.rs` |
| Reuse the existing import states | Different | `ready_to_import` was added: migration `20261231120000_telegram_linked.sql`, `pg/adoptions.rs`. The web app offers Import for it: `apps/web/src/features/external-chat/core/chat.ts` |
| A gap marks the history as partial | Different | The chat becomes `ready_to_import` again: `missed_in` in `linked/outbound/src/pg.rs` |
| Group upgrade keeps the entity, shares and history | Built | `migrate_in` in `pg/ingest/changes.rs`; import reads both peers: `pg/backfill.rs` |
| Events stored before the update state advances | Built, stricter | Both commit in one transaction: `commit` in `pg/ingest.rs` |
| Send intents, `random_id`, `unknown` never resent | Built | `pg/sends.rs`, `pg/dispatch.rs`, `session/outbound/telegram/send.rs` |
| Flood waits stored per account | Built | `pg/session.rs`, `session/domain/account/sends.rs` |
| Agents send only with `userConfirmation` | Built | `refuse_unconfirmed_program_send` in `crates/comms/external_chat/inbound/src/router.rs` |
| Media staged, then stored as static files; 32 MiB | Built | `pg/media.rs`, `session/outbound/telegram/media.rs` |
| Dispatch over both providers, no registry | Built | `Providers` in `services/document_storage_service/src/external_chat/providers.rs` |
| One rate limit budget per person and provider | Built | `SendRequestLimiter` in `services/document_storage_service/src/external_chat.rs` |
| Limits read from the account's server options | Different | They are constants: `linked/core/src/models.rs` |
| Session in Postgres, sealed with KMS | Built | `crates/comms/telegram/telegram_store_pg/src/kms.rs`, `cipher.rs` |
| Any replica can take an account | Built, with a hold | A timed hold keeps two replicas from using one key: `session/domain/hold.rs` |
| Web: provider entries and a linking page | Built | `apps/web/src/features/telegram-linked/views/telegram-page.tsx`, `apps/web/src/features/external-chat/providers/index.ts` |
| Flag `enable-telegram-linked` | Built, wider | DSS enforces it for new links too: `services/document_storage_service/src/external_chat/linking.rs` |
| `api_id` and `api_hash` through Doppler | Different | Plain service settings; Telegram has no project in `infra/stacks/doppler-projects/index.ts`: `session/config.rs` |
| `infra/stacks/telegram-session-service` | Not built | Compose only: `docker/docker-compose.yml`; `.github/services-config.json` says `bootstrap_pending` |
| One trace per flow, opaque ids only | Built | `linked/core/src/signals.rs`, `session/domain/account/sends.rs` |
| Monitors | Partial | The service logs events, but no Telegram monitor reads them: `session/domain/account/active.rs`; `infra/stacks/monitoring/monitors` has only `whatsapp-session.ts` |

Added and not in the proposal: Support accounts (`pg/team.rs`), linking refusals
with a reason (`pg/session/login.rs`), and
[reply drafts](../architecture/external-chats.md#drafts) for both providers.

## Not built

- Bot accounts and login by phone code.
- Broadcast channels, secret chats, and topics as separate chats. A supergroup
  with topics is added whole.
- Sending polls, stickers, calls, scheduled or paid messages, and mentions.
- Profile pictures, member lists and poll votes.
- A hosted stack and its monitors.
- Any notice to the other person when a private chat is shared in Macro.
