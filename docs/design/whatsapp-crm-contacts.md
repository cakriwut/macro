# External message contacts in CRM

Status: proposed; not implemented. Checked against the self-hosted source at
`3b21e9ffb2`: no code connects an external chat to a CRM contact, and there is no
**Add to CRM** action. This covers contact details, not sharing messages or
importing a whole address book. The requirement applies to every external message
channel. There are two today, [WhatsApp](../architecture/whatsapp-linked-devices.md)
and [Telegram](../architecture/telegram-linked-accounts.md).

## What happens today

Adding an external chat does **not** create or update a CRM contact. The
WhatsApp
[adoption path](../../crates/comms/whatsapp/whatsapp_linked/outbound/src/pg/adoptions.rs)
creates an external chat, its owner grant and account membership, and tracks
the chat picture. It has no CRM write, and neither has Telegram's
(`crates/comms/telegram/telegram_linked/outbound/src/pg/adoptions.rs`). The chat is owned by the person who
adds it; CRM contacts instead belong to a team and can be private or
team-visible. Adding or sharing a chat is not consent to publish a person's
address-book details to a team.

The table describes WhatsApp. Telegram gives a person's name, but Macro reads no
profile pictures from it and does not expose a phone number.

A [Support](../architecture/support.md) ticket can be linked to a CRM company or
contact. That is a separate feature and does not import contact details.

| Detail | Available to the external chat | CRM on chat add |
| --- | --- | --- |
| Name | A direct chat uses the owner's saved name, WhatsApp name, or a fallback. Group participants are named separately; the group name is not a person. See [`provider.rs`](../../crates/comms/whatsapp/whatsapp_linked/core/src/provider.rs) and [`people.rs`](../../crates/comms/whatsapp/whatsapp_linked/core/src/people.rs). | Not copied. |
| Phone | The chat list exposes a number only for a phone-number JID. Other verified phone/LID aliases can become known later. A LID is not a phone number. See [`service.rs`](../../crates/comms/whatsapp/whatsapp_linked/core/src/service.rs) and [`jid.rs`](../../crates/comms/whatsapp/whatsapp_linked/core/src/jid.rs). | Not copied. CRM supports validated E.164 numbers with manual or CSV provenance, subject to its phone-write rollout gate; it has no WhatsApp source. |
| Avatar | The owner's account tracks the added chat's picture and, separately, new non-Macro senders' pictures. Fetching is asynchronous and budgeted; privacy settings, absence, delays or errors may leave it unavailable. A group picture is not a person's picture. See [WhatsApp linked devices](../architecture/whatsapp-linked-devices.md#groups-and-adding-chats). | Not copied. CRM's contact header currently looks up a Macro profile picture by email, not a WhatsApp avatar ([adapter](../../apps/web/src/features/crm/crm-adapter.ts), [header](../../apps/web/src/features/crm/views/contact-header.tsx)). |

The chat's owner-specific names and pictures are not necessarily what another
provider account sees. Each provider may expose different fields and identity
evidence; a phone number, name or picture cannot be promised for every person.
Neither adding a group nor seeing a sender implies that every participant has
a tracked picture or should become a contact.

## Recommendation

Offer the chat owner an explicit **Add to CRM** action for the other person in
an added direct chat, regardless of provider. Keep ordinary chat adoption
unchanged. Before committing, show the currently available name, validated
phone and avatar, identify their provider origin and let the owner select the
fields, destination team, and permitted contact visibility. Explain that
team-visible fields become visible to authorized team members. For creation,
offer private by default only when the CRM private-record gate and
`private_at_creation` allow it; otherwise
require an explicit team-visible choice rather than silently widening access.
For an existing record, show its effective visibility and require confirmation
of that scope; never change its visibility as a side effect. Existing private
eligibility and parent-company rules still apply. Users without an eligible
team or CRM access can still add and use the chat, but cannot export it to CRM.

The user chooses to create a contact or attach the details to a contact they
can access. Never silently match or merge by name or number: shared, reused,
changed, or absent numbers do not prove CRM identity. If the person is already
linked for this owner, provider, account, chat, person and team, open that link
instead of creating another; if it is inaccessible, do not reveal its identity.
Require an explicit choice for a new link rather than exposing hidden or
private contacts. Resolve retired contact IDs through `crm_contact_aliases`
and recheck the resulting record's visibility.

No automatic group participant import in this version; a future per-person
action needs its own consent and identity design.

### Fields and ownership

- Copy a real saved/contact or provider name when selected, not a formatted
  phone fallback or the generic chat fallback. Preserve existing CRM names by
  default; replacing one requires the user to select that exact replacement.
  Carry name origin in the provider projection; if the stored chat-list name
  cannot be distinguished from a fallback, leave it unavailable rather than
  guessing from the text.
- Take a number only when the provider supplies reliable evidence that it
  belongs to the direct-chat person in the owner's account. For WhatsApp this
  means the phone JID or a verified phone/LID alias. An alias is chat-scoped
  and its evidence account can be null, so do not treat that column as an
  account-ownership proof. Normalize and validate through CRM's existing phone
  rules, limits and rollout gate. If a number is unavailable or validation
  fails, leave it absent and say why; never derive digits from a LID, username
  or other opaque provider ID or initiate a bulk provider lookup. Extend CRM
  phone provenance and its database constraint for each supported provider,
  with compatible reader rollout before any new writer. Existing manual/CSV
  values and sources remain intact.
- A selected avatar requires a CRM-owned image with a lifecycle independent of
  the chat's tracked file. For WhatsApp, staged picture bytes are cleared after
  storage, so an authorized image service must read the stored static file and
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
- Store provenance and the source provider/account/chat/person link separately
  from editable CRM values. Explicit field selection is a snapshot, not
  permission for silent ongoing changes. A later **Update from [provider]**
  previews current CRM values and requires a fresh explicit selection and
  confirmation. Never overwrite a manual edit or restore a removed value
  automatically. Keep CRM's
  full-replacement phone editor semantics: removing a provider-sourced number
  removes it, while retained numbers keep their source. A later preview may
  offer it again only as an unselected addition. Compare a contact revision or
  equivalent current field values at commit; if an edit raced the preview,
  reject and ask for a new preview rather than applying stale selections.

### Boundaries, failure and lifecycle

Implement a provider-neutral import contract backed by a narrow provider-owned,
owner-authorized projection of the selected direct-chat person; the CRM domain
owns validation, contact writes, visibility, and provenance. Namespace source
identity by provider and account as well as chat and person; never equate
identifiers across providers or accounts, even if their text matches. Each
provider must specify its identity evidence, field availability, authorization
and disconnect/revocation behavior before enabling imports; unsupported or
unverifiable fields remain unavailable. For WhatsApp, a direct chat can be
added before the other person has sent a message and acquired an
`external_chat_person` row: the projection must also work from the chat's
remote JID without inventing a verified alias. Other providers need an equally
reliable identity without assuming a JID or a person row exists. Compose the
projection and CRM domain at an authorized application boundary rather than
letting provider persistence write CRM tables directly. Recheck account
ownership, connected/adopted chat, current team membership, CRM access,
target contact and parent-company visibility at commit, not just at preview.
Fence on the account's captured authorization generation and connected state,
or an equivalent provider-specific revocation mechanism, in the transaction
that commits the receipt and CRM write.
Do not grant chat access from CRM or CRM access from chat sharing. The target
team is captured on confirmation and rechecked, never inferred anew for a
queued retry.

Use an idempotency key and a durable receipt for the confirmed operation,
scoped to the actor, source and destination. Record and compare the canonical
confirmed payload, including selected fields, visibility, team, target and
contact revision; reject reuse of a key with a different payload as a conflict.
Concurrent retries must not create duplicates or apply a later selection
accidentally. A failed CRM write must not undo chat adoption. Stage any image
safely and compensate or queue cleanup on failure; a committed contact must
not point to a missing staged image. If the picture is not ready, report that
field as unavailable, not as imported. No provider calls or long image
transfers inside the CRM write transaction.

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
disable new writes and drain accepted work before rollback. Keep readers and
cleanup compatible with all persisted provider sources and CRM-owned images;
declare that compatible release as the rollback floor. Rolling back below it
requires an explicit migration or removal of incompatible persisted data first.
Instrument the export as one correlated flow with opaque entity IDs, field
counts and outcomes, never names, phone numbers, images or message content.

Acceptance requires: adding chats alone never changes CRM; owner and team
authorization are rechecked under races; a confirmed direct-chat copy keeps
only selected available fields; LID-only, invalid-number and hidden-avatar
cases remain usable without fabricated data; two concurrent confirmations and
retries converge; existing contacts and manual edits are preserved; image
replacement, detach, deletion, merge and revoked access cannot leak or
resurrect data. Shared-chat viewers cannot export the owner's address book.
The same contract applies to each provider, Telegram included: absent or opaque
identifiers are not phone numbers, identical IDs
in different providers or accounts never collide, and revocation prevents
stale imports. No group-wide or background contact creation occurs.
