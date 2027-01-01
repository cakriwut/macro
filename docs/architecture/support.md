# Support

A team's workspaces of customer tickets. Customers write over WhatsApp and
Telegram accounts the team links, any number of each, or a pull-feed bridge
(Telegram, Azure DevOps); members triage, write internal notes and approve every
public reply. The product rules and the bridge contract are in
[the design](../design/support-management.md); this page is how the running
system fits together.

The repository has the bridge client and a test fixture
(`crates/testing/support_bridge_fixture`), but no bridge. Somebody has to run one
before Azure DevOps work items can arrive.

## Where things are

| Part | Where |
| --- | --- |
| Wire models, role and lifecycle rules, ports, use cases | `crates/comms/support/core` |
| `/support` routes: authentication to `Actor`, errors to `{code, message}` | `crates/comms/support/inbound` |
| Postgres, bridge client | `crates/comms/support/outbound` |
| WhatsApp accounts and chats a connection owns | `crates/comms/whatsapp/whatsapp_linked`, `crates/comms/external_chat` ([linked devices](whatsapp-linked-devices.md)) |
| Telegram accounts and chats a connection owns | `crates/comms/telegram/telegram_linked`, `crates/comms/external_chat` ([Telegram linked accounts](telegram-linked-accounts.md)) |
| Composition, background jobs, live pushes, notifications | `services/document_storage_service/src/support.rs` |
| Web app | `apps/web/src/features/support` |
| Programs | `macro.support` in `packages/sdk/src/entities/support` |

Tables are `support_*`. A workspace is a `support_entities` row, never an
`entity_access` entity: it is not shareable, not in Soup, and reachable only
through `/support`. Custom fields are one storage table per workspace with one
row per ticket.

## Who may do what

Access is a `support_members` row of a current team member, read again on every
request. Something the caller may not see answers `not_found`, never
`forbidden`, so an id proves nothing.

`Actor` comes from the credential alone:

| Credential | Acts as |
| --- | --- |
| The person's own session, with no agent, routine, artifact or code-mode mark | The person |
| Their agent, routine, code-mode run, MCP client, API key or API token; or their session, used by a page that is not this deployment's | A program: reads, triages, writes notes and field values, asks for a review |
| Bot, harness, internal service, account manager, artifact page | Refused |

Everything else needs the person and answers 403 `human_required` to a program:
replies, work-item changes, withdrawing or turning down a reply, closing a
ticket, follow-up tickets, decisions on unverified authors, private drafts,
changes to workspaces and members, custom-field columns and views, connections
and recovery. The route refuses before it reads the request, and the use case
checks again (only the use case, for closing, columns and views). A run that
sends nothing is also refused the routes that reach someone, `review-requests`
and ticket updates among them (`agent_attribution::scope`).

A session sent with an `Origin` is the person only when that is the web app's own
(`AppServiceUrl`), the host that served the request, or a native app. CORS also
admits localhost pages and Macro's previews; the session cookie travels from
them, and they can trade it for a bearer token. Without an `Origin`, a bearer
token is the person and a cookie counts only for reads.

An agent's own account (`"User"."isAgent"`) signs in like a person, so the
session does not tell. It may have a role, but never the permission to send, and
approving checks the account again.

## Linked accounts

A connection's stored `transport` picks its provider: `whatsapp_linked` and
`telegram_linked` go through one port, `TeamAccounts`, chosen by
`LinkedAccounts`; `bridge` through `BridgeClient`. SQL reads both providers'
accounts and outboxes through the views `support_linked_accounts` and
`support_linked_sends`, so those queries name no provider's table. Authorship
differs: a WhatsApp author is known by phone number, then LID; a Telegram author
by `user:<id>`. Someone who writes as a Telegram group or channel hides who they
are, so their message is from an unknown author and may need review.

| | WhatsApp | Telegram |
| --- | --- | --- |
| Create | `POST /support/workspaces/{id}/connections/whatsapp` | `POST /support/workspaces/{id}/connections/telegram` |
| Asked while linking | `…/pairing/{id}/passkey` | `…/pairing/{id}/password` |
| `healthReason` when it stops receiving | `whatsapp_disconnected` | `telegram_disconnected` |

A WhatsApp number is linked once in Macro, across people and connections,
whichever device pairs it. A connection keeps its number after a disconnect,
until it or its workspace is deleted. A Telegram user is connected once. A
login as one connected elsewhere fails with `failure: account_in_use` in the
pairing view, and a reconnect as another user than before with
`different_account`. Disconnecting is enough to link the user elsewhere.

Only the connection's own account feeds its chats. A member who has the same
group in External has a separate chat there, and it never reaches the ticket.

Everything else about a connection has the same routes. A ticket is the same to
every caller whichever provider it arrived over: [who may do what](#who-may-do-what)
does not depend on the channel.

## A public reply

1. A person approves an exact text to the destination they saw. That commits a
   `support_commands` row: the payload digest, the approver, the connection
   generation and a 10-minute expiry. An idempotency key makes a repeat the same
   command.
2. The dispatcher locks the conversation, checks access, approval and generation
   again, and commits `submitting`.
3. Only then does it call the bridge or queue the send for the linked account.
   The session service checks the approval again as it dispatches. Until then,
   withdrawing the approver's permission to send cancels the reply, so granting
   it again revives none; disconnecting the account or removing the chat fails
   it. A follow-up does not withdraw it.
4. After that nothing submits again: not a restart, not a lost lease, not a
   timeout. Lookups by command id settle it, also after the channel was
   disconnected. What nobody can establish stays `unknown` until an
   administrator records what they found.
5. If Telegram says that the sent message deletes itself, the text goes from the
   command too: the ticket keeps the notice its chat shows.

## Background jobs

DSS runs six jobs on every replica, a task each, so a slow bridge delays no
reply, lookup or notification: poll, project, dispatch, reconcile, publish,
purge. Rows are claimed in Postgres. `NOTIFY support_work` wakes them all; a
sweep finds what fell due by time or lost its signal. On shutdown a running
round gets 20 seconds; cutting it off is safe because step 2 above comes before
step 3. Each round is a `support.job` span with the job's name.

## Deleting a channel

`DELETE /support/connections/{id}` only sets `support_connections.deleted_at`,
under the locks of every other connection change. From then on the channel, its
tickets and its messages answer `not_found` and are left out of every list and
count (`support_deleted_conversations`), nothing polls, projects or sends for
it, and the same bridge or account can be connected again. It is refused while
the channel is active, or while a command is `submitting`, `queued`, `accepted`
or `unknown` without a disposition: the row is the only evidence of what may
have reached a customer.

The purge job then removes the rows, 500 per statement: events and messages,
tickets together with their custom-field rows and the journal entries that quote
those, external chats, and last the connection. Nothing cascades from a ticket
to its field row, so tickets and then their conversations go before the chats.

A linked account outlives all of that until its provider no longer lists the
session: the phone's device list for WhatsApp
([linked devices](whatsapp-linked-devices.md#support-accounts)), the logout at
Telegram for Telegram. If the session service is down, the hidden connection and
the account wait for it. A deleted workspace waits too, for at most the week it
gives unsettled sends.

## Live updates and notifications

A change commits a `support_effects` row that names no recipients. The publisher
works them out when it sends, so someone who lost access is not told. Each
effect becomes a gateway message `support_changed`
`{ "workspaceId", "ticketId" }`, on which pages re-fetch, and for four kinds of
event a `support_ticket` notification with the ticket's number. The effect's id
is the notification's, so a retry notifies once, and only those of its first
recipients who may still read the ticket. It is never mailed in a digest.
Neither carries what a customer or a colleague wrote, nor the ticket's title:
intake takes that from the customer's first message.

## Configuration

| Setting | Effect |
| --- | --- |
| `enable-support` flag | Per person for the routes, service-wide (`support`) for reading bridges, projecting and sending. Off, no bridge is read and nothing is submitted, and nobody sees a workspace except the people who administer it, who still find it to recover or delete; linked accounts' messages are still stored, and disconnecting, quarantine, unknown sends, deletion, lookups and retention keep working. The session services read the flag too: a reply already queued for a linked account waits, and fails when it expires after 10 minutes. One already dispatched goes on |
| `enable-telegram-linked` flag, with `TELEGRAM_API_ID` set in DSS | Per person. Off, creating, reopening or starting to link a Telegram account answers 503 `linking_unavailable`; accounts already linked and attempts already begun go on, starting again returns a live attempt, and WhatsApp is unaffected |
| `SUPPORT_KMS_KEY_ID` | ARN or alias of the key that seals bridge tokens; Support's own, shared with nothing else. Unset, connecting a bridge answers `unsupported` and the rest works. Set but unusable (blank, unknown, disabled or not permitted), DSS does not start; if KMS cannot be reached then, it starts with a warning |
| `SUPPORT_BRIDGE_ALLOW_PRIVATE` | `true` lets a bridge live at a private or loopback address. Off by default whatever `ENVIRONMENT` says, because administrators type these addresses |

A local stack creates `alias/macro-local-support` and names it for DSS. A
deployment on real AWS creates its own key and lets DSS's role
`kms:GenerateDataKey` and `kms:Decrypt` with it.

## Limits

- Human approval relies on a session token meaning a person. The access token an
  MCP client gets is therefore a Macro API token that names the client, and
  Support treats its holder as a program
  (`services/mcp_auth_proxy_service/src/domain/service.rs`).
- **Search takes longer the more messages match.** A word found in recent
  tickets is answered from the first 1,000 of the list; any other makes the
  query read every matching message. The slowest case, a word in every ticket
  except the newest 1,000, took about 0.4 s with 100,000 tickets and 1,000,000
  messages, and about 0.65 s with twice as many (medians, `random_page_cost` 4).
  Measured with a debug build on a shared 16-vCPU build machine, not on a
  production host.
- Support has no send budget of its own. The one-send-per-second limit per person
  belongs to personal [external chats](external-chats.md); Support replies do not
  pass through it. A linked Telegram account still waits out Telegram's own
  limits.
- Text only. Attachments keep their name, type and size; nothing downloads or
  uploads them, and no profile pictures are fetched for Support's accounts.
- A reply takes at most 65,536 bytes, over Telegram 4,096 UTF-16 units, over a
  bridge what it declares. WhatsApp takes 16 KiB, which is checked only when the
  reply is queued: a longer one is approved and then fails as `not_accepted`.
- Replies over linked accounts are plain text. Importing earlier WhatsApp messages
  needs the team's phone online; Telegram's come from its servers.
