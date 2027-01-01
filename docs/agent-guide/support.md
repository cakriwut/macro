# Support

`/app/support` is a team's inbox of customer tickets: WhatsApp and Telegram from
accounts the team owns, Telegram and Azure DevOps through a bridge, which this
repository does not include. It needs the `enable-support` flag; turn it on
locally in the stack's flagPig dashboard or with
`just flagpig set enable-support on`. A ticket is
`/app/support/ticket/<ticketId>`, and settings are `/app/support/settings`. How
it works inside: [Support architecture](../architecture/support.md).

**Support** is on the rail (`g u`) and, on phones, in the dock or **More views**.
Only people with a role in a workspace see it, and team administrators, who can
create the first one. Its badge counts active tickets with unread public
activity. With the flag off the entry is gone, but `/app/support` still lets a
workspace's administrators disconnect or delete channels, settle unknown
deliveries and events set aside, and delete the workspace.

## Before anything shows

1. A team administrator creates a workspace and becomes its administrator.
2. They choose how long messages are kept. Connecting a channel is refused
   (`retention_required`) until they do.
3. They connect a channel: **Connect WhatsApp** or **Connect Telegram**, pair the
   team's account and pick its chats, or give a bridge's address, scope and
   token. A workspace can have several accounts of each.
4. They give teammates a role: administrator, agent, or viewer. **Can reply to
   customers** is a separate switch; without it an agent works tickets but
   approves no reply. A viewer never learns that notes, reasons or drafts exist.
5. They choose which chats of a linked account feed the inbox: **Chats → Add to
   inbox**. Nothing else on the account reaches Macro's tickets. **Import earlier
   messages** brings in history, which alerts nobody.

Each account is its own row (`[data-connection]`) with its own **Pair account**,
**Chats** and recovery. Pairing Telegram shows a QR and, for an account with
two-step verification, asks for its password in the same dialog. Telegram rows
read **Telegram (linked)** or **Telegram (bridge)**; only a bridge has a token.
**Connect Telegram** needs the `enable-telegram-linked` flag; accounts already
linked keep all their controls without it. An account linked in External or in
another workspace can't be paired here. While the server takes no new Telegram
accounts, creating, reopening or pairing one answers `linking_unavailable` (pairing
still returns an attempt that is already running), shown as
**Telegram linking isn't available on this server yet. Ask your administrator.** A
reply to a chat whose messages delete themselves reads **Not sent** with that reason.

A channel that is disconnected, or was never paired, can be deleted in Support
settings (also while Support is switched off). Its tickets, messages and drafts
go for good and nothing brings them back; a new channel starts empty. An active
channel answers 409 `conflict`: disconnect it first. So does one with a reply
whose outcome is still open: wait for it, or have an administrator record what
happened.

## Working tickets

The queues are **Unassigned**, **Assigned to me**, **All active**, **Waiting on
customer**, **Resolved** and, for administrators and agents, **Needs review**.
Search, filters and sort apply to the whole queue. Search finds words in titles
and messages, and in notes for those who may read them; opening a result scrolls
to the message it matched. Back keeps the queue, search, filters and place.

**Needs review** holds messages that opened no ticket, such as the first one from
a sender the channel could not verify. Choose **Create ticket**, **Add to #n** or
**Dismiss**.

In a ticket:

- Status, assignee and priority are above the conversation. **Resolved** asks for
  a reason. **Closed** is final, and only a person can choose it.
- The composer has two tabs, **Reply** and **Internal note**, each with its own
  saved draft. Reply names its destination and **Reply as …** the account the
  customer sees. **Then wait on customer** changes the status once the reply is
  confirmed, unless the ticket changed meanwhile.
- **Cancel sending** shows only until the reply is handed over. **Write again**
  puts a text that did not go out back in the composer.
- An agent's draft appears above the composer with **Approve and send** and
  **Turn down**.
- **Start follow-up** on a live customer message closes the ticket and continues
  in a linked one with that message. Only that message moves.
- The side panel has tags, the requester, CRM links, custom fields, the work item
  and its state, and **History**. Attachments show a name and can't be opened.

On phones the queue and the ticket are separate screens, filters are in a drawer
and details in a sheet.

## What a session can and cannot do

Reading, triage and notes work from any of the person's own credentials. Sending
a reply, changing a work item, withdrawing a reply, closing a ticket, starting a
follow-up ticket, deciding on unverified messages, private drafts, custom-field
columns, and every change to workspaces, members and connections need the
person's own signed-in session in the app. An API key, agent token, MCP client or
code-mode run gets 403 `human_required` there, so drive those steps in the
browser, never with `curl` and a token.

Agents use `macro.support`: `ticket.requestReview({ text, reviewer })` leaves a
draft for a named member, who sends it from the ticket. Say it waits for
approval, never that it was sent.

## Handing a ticket on

| Action | Offered to | Opens |
| --- | --- | --- |
| **Ask Macro**, in the ticket's header | Everyone who can read the ticket | The agent composer, unsent, with the ticket's number and link |
| **Propose a reply**, at the reply composer | Members who can send, while the ticket takes replies | The same, asking for a draft that names them as the reviewer |
| **Create task**, in the header and on a customer's message with text | Administrators and agents | The task composer with the ticket's link; from a message, a link to that message and its text as a quote |

The request to an agent never holds the title or what the customer wrote: take
the ticket's id from the link and read it with `macro.support.ticket(id)`. The
chosen agent must be able to read the ticket: one that runs as the person has
their role, an agent with its own account needs its own. Its draft appears in
the open ticket without a reload.

A task is not part of the workspace. More people may see it than the ticket, and
it stays after the ticket's messages reach the end of their retention.

## Reading a result

| You see | It means |
| --- | --- |
| 404 for a ticket you have the id of | No role in its workspace, its channel was deleted, or the flag is off; they look the same on purpose |
| 409 `version_conflict` | The ticket changed since it was read: load it again, then repeat the change |
| 409 `idempotency_conflict` | The same key was sent with other content |
| 422 `unsupported` | This channel or deployment cannot do it; the message says why |
| 429 | Wait `Retry-After` seconds |
| A reply that is **unknown** | It may have reached the customer. Never send it again; an administrator records what happened |

Support's errors are `{ "code", "message" }`. A failed sign-in (401) and an
account manager's refusal come from the shared credential check, with a message
and no `code`.

## Driving it without a channel

No WhatsApp account or bridge is needed to look at the pages: intercept DSS
`/support/*` in the browser (Playwright `page.route`). A `support_changed`
gateway message `{ "workspaceId", "ticketId" }` makes an open page re-fetch.

To exercise intake and sending without an account, run the in-memory bridge,
`cargo run -p support_bridge_fixture`, and start DSS with
`SUPPORT_BRIDGE_ALLOW_PRIVATE=true`. The app's dialog takes only `https://`
addresses, so connect it with `POST /support/workspaces/{id}/connections` from
the signed-in page. Push events to the fixture's `/_fixture/events`. The bridge
protocol is in the [design](../design/support-management.md#bridge-contract).
