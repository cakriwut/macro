# WhatsApp contacts in CRM

Status: proposed; not implemented. This covers contact details, not sharing
WhatsApp messages or importing a whole address book.

## What happens today

Adding a WhatsApp chat does **not** create or update a CRM contact. The
[adoption path](../../crates/comms/whatsapp/whatsapp_linked/outbound/src/pg/adoptions.rs)
creates an external chat, its owner grant and account membership, and tracks
the chat picture. It has no CRM write. The chat is owned by the person who
adds it; CRM contacts instead belong to a team and can be private or
team-visible. Adding or sharing a chat is not consent to publish a person's
address-book details to a team.

| Detail | Available to the external chat | CRM on chat add |
| --- | --- | --- |
| Name | A direct chat uses the owner's saved name, WhatsApp name, or a fallback. Group participants are named separately; the group name is not a person. See [`provider.rs`](../../crates/comms/whatsapp/whatsapp_linked/core/src/provider.rs) and [`people.rs`](../../crates/comms/whatsapp/whatsapp_linked/core/src/people.rs). | Not copied. |
| Phone | The chat list exposes a number only for a phone-number JID. Other verified phone/LID aliases can become known later. A LID is not a phone number. See [`service.rs`](../../crates/comms/whatsapp/whatsapp_linked/core/src/service.rs) and [`jid.rs`](../../crates/comms/whatsapp/whatsapp_linked/core/src/jid.rs). | Not copied. CRM supports validated E.164 numbers with manual or CSV provenance, subject to its phone-write rollout gate; it has no WhatsApp source. |
| Avatar | The owner's account tracks the added chat's picture and, separately, new non-Macro senders' pictures. Fetching is asynchronous and budgeted; privacy settings, absence, delays or errors may leave it unavailable. A group picture is not a person's picture. See [WhatsApp linked devices](../architecture/whatsapp-linked-devices.md#groups-and-adding-chats). | Not copied. CRM's contact header currently looks up a Macro profile picture by email, not a WhatsApp avatar ([adapter](../../apps/web/src/features/crm/crm-adapter.ts), [header](../../apps/web/src/features/crm/views/contact-header.tsx)). |

The chat's owner-specific names and pictures are not necessarily what another
WhatsApp account sees. A phone number, name or picture cannot be promised for
every person. Neither adding a group nor seeing a sender implies that every
participant has a tracked picture or should become a contact.

## Recommendation

Offer the chat owner an explicit **Add to CRM** action for the other person in
an added direct chat. Keep ordinary chat adoption unchanged. Before committing,
show the currently available name, validated phone and avatar, identify their
WhatsApp origin and let the owner select the fields, destination team, and
permitted contact visibility. Explain that team-visible fields become visible
to authorized team members. For creation, offer private by default only when
the CRM private-record gate and `private_at_creation` allow it; otherwise
require an explicit team-visible choice rather than silently widening access.
For an existing record, show its effective visibility and require confirmation
of that scope; never change its visibility as a side effect. Existing private
eligibility and parent-company rules still apply. Users without an eligible
team or CRM access can still add and use the chat, but cannot export it to CRM.

The user chooses to create a contact or attach the details to a contact they
can access. Never silently match or merge by name or number: shared, reused,
changed, or absent numbers do not prove CRM identity. If the person is already
linked for this owner, account, chat and team, open that link instead of
creating another; if it is inaccessible, do not reveal its identity. Require
an explicit choice for a new link rather than exposing hidden or private
contacts. Resolve retired contact IDs through `crm_contact_aliases` and recheck
the resulting record's visibility.

No automatic group participant import in this version; a future per-person
action needs its own consent and identity design.

### Fields and ownership

- Copy a real saved/contact or WhatsApp name when selected, not a formatted
  phone fallback or the generic chat fallback. Preserve existing CRM names by
  default; replacing one requires the user to select that exact replacement.
  Carry name origin in the provider projection; if the stored chat-list name
  cannot be distinguished from a fallback, leave it unavailable rather than
  guessing from the text.
- Take a number only from the direct chat's phone JID or a verified phone/LID
  alias for its person in the owner's added chat. An alias is chat-scoped and
  its evidence account can be null, so do not treat that column as an
  account-ownership proof. Normalize and validate through CRM's
  existing phone rules, limits and rollout gate. If only a LID is known, or
  validation fails, leave the number absent and say why; never derive digits
  from a LID or initiate a bulk WhatsApp lookup. Add a WhatsApp provenance to
  the CRM phone model and database constraint, with compatible reader rollout
  before any new writer. Existing manual/CSV values and sources remain intact.
- A selected avatar requires a CRM-owned image with a lifecycle independent of
  the chat's tracked file. Staged picture bytes are cleared after storage, so
  an authorized image service must read the already-stored static file and
  copy validated bytes to CRM-owned storage. It must authorize the source
  chat and the destination, never expose the source file ID as the CRM image,
  and treat a source deleted or replaced during the copy as unavailable or
  require a fresh preview; never substitute a different image silently.
  Detaching the chat or replacing its picture can delete the source file, and
  a file ID is a bearer-readable capability. Do not make a new provider fetch
  merely for CRM. Add a contact image field and a CRM-authorized read contract
  rather than assuming the
  existing email-profile lookup supports it. If the image is pending or
  unavailable, create the contact without it and offer a later explicit update.
- Store provenance and the source account/chat/person link separately from
  editable CRM values. Explicit field selection is a snapshot, not permission
  for silent ongoing changes. A later **Update from WhatsApp** previews current
  CRM values and requires a fresh explicit selection and confirmation. Never
  overwrite a manual edit or restore a removed value automatically. Keep CRM's
  full-replacement phone editor semantics: removing a WhatsApp-sourced number
  removes it, while retained numbers keep their source. A later preview may
  offer it again only as an unselected addition. Compare a contact revision or
  equivalent current field values at commit; if an edit raced the preview,
  reject and ask for a new preview rather than applying stale selections.

### Boundaries, failure and lifecycle

Implement a narrow provider-owned, owner-authorized projection of the selected
direct-chat person; the CRM domain owns validation, contact writes, visibility,
and provenance. A direct chat can be added before the other person has sent a
message and acquired an `external_chat_person` row: the projection must also
work from the chat's remote JID without inventing a verified alias. Compose
them at an authorized application boundary rather than letting WhatsApp
persistence write CRM tables directly. Recheck account
ownership, connected/adopted chat, current team membership, CRM access,
target contact and parent-company visibility at commit, not just at preview.
Fence on the account's captured authorization generation and connected state,
as adoption does, in the transaction that commits the receipt and CRM write.
Do not grant chat access from CRM or CRM access from chat sharing. The target
team is captured on confirmation and rechecked, never inferred anew for a
queued retry.

Use an idempotency key and a durable receipt for the confirmed operation,
scoped to the actor, source and destination; concurrent retries must not create
duplicates or apply a later selection accidentally. A failed CRM write must
not undo chat adoption. Stage any image safely and compensate or queue cleanup
on failure; a committed contact must not point to a missing staged image. If
the picture is not ready, report that field as unavailable, not as imported.
No provider calls or long image transfers inside the CRM write transaction.

Unlinking or detaching the chat stops future updates and removes the source
link, but retains previously confirmed CRM fields and their independent image;
this is an explicit copy, not a live grant. Re-adding a detached chat creates
a new chat ID and no old link is revived: a new explicit action must choose
an existing contact or create one. Trashing a CRM contact suspends its link
and updates while preserving its image for restoration; permanent purge
removes the link and releases its CRM-owned image through durable cleanup.
Disconnect, account removal, team departure, merge, visibility changes, image
replacement and races with confirmation must enforce the same authorization
and ownership rules; stale work must not recreate links or deleted contacts.
Confirmed data can be removed or edited through CRM. Any stronger retroactive
deletion promise would need a separate product and privacy decision.

### Acceptance and rollout

Ship behind an explicitly declared feature flag only after CRM readers,
phone-source constraints, image authorization, and cleanup understand the new
data. With the flag off, adoption and existing CRM reads/writes are unchanged;
disable new writes and drain accepted work before rolling back readers.
Instrument the export as one correlated flow with opaque entity IDs, field
counts and outcomes, never names, phone numbers, images or message content.

Acceptance requires: adding chats alone never changes CRM; owner and team
authorization are rechecked under races; a confirmed direct-chat copy keeps
only selected available fields; LID-only, invalid-number and hidden-avatar
cases remain usable without fabricated data; two concurrent confirmations and
retries converge; existing contacts and manual edits are preserved; image
replacement, detach, deletion, merge and revoked access cannot leak or
resurrect data. Shared-chat viewers cannot export the owner's address book.
No group-wide or background contact creation occurs.
