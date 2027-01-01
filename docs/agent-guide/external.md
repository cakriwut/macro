# External (external chats)

`/app/external` lists outside messaging accounts a person links into Macro and
the chats added from them (entity type `external_chat`, one provider per
chat). The providers are WhatsApp and Telegram; a person can have both linked at
once. Each has its own flag, `enable-whatsapp-linked` and
`enable-telegram-linked`. The view, its rail button, its More-views entry on
mobile and the `g x` shortcut exist while either is on; with both off a deep
link goes to Home once the flags resolve. A provider whose flag is off has no
sidebar entry, page, settings row or mention, and its chats read **This chat
isn't available.** An account linked before its flag went off keeps syncing, but
its owner can't see or disconnect it in Macro: they end it in Telegram under
Settings → Devices (WhatsApp: Linked devices), or once the flag is on again. Turn
them on locally in the stack's flagPig dashboard.

Each provider's page is `/app/external/account/whatsapp` or
`/app/external/account/telegram`; `/app/external` shows the first one that is on
(WhatsApp first). Opening a page never starts linking: a person presses
**Connect**.
The WhatsApp page opens with the WhatsApp `TutorialSidebarItem` (from `features/video-tutorials`, shaped like the page's chat rows) once that video is in its catalog, above the chats whether or not an account is linked.

## Where it is

- Desktop: the **External** plug button on the sidebar rail (shown by default,
  hideable in **More → Customize sidebar**), or `g x`, or **Go to External** in
  the command menu.
- Mobile: **External** in the bottom dock (or **More views → External** when
  the dock is full). It has no back button, like other navigation views; the
  External sidebar docks above 720px and opens as an overlay at narrower widths.
  Show navigation is the leading header control when it is collapsed. The account
  page omits the floating split header on touch; the provider's name uses the shared
  collection header above its scrollable **In Macro** chats. With both providers
  on, a **WhatsApp / Telegram** switch sits under it. Opening a chat drills
  in full-screen; its **Back to External chats** button returns to that provider.

## Sidebar

Desktop's External sidebar has one entry per provider that is on, each with its
own chats, unread counts and folding. **WhatsApp** has every WhatsApp chat the viewer can read (their own and shared ones; a person icon for
direct chats, a group icon for groups) nested under it in folding sections like
Chat's rail: **Direct messages**, **Groups**, and **Communities** with one
section per community (its groups by their own name, its announcement group as
"Announcements"), each newest activity first. Rows show the unread count and a
**Read-only** tag when the viewer's WhatsApp can't send there; a folded section
shows its unread total, and folded sections are remembered per person. The
caret on WhatsApp folds everything; folded, WhatsApp shows the total unread
count. **Telegram** is the same without communities. The open chat's row is highlighted. On phones the page starts with the
same sections under **In Macro**.
DSS's `external_chat_changed` gateway events (`{scope:"chats"}` for the
account's chat list, `{scope:"chat", chatId}` for one chat) refresh the lists;
without one, External re-fetches once ~3 s after opening.

## WhatsApp page states

| State | What shows |
| --- | --- |
| Not linked | Outlined WhatsApp row and **Connect**. A signed-out device reads **Reconnect**. A phone can't scan its own screen, so at phone width (touch, under 640px) there is no **Connect**; the row says to open Macro on a computer and scan its code with the phone. Tablets keep **Connect**. |
| Passkey | When WhatsApp asks for a passkey, the dialog says **Confirm on your desktop**. In Macro desktop, **Confirm with passkey** runs the native `whatsapp_passkey_authenticate` command (its caBLE QR shows in the dialog) and posts the assertion to `/whatsapp/pairing/<id>/passkey`; a returned code then shows to type on the phone. In a browser, **Continue in Macro desktop** opens `macro:///external?whatsappPairing=<id>`, which reopens the same pairing there; closing the browser dialog then doesn't cancel it. |
| Pairing | Dialog **Link WhatsApp**: a locally encoded QR (`role="img"`, name "Scan this code with WhatsApp on your phone") that follows WhatsApp's rotating codes, four numbered steps, **Cancel**. The dialog carries `ph-no-capture`. When a pairing expires (WhatsApp ran out of codes, ~2.7 minutes, or the 5-minute deadline) while the tab stays visible, the dialog shows **Refreshing code…** and starts a new pairing on its own, up to three times; after that, or if the tab was hidden, the QR square reads **Code expired** with **Show a new code**. A failure (not expiry) says **Linking didn't finish.** with **Show a new code**. |
| Linked | A full-width list like Drive's. Its header has **Search chats and contacts** (filters every section by name or phone digits) and a slim account strip: the phone number, "Connected" and a **WhatsApp account options** menu with **Disconnect** (asks to confirm). One account at a time. After a disconnect, **Connect** accepts only the number linked before; the page has no way to link another. Below, the account's WhatsApp chat list (`GET /whatsapp/chats`), newest activity first, one line per chat: a group, person or (announcement group) megaphone icon, the name ("Community · Group", or "Community · Announcements"), "Group" / "Community group" / "Announcement group" / "Direct chat · <number> · Archived" (the number when the name isn't it), and the last activity on the right. Row actions show on hover or keyboard focus (always on touch). Chats sit in folding sections like the sidebar's (**Direct messages**, **Groups**, **Communities** with one section per community), remembered per person; a search opens every section and also lists matching added chats with **Open** (otherwise they are only in the sidebar). Addable chats (direct chats, community groups and disappearing-message groups included) have a one-click **Add to Macro** (no dialog, no name: the Macro chat follows the WhatsApp name; unnamed groups show member names), and groups someone already shared with the viewer as "Shared with you by <owner>" with **Open**. **Can't be added (n)** is collapsed (searching unfolds it) and lists the chat with yourself, communities themselves ("A community has no messages of its own; add one of its groups"), and groups the account left, each with its reason. Saved contacts nobody wrote to yet (no last activity) are listed apart in a **Contacts** section below the others, name and "Direct chat · <number>", each with **Add to Macro**; search matches them by name or number. **New chat** beside the search (just the icon at phone width) opens **New WhatsApp chat**: a **Phone number** field (spaces, dashes, brackets and a leading `00` are fine; it needs the country code) and **Start chat**, which reads **Looking up…** while WhatsApp answers, then adds and opens the chat; otherwise the field says why ("<number> isn't on WhatsApp.", no answer, the hourly lookup limit, or the add's refusal) and the dialog stays open. A refused add shows DSS's specific reason in that chat's row. An account paired before the chat list existed shows only groups and chats with new messages until it is re-linked. |

Cancel sends `DELETE /whatsapp/pairing/<id>`; closing after the phone links
does not; closing while a new code is starting cancels that pairing too.
Disconnect results show as a toast; one WhatsApp did not confirm tells the
person to remove Macro under Linked devices on their phone.

## Telegram page states

| State | What shows |
| --- | --- |
| Not linked | **Connect**, or **Reconnect** once Telegram signed Macro out. After an account was linked before, **Link a different account** is beside it: plain **Connect** accepts only the same Telegram user. At phone width the row says to open Macro on a computer instead. |
| Linking | Dialog **Link Telegram** (`ph-no-capture`): a QR named "Scan this code with Telegram on your phone" that Telegram replaces about every 30 seconds. An attempt lasts 5 minutes; an expired one starts again on its own up to three times while the tab stays visible. |
| Password | An account with two-step verification asks for its **Password**, with its hint. A wrong one reads **That password is wrong. Try again.** and empties the field; the attempt goes on. |
| Linked | The person's Telegram name, **Telegram account options** → **Disconnect**, **Search Telegram chats**, and the chat list with **Add to Macro**. **Can't be added** holds Saved Messages, groups the account has left and chats whose messages delete themselves. There is no phone lookup and there are no communities. |

Scanning with an account that is connected somewhere else in Macro ends the
attempt: **This Telegram account is already linked somewhere else in Macro.
Disconnect it there, or use another account.** Reconnecting with another account
than before reads **This is a different Telegram account from the one linked
before.** Support's pairing dialog says the same. To move an account between
External and Support, disconnect it on one side and link it on the other; its
chats stay where they were.

While the server takes no new Telegram accounts, **Connect** answers
`linking_unavailable` and the card, or the open dialog, reads **Telegram linking
isn't available on this server yet. Ask your administrator.** It is not asked again
until a person presses the button.

A password goes only to `POST /telegram/login/<id>/password`. It is never in a
query key, a cache, a URL or a log, and the field empties on submit, cancel,
expiry and close.

## Driving it without a provider

Intercept DSS `/whatsapp/*`, `/telegram/*` and `/external-chats*` in the browser (Playwright `page.route`).
The functional test `apps/web/tests/functional/whatsapp-linked.spec.ts` is the
reference mock: it answers `whatsapp/account`, `whatsapp/connect`,
`whatsapp/pairing/<id>` (poll and `DELETE`), `whatsapp/chats` (`GET`),
`whatsapp/lookups` (`POST {phoneNumber}`) and `whatsapp/lookups/<id>` (poll),
`whatsapp/history-import` (`POST`),
`whatsapp/disconnect`, `external-chats` (`GET` the list; `POST` adds, body
`{provider: "whatsapp", remoteId: <jid>, kind}`), the `external-chats/<id>/…`
routes (with `draft`, `GET` and `DELETE`) and `entities/external_chat/<id>/…`, and flips the pairing to `success`
to simulate the phone scanning. `telegram-linked.spec.ts` mounts the whole of
External with both providers: it answers `telegram/account`, `telegram/connect`,
`telegram/login/<id>` (poll and `DELETE`), its `password`, `telegram/chats` and
`telegram/chats/<chatId>/history-import`. Never link a real account from an
automated run.

## External chat view

A group and a direct (one-to-one) chat open in the same view
(`features/external-chat`); both are an `external_chat` with `kind` `group` or
`direct` and a `provider`. A direct chat's header is the person and its details have no **Members**;
only its owner can send, and anyone it's shared with reads "Only
<owner> can reply in this chat" in place of the composer.

Open the added chat from External's sidebar or a shared link at
`/app/external/chat/:chatId`, in External's main pane.
The chat has its own timeline, data layer and entity sharing; it does not appear
as a native channel. **Share** uses ordinary people grants, access requests,
team sharing and link sharing for `external_chat`. Beside it is a copy-link
button, except on phones, where everyone finds **Copy Link** inside **Share**. Viewers can read the whole
timeline without connecting an account or belonging to the remote group.
In a channel composer, `@` offers the viewer's own external chats (each behind its
provider's flag) with their provider's logo; posting the mention shares the chat
with the channel's members (View), and the chip opens the chat in External. The owner sees those
channels in **Share** and can remove them.

The timeline pages newest-first from
`GET /external-chats/<id>/messages`, including verified sender names,
replies, reactions grouped by emoji with their reactors, edit/delete flags, attachment states, and delivery
for the caller's own sends. Entering the view marks messages read through `/read`.
The timeline uses Chat's layout: rows and the composer share Chat's centered
message column (`macro-message-width`) and custom scrollbar, and the view
stays at the bottom while media loads unless the reader scrolled up. A sent
image shows its local preview at once and keeps it, sized, when the stored
message replaces the pending one.
Ready images and videos show inline in Chat's media grid (click opens the
viewer), sized from WhatsApp's declared width/height before they load so the
timeline opens at the bottom. Stickers show small and unframed, GIFs loop muted
in place, voice notes read **Voice note · 0:42** above an inline player; bytes
come from the attachment's static file, like Chat's media. Other ready files
(PDF, text) show as file chips that open the stored file in a new tab; other
states show loading, unavailable or unsupported. Senders, reactors (the
reaction chip's tooltip), poll voters, members and mentioned people who are
not Macro users go by the chat owner's contact name for them, else their
WhatsApp name, else their phone number; "Unknown participant" only when
the provider gave neither (a LID with no number). They show the WhatsApp
profile picture the chat owner's account can see (`img[data-provider-picture]`)
over their initials, which stay when the picture is hidden, unset or not
fetched yet; the chat header and External's sidebar show the group's or
person's picture the same way, over the provider badge or the group/person
icon. `@<number>` in a body shows the
person: a verified Macro user as Chat's mention chip, anyone else that name in
bold.
Bare URLs are links with Chat's hover preview. **Forwarded** marks forwarded
messages. Polls (read-only tallies, "Vote in WhatsApp"), locations (**Open in
Maps**, no map tiles), contact cards and WhatsApp events render as small cards
(`data-external-chat-card="poll|location|contacts|event"`). Group changes, pins and
calls (`kind: "system"`) are one-line system rows like Chat's
(`data-system-activity="<id>"`, e.g. "Ana added Ben", "Missed group video
call"): no avatar, no actions, never unread. View-once media show like any
media; unknown types keep DSS's placeholder text. The header has the provider's badge and the chat name ("Community · Group"
for a community's group), a timer icon when WhatsApp's disappearing messages
are on (the timeline's start also says "Disappearing messages are on in
WhatsApp (7 days). Macro keeps them."), **Share**, and the standard side panel
toggle (**Show Side Panel**, `]`; **Show details** on touch). On phones and
tablets, Back, the provider badge/name, Share and details occupy the shared
floating split-header islands, positioned at the safe area like an open channel.
Like an in-view email thread, the details float over the timeline (`aside[aria-label="Block
details"]`, outside click or the toggle closes them, starts closed; on a
pane 900px or wider the timeline and composer move left to make room) and are a
bottom sheet on touch. Sections: **Members (n)** (groups only; list
`WhatsApp members`, you first, then admins, then by name, each with number and
an **Admin** badge, a search box past 12), **Sharing** (**Share…** opens the
same share dialog), **Syncing** (owner only: **Stop syncing** asks to confirm),
and "Owned by <owner>". The layout supports phone-width panes.

The composer placeholder names the caller's own sending phone ("Message Test 11
as +1…"); otherwise the reason replies are unavailable shows in its place. Sending requires view access, the caller's own connected account,
and current membership that permits posting. A shared second member can send
from their number without owning or re-adding the chat. Typing `@` in the
composer offers only the group's WhatsApp participants (not the sender, agents,
Macro items or `@here`); a picked person is sent as `@<digits>` with
`mentions: [jid]`, and a mentioning text follows files instead of captioning
them. Text/media/replies,
reactions, and edits/deletes of the caller's own recent messages use
`POST /external-chats/<id>/sends`; files stage through `/attachments`.
The detail's `limits` supplies allowed MIME types, bytes and the edit window.
The owner may stop syncing (details → **Syncing**, groups and direct chats) with
`DELETE /external-chats/<id>`; history remains readable.

A Telegram chat is the same view, with these differences: only its owner sends,
in groups too (others read "Only <owner> can reply in this chat"); the composer
offers no `@` mentions and sends plain text, up to 4,096 characters; a text over
1,024 characters follows its file instead of captioning it; and groups list no
members, polls show no votes and there are no profile pictures. While the chat's
messages delete themselves in Telegram, its owner reads **Messages here delete
themselves in Telegram, so you can't reply from Macro.** in place of the composer;
the chat stays readable, and a message that deletes itself shows as
*Self-destructing content isn't kept in Macro*. Other people's protected messages
read *Protected content isn't kept in Macro*.

Any viewer, including one who can't reply, can make a task from a message:
**Task** in the row's hover toolbar, or **Create task** in the touch action
drawer, opens the task composer titled with the first 70 characters of the
text (mentions as `@<name>`; Macro users mentioned at either end are left out
and preselected as assignees) and a mention of the chat as its content. The
mention opens the chat, not the message. The task has no **Source**: the
properties service's entity references don't include external chats. Pending,
deleted and system rows have no task action.

After adding a WhatsApp chat, earlier messages (up to 500 messages or 90 days) come from the
owner's phone only when they press Import. While a chat is
`waiting_for_phone`, its owner sees a bar under the chat header ("Open
WhatsApp on your phone to import earlier messages." with **Import**), and on desktop and
tablets a closable bottom-right prompt **Import WhatsApp history** with
**Import** and **Not now** covers all their waiting chats (never on phones, where it would
cover the composer; a close sticks until another chat needs it). Both Import actions post
`/whatsapp/history-import`. A Telegram chat is `ready_to_import` instead: its owner
sees the same bar ("Import the earlier messages of this chat from Telegram.") and
**Import** posts `/telegram/chats/<chatId>/history-import` for that chat alone,
while shared viewers read *Its owner hasn't imported the earlier messages*. No
phone is needed. The bar comes back after a disconnect, or when Telegram could
not deliver everything. The detail's `backfill` drives the header's
subtitle: **WhatsApp · Importing history…** while `pending`/`running`, and
*Earlier messages wait for the owner's phone* for shared viewers while
`waiting_for_phone`; the same line shows above the oldest message. `waiting_for_message` (nobody has posted since adding, so nothing to
import from yet) shows nothing; the first message makes it importable. Imported
messages appear older than what is shown as each page lands (pushed as
`external_chat_changed`), without moving the viewer's scroll position. `done` is
silent; `partial` leaves **Only the last 90 days, up to 500 messages, are
imported. Older ones stay in WhatsApp.** (or Telegram) above the oldest message.
When the import stored none, the empty timeline says the same after **No
messages yet.**: the chat is syncing, its messages are just older than that.

Pending and uncertain sends are read from `GET .../sends`. An `unknown` outcome
may already have arrived and must never be resent automatically. Requests are
limited to one per second per user across groups; HTTP 429 carries
`Retry-After: 1`. Retain an intent key when retrying the same request.

Settings → Notifications → **External** has one switch per provider that is on,
**WhatsApp on mobile** and **Telegram on mobile**.

Mock only `/whatsapp/*`, `/telegram/*` and `/external-chats*` for functional verification;
never link a real account.
Soup/search integration is deferred.

## Asking an agent, and its draft

| Action | Offered to | Opens |
| --- | --- | --- |
| **Ask Macro**, in the chat's header | Everyone who can read the chat | The agent composer, unsent, with the chat's link |
| **Propose a reply**, above the composer | Viewers who can send now | The same, asking for a draft that waits on the chat for them |

The request never holds the chat's name or a message: take the chat's id from
the link and read it. A draft an agent leaves shows above the composer as
**Reply drafted by <agent>**, without a reload, only to the person the agent
acts for: others the chat is shared with see nothing. That person edits it and
presses **Approve and send**, or **Turn down**. The text is plain and goes out
exactly as shown. Say a draft waits for approval, never that it was sent.

Edits are kept only while the chat is open, as on a ticket in Support: leaving it
before sending brings back the agent's text.

A newer draft replaces the one shown, with any edits. If a draft was sent,
replaced or turned down elsewhere before it was approved here, nothing is sent;
edited text stays in a notice with **Copy text**. The same notice holds the text
when the provider refused or never confirmed the message. While the chat takes
no sends the draft says why, can't be edited, and can only be turned down.
