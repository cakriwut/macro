# Customer assets: reviewed usage and feature proposal

**Status:** proposed. Nothing here is implemented, and no live-app tests were run.

## 1. Requirements and recommendation

Manage 20+ customer deployments, with multiple applications/environments per customer, several contacts, contract scope and expiry, and licence/agreement evidence received through email. Licensing is recorded only: no key issuance or enforcement. Do not store contract values now. Future financial records start creator-only with explicit sharing. No customer portal.

**Recommended initial setup:** CRM is the canonical customer/contact directory; one Macro app database, **Customer Assets**, holds linked operational records; Drive holds evidence and runbooks; projects/tasks track support and renewals. Start creator-only and share deliberately. Do not build a separate service.

Three separate CRM pipelines were considered instead. Pipelines are convenient for company-page cards, but the primary need is explicit contract/deployment/licence relationships, not a sales funnel. Do not maintain duplicate authoritative records in both places.

One database is appropriate only while its readers may see all operational tables and customers. If access differs by customer, use a database per access group (or customer) and accept fragmented portfolio reporting. Saved views, hidden columns, and filters are not permission boundaries. Future financial values belong in a separate private database, never a hidden column.

## 2. What is established, and what is not

| Area | Evidence and implication |
| --- | --- |
| CRM | Companies/People, custom properties, discussion, email association, projects, and pipeline entries exist. Use CRM identities rather than a duplicate customer/contact table. |
| Database | Typed cells, several tables, related rows, document/company/contact/project/email mentions, and shared saved views are documented. Use these for operational records. |
| Relations | Product docs describe same-database relations. Backend `link_target` also accepts another database the viewer can reach. The earlier universal "same database only" claim was incorrect. CRM storage hosts have their own restrictions; do not assume cross-pipeline relations are available. |
| Drive | Files/folders, owner/editor/commenter/viewer sharing, and extracted email attachments exist. Attachments outside folders are hidden by the default Drive filter. |
| Database placement | Product docs say newly created databases are not placed in folders; backend supports owner-authorized filing. Show the database separately in the layout below, rather than relying on a particular folder UI. |
| Email | Gmail/Outlook sync and explicit Companies/Contacts properties exist. Association does not share a thread. Mailbox removal clears synced email; automatic attachment import is conditional. |
| Dates | Task due/start triggers and scheduled routines exist. A generic database-column expiry trigger is not established. A scheduled agent is a best-effort aid, not guaranteed alert delivery. |
| Permissions | Database/pipeline resource sharing exists; personal properties are owner-private but are not an arbitrary selected-person ACL for a shared column. Use separate resources for different audiences. |

Sources: repository `apps/docs/product/{crm,databases,drive,routines,tasks}.mdx`, `apps/docs/concepts/properties.mdx`, `crates/databases/databases/{README,AGENTS}.md`, and `core/src/service/ops/columns.rs:1049-1080`. This is a repository-based design review, not a live-app verification.

## 3. Concrete Drive structure

Folders organize files; the database is the index for structured records. Put stable IDs in filenames so renaming a customer does not break identification. Link actual Macro documents from database cells; do not rely on textual paths.

```text
Drive
|
+-- Customer Operations/                 creator-only initially
|   +-- CUST-001/
|   |   +-- Overview.md                  CRM company + database links
|   |   +-- Contracts/
|   |   |   +-- CTR-001/
|   |   |       +-- CTR-001_scope-reviewed_2027-01-10.pdf
|   |   |       +-- CTR-001_amendment-01_reviewed.pdf
|   |   +-- Deployments/
|   |   |   +-- DEP-001/
|   |   |   |   +-- DEP-001_runbook.md
|   |   |   |   +-- DEP-001_installation-report_2027-01-15.pdf
|   |   |   +-- DEP-002/
|   |   +-- Licences/
|   |   |   +-- LIC-001/
|   |   |       +-- LIC-001_proof-reviewed_2027-01-12.pdf
|   |   +-- Support/                     diagnostic files; no credentials
|   +-- CUST-002/
|   +-- ...
|
+-- Customer Originals - Restricted/     separate private root; never under shared root
|   +-- CUST-001/
|   |   +-- Source-manifest.md            business IDs + source email/original links
|   |   +-- CTR-001_signed-original_2027-01-10.pdf
|   |   +-- CTR-001_source-message_2027-01-10.pdf
|   |   +-- LIC-001_original-proof_2027-01-12.pdf
|   +-- ...
|
+-- Customer Assets                     Macro database, shown separately
+-- Contract Financials                 FUTURE ONLY; separate private database
```

- "Reviewed" means someone checked for prices, secret keys, personal data, and other restricted content before sharing. Do not claim a file is redacted without actually redacting it.
- Originals are preserved unchanged as distinct files; amendments and renewals are new evidence, not overwrites. Document version history is useful for runbooks, not a substitute for preserving each executed agreement.
- Source-message PDFs preserve readable context, not necessarily complete original message headers or a legally compliant archive. If formal retention is required, use a records system with validated export, retention, legal hold, and audit guarantees.
- At this scale, put ID-prefixed files directly in each Contracts/Licences folder when there is only one file per record. The deeper per-record folders above are optional, useful for several amendments or evidence files.
- Do not share the operations root until all content is safe for its intended audience. Folder grants can widen access; check effective permissions after moves. Restricted originals must not inherit operational grants.
- A document reference neither grants access nor guarantees retention. Verify visibility, downloadability, and ownership separately.
- Secret licence keys and credentials belong in an approved vault, not the database or runbook. Licence reference numbers are ordinary metadata.

## 4. Concrete database structure

```text
Customer Assets (one sharing boundary)
  Contracts --------< Coverage >-------- Deployments
       |
       +------------< Licences --------> Deployments

  OPTIONAL for pooled/per-install allocations:
  Licences --------< Licence Assignments >-------- Deployments

  CRM Company / CRM Contact references: existing directory identities
  Documents references: Drive evidence/runbooks
  Project references: support work
```

These are Macro user tables, not proposed PostgreSQL migrations. Start with four tables (Contracts, Deployments, Licences, Coverage). Add Licence Assignments when pooled or per-install allocation attributes exist, including in the walkthrough below. Business IDs supplement Macro row UUIDs. "Required", "unique", and "same customer" are intended business rules; generic typed columns do not by themselves prove those rules are enforced.

| Table / one row per | Fields and Macro types |
| --- | --- |
| **Contracts** / executed agreement, order, or amendment | Contract ID [Text]; Customer [Company reference, verify picker]; Agreement type [Select]; Parent agreement [related Contracts row, optional]; Scope summary [Text, reviewed for sensitive content]; Start [Date]; End [Date, optional]; Term type [Select: fixed, perpetual, unknown]; Notice deadline [Date, optional]; Lifecycle [Select: draft, executed, superseded, terminated]; Termination/supersession effective date [Date, optional]; Responsible person [People: internal Macro user]; Operational evidence [Documents, reviewed copies only]. No Value column. |
| **Deployments** / customer + application + independently managed installation/environment | Deployment ID [Text]; Customer [Company]; Application [Select]; Site label [Text]; Environment [Select: production, test, disaster recovery]; Version [Text]; Lifecycle [Select: planned, active, retired]; Technical contacts [Contacts references]; Responsible person [People]; Runbook [Documents]; Support project [Projects]; Last upgrade [Date]. No secret endpoints or credentials. |
| **Licences** / recorded grant or renewal term | Licence ID [Text]; Customer [Company]; Granting agreement [related Contracts row, optional]; Application [Select]; Licence model [Select: subscription, perpetual, capacity-based, other]; Licensed quantity [Number, optional]; Unit [Select: users, cores, instances, other]; Start [Date]; End [Date, optional]; Term type [Select: fixed, perpetual, unknown]; Maintenance end [Date, optional]; Previous grant [related Licences row, optional]; Evidence [Documents, reviewed copies only]; Verification [Select: pending, verified, rejected]; Responsible person [People]; Deployments [related Deployments rows, only in the four-table version]. |
| **Coverage** / contract-to-deployment scope item | Coverage ID [Text]; Contract [related Contracts row]; Deployment [related Deployments row]; Coverage kind [Select: implementation, support, maintenance, other]; Included scope/exclusions [Text]; Service tier [Text]; Coverage start/end [Date]; Verification [Select: pending, verified]. These dates may differ from the agreement's dates. |
| **Licence Assignments** / recorded licence allocation to a deployment for a period | Assignment ID [Text]; Licence [related Licences row]; Deployment [related Deployments row]; Allocated quantity [Number, optional]; Start/end [Date, optional]; Notes [Text]. This records allocation, not actual usage or technical enforcement. |

**Why linking tables:** one agreement can cover several deployments; a deployment can have separate implementation/support contracts. Coverage records those scope attributes. A pooled licence needs Licence Assignments when allocations differ by quantity or period; a simple multi-row Deployments relation cannot preserve those attributes. Start directly with the fifth table for capacity-based allocations. Converting from the four-table version requires reviewing every relation and creating assignment rows without dropping the original links until reconciliation succeeds.

**Restricted provenance:** omit Restricted original and Source email columns from the operational database by default. Store them in the private customer Overview/source manifest with business IDs and source identifiers. A hidden target may still reveal a title or its existence. If needed, use a separate private provenance database, not private tables in Customer Assets.

**Contact responsibilities:** use CRM roles plus separate contact-reference columns where needed (Technical, Commercial, Billing). Contacts are customer people; People fields are internal Macro users. Backend entity support is established, but the product Types list does not explicitly name Company/Contact column creation. Verify creation, picker and read behavior in the deployed version before rollout. If unavailable, temporarily use a stable Customer/Contact ID and CRM mention; that is a manual reference, not a validated relationship. A contact currently has one CRM company; consultants spanning several customers are a known limitation, not a reason to duplicate identities silently.

### Business rules and operational views

- Business IDs must be stable and unique within the portfolio. Renaming a file, company, or application must not replace its identity.
- Require a customer on Contracts/Deployments/Licences and endpoints on linking rows. Check that linked records have the same customer and compatible application. Exceptions, such as reseller-owned grants, require explicit review rather than guessing.
- Relation columns are multi-valued by construction. Enforce one parent, predecessor, granting agreement and one endpoint of each kind as a process rule initially; inspect zero/multiple values in the weekly review. Verify single-entity Company column configuration rather than assuming cardinality from its label. A filtered view counting relation values is not promised as available.
- Start must not exceed End; blank End means unknown unless explicitly marked perpetual. Unknown dates are review items, never assumed active forever.
- A perpetual right to use an application does not mean perpetual maintenance/support.
- Renewals are new records linked to the previous grant/agreement. Preserve prior scope, term, evidence, and allocations. Overlapping terms may be legitimate; avoid counting both as current capacity.
- Confirm that quantities use the same unit before comparing allocations with licensed capacity. Never infer live utilisation from allocation records.
- "Covered" means a verified Coverage row, applicable scope, and dates within the agreement's effective interval, including any termination/supersession effective date. Before declaring current coverage, manually inspect both Coverage and Contract; a verified row under a terminated contract is insufficient. When changing contract lifecycle, record the effective date and review affected coverage and follow-up tasks. Preserve original contractual dates and historical scope rather than rewriting the past. Automatic cross-table validation is proposed work.
- Use explicit dates and a documented business timezone. Store notice deadlines separately from expiry; review them from the signed agreement.

| Saved view / table | Purpose |
| --- | --- |
| Contracts: Notice deadlines | Fixed dates in the chosen planning window, sorted earliest first; create renewal tasks before notice deadlines, not only contract end. |
| Licences: Expiring / needs review | Fixed-term expiry window; separate view for missing dates/evidence or pending verification. |
| Deployments: Active by customer | Filter active installations, then select customer; does not enforce customer-level privacy. |
| Coverage: Support register | Verified support/maintenance scope, dates and service tiers for each installation. |
| Licence Assignments: Allocation register | Licence and installation allocation records; quantity checks are manual initially. |

Use fixed-date filters or supported filter controls initially. Live relative-date formulas, cross-table computed coverage, automatic integrity checks, and aggregate dashboards require verification or feature work; do not promise them as existing functionality. Record due tasks for important dates and check the register weekly. A daily routine may assist, but its history must be reviewed; it belongs to its creator and is not a team-owned automation.

## 5. Walkthrough with fictional IDs

Customer `CUST-001` has application A in production (`DEP-001`) and test (`DEP-002`), plus application B in production (`DEP-003`).

1. Create the company and its technical/commercial contacts in CRM.
2. Add those three deployment rows; link runbooks and a support project where needed.
3. Record `CTR-001`, ending 2027-12-31, with a notice deadline of 2027-09-30. Its scope covers application A only. Add two Coverage rows linking it to DEP-001/DEP-002; DEP-003 must not inherit coverage.
4. Record `LIC-001`, a verified 100-user grant ending 2027-12-31. Allocate 80 users to DEP-001 and 20 to DEP-002 in two assignment rows. These numbers record allocation, not concurrent usage.
5. File the signed agreement, incoming-message context, and licence proof under restricted originals. Link reviewed operational copies from the database. Explicitly associate the source email with the CRM company; a teammate may still lack email access.
6. Before the notice deadline, create an assigned renewal task. When a renewal arrives, create CTR-002/LIC-002 with new dates and references to their predecessors. Keep the old records and their evidence.
7. For a DEP-003 incident, consult its Coverage rows. If none apply, mark coverage as unverified/absent in the review; do not assume support entitlement because application A is supported.

## 6. Gap assessment and feature priorities

| Priority | Gap / proposed enhancement | Boundary |
| --- | --- | --- |
| 1 | **Durable "File as customer evidence"**: select customer/record, copy selected attachments and readable message context, preserve source IDs/timestamps, link only after storage succeeds, retry without duplicates. | Explicit destination/access review; restricted by default. Verify mailbox-disconnect retention. No legal-hold guarantee implied. |
| 2 | **Deterministic date alerts** for notice deadlines, licence expiry, and maintenance expiry. | Reuse task-date scheduling concepts, not an agent-only scan. Re-arm changed dates; catch up missed alerts; retry delivery; deduplicate per record/date/offset; recheck access; support owner handover. This is new work. |
| 3 | **Asset validation and coverage summaries**: same-customer/application checks, effective coverage, allocation units, missing evidence, renewals. | Domain rules over reusable database operations/UI, not parallel storage. Validate full history and authorised records, not a single loaded page. Distinguish no coverage from hidden/incomplete coverage. |
| 4 | **CRM linked asset view / starter template** for the recommended database structure. | Discovery and totals obey database permissions. No duplicate pipeline rows. Create private resources atomically; do not inherit team access accidentally. |
| Deferred | Structured multi-company contact responsibilities; selective financial record sharing. | Financials use a separate private app database first. No need for field-level ACLs, a portal, licence issuance, or a new service now. |

Cross-database relations are not a blanket backend gap. Verify any CRM-host relation feature before proposing it. The preferred same-database model avoids needing it initially.

Any implementation follows `database-core`: keep host authorization at its boundary, reuse `DatabaseOp` batches, shared database editor/capabilities and existing properties, preserve type safety, and instrument flows. New automation must define timezone, retries, permission checks and creator handover before rollout.

## 7. Scenario-based correctness evaluation

These are design acceptance cases, not executed app tests.

| Scenario | Required outcome / evaluation |
| --- | --- |
| One customer, three installations, two applications | Separate deployment identities and contacts; no overwrite; supported by the model. |
| One contract covers production and test, not the other application | Coverage junction enumerates only the included installations; no customer-wide inferred coverage. |
| Separate implementation and support agreements | Multiple Coverage rows with different kinds and periods; no single "contract" field overwrites scope. |
| A pooled licence spans two installations | Separate assignments and comparable units; flagged for review if over-allocated. Automated check is proposed, not current. |
| Perpetual licence but maintenance expires | Separate licence term and maintenance date; continued use is not confused with continued support. |
| Renewal/amendment changes scope or overlaps | New linked record and evidence; preserve historical coverage; explicit effective-term review. |
| Licence evidence arrives before any outgoing email | No reliance on CRM discovery/automatic extraction: manually create company and save evidence. |
| A source mailbox is removed | Independently retained evidence must still open; imported attachment retention is unverified until exercised. |
| Support colleague sees operations, not signed prices | Separate roots/database ACLs; reviewed copies only. Check filenames/references/notifications do not leak confidential metadata. |
| Future contract value is added | Separate creator-only financial database; explicit sharing; no hidden operational column. |
| A colleague should see only one customer | A filtered view is insufficient: move to separate access-group/customer database before sharing. Separately assess CRM visibility: team-visible CRM records may expose other customers, and database separation does not restrict CRM. If CRM cannot meet the audience restriction, do not grant CRM access; verify safe references or use reviewed ID-only operational records. |
| Owner leaves / routine is disabled / date changes | Manual register/task process provides initial fallback; deterministic automated continuity needs the proposed feature and an explicit handover. |
| Same name or renamed customer | CRM identity and stable business IDs remain; relations reference rows/documents, not names. |
| A related row is deleted | Prefer lifecycle retirement over destructive deletion; inspect relation cleanup and preserve evidence. No assumption of business-level referential enforcement. |

## 8. Rollout and reviewer gate

1. Create a private four- or five-table pilot, CRM identities, and the two separate Drive roots.
2. Enter the fictional walkthrough plus representative real patterns: multiple contracts, multiple apps, perpetual licence, and renewal.
3. Verify actual picker/filter capabilities, relation cardinality, effective sharing after folder moves, relation cleanup after deletion, and evidence retention. Review metadata exposure with two internal accounts of different access, including a reader denied access to linked companies/contacts/files/emails. Do not load real secrets into the pilot.
4. Resolve access groups before onboarding all 20+ deployments. Assign a weekly register review and renewal tasks; record routine ownership/handover.
5. Implement only the gaps proved by the pilot, in the priority order above.

Reviewer must check the model against the scenarios, permissions, repository-supported UI/backend capabilities, historical correctness, complexity, and unsupported claims. A design pass does not establish runtime correctness or compliant archiving.

### Review outcome

An independent reviewer found the architecture structurally valid but runtime-unverified. The reviewer inspected relation target authorization, multi-valued relation handling, and CRM reference checks; Drive/retention claims were assessed from guidance, not exercised.

| Finding | Correction in this proposal / remaining condition |
| --- | --- |
| Company/Contact column creation is not explicit in the product Types list | Picker/column/read verification is a pilot gate; manual ID/mention fallback is labelled non-relational. |
| Relations allow several parents/endpoints | Cardinality checks are explicit process rules; no unsupported automatic constraint or count-filter claim. |
| References may leak confidential metadata | Removed restricted-original/source-email fields from shared operational tables; separate private provenance manifest; denied-target reader check required. |
| Five tables are not always minimum viable | Four-table default; fifth required for allocation attributes, with a reconciliation path if added later. |
| Coverage can appear verified under a terminated contract | Effective termination/supersession date and manual cross-table review; preserve historical dates. |
| Customer-restricted database access does not restrict CRM | Separate CRM visibility review; no CRM access unless its audience fits. |
| Folder layout is unnecessarily deep for single-file records | Per-record folders optional; ID-prefixed files suffice. |

| Scenario group | Reviewer design verdict |
| --- | --- |
| Multiple installations, separate agreement kinds, perpetual rights versus maintenance, manual intake, stable identities, separate future financials | Structurally supported. |
| Scoped support coverage, pooled allocations, renewals, restricted metadata, customer-specific access | Conditional on the documented business rules, access checks and pilot verification. |
| Mailbox removal, owner/routine handover, relation deletion | Unverified runtime behavior; evidence retention, continuity and cleanup must be exercised before relying on them. |

**Final verdict:** suitable for a private pilot, not yet a verified production workflow. No live-app tests were run. Onboarding the whole portfolio is gated on permissions/reference rendering, retention, picker/cardinality behavior, and the usage scenarios above.
