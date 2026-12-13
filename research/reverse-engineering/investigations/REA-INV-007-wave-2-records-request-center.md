# REA-INV-007 Wave 2: Official Records and Request Center (draft discovery recommendation)

**Status:** Draft. REA-INV-007 status not changed here (the register at `340fe13` says **Discovered**; the pasted Wave 1 report says **Investigating**; the founder should reconcile them). Not reviewed (Playbook §3 needs an independent Level 3 review before Reviewed).
**Prepared by / date:** Claude (Claude Code), 2026-12-12, at the founder's request (Wave 2 checkpoint).
**Builds on:** the INV-007 brief; the [Wave 1 report](REA-INV-007-wave-1-report.md) (pasted by the founder on 2026-12-12); EV-032.
**Companion drafts:** [`REA-INV-007-wave-2-commercial-model.md`](REA-INV-007-wave-2-commercial-model.md), [`REA-INV-007-wave-2-founder-decision-draft.md`](REA-INV-007-wave-2-founder-decision-draft.md).

> Nothing here is approved. It authorizes no change to Mercurius HOA, its release scope, its price, its Referral Fee rate, its deployments or its issue tracker. Records-inspection request tracking is out of HOA's first release (HOA D-024). This is an **extension candidate**, not a gap to close now (brief §2). Proposed Mercurius designs are labelled **MER**. Statements about competitors come from public pages only. Nothing about their private architecture is stated as fact.

## 1. Summary

1. **HOA `origin/main` is now `0a5daa9`.** That is three commits past the checkpoint's `f92a98b` (PR #171, which closes #149). Push CI passed at `0a5daa9` (run 49044185334). The change records the governing chapter (720 or 718) and timeshare status on the Association. It does not change any Wave 1 gap classification. It does make a chapter-specific clock buildable from a stored fact rather than an assumption (§2).
2. **Most of what a Request Center needs already exists and can be reused without changing its current callers.** That covers the clock, calendar maths, insert-only document versions with publication and redaction records, the file store (with SHA-256), the roster matcher, roster holdings dated by start and end, the governing chapter, the PDF renderer and the command and audit pattern (§3).
3. **Three surfaces can be reused only with additive changes:** the Reminder catalogue behind **Needs attention**, the records export's table registry, and the digest's name masking. Existing lines and exports keep their behaviour. The records export would gain new CSV files, which the #125 Heron Reach regression wording ("same files and rows") does not allow for. HOA's product owner would have to decide that.
4. **Access Requests must not be stretched into records requests.** Their purpose is Owner Area credentials. Their refusal reasons, 5-business-day Reminder (A1), grant flow and digest masking are built for that. A Records Request should be a sibling record that copies the Access Request intake pattern and cross-links to it.
5. **The existing weekday-only clock is the conservative reading.** HOA counts Monday to Friday with no holidays (D-136). That yields the earliest plausible due date. HOA Cloud advertises skipping holidays as well, which gives a later date. Whether holidays count is a counsel question (§6).
6. **Competitors already sell this.** HOA Cloud and Community Portal advertise records-request clocks. HOA Cloud advertises holiday-aware deadlines, withheld-item letters, a Chapter 718 checklist kept 7 years, and fees. PayHOA documents a generic request inbox with no Florida clock found. None of the three publicly shows version-pinned delivery evidence, per-item dispositions across partial responses, or representative authority (§5). Those are where a Mercurius design could differ, but the evidence is marketing-grade and nothing was tested hands-on.
7. **Provisional score: about 50 out of 100 ("defer or reassess").** This is mainly because it is a parity feature with no second-product reuse (§7). The founder may still treat it as table stakes for Florida positioning. The scorecard does not decide.

## 2. Readback and what changed

| Item | Wave 1 (`8d68805`) | Checkpoint (`f92a98b`) | Now (`0a5daa9`, read 2026-12-12) |
|---|---|---|---|
| HOA `origin/main` | `8d68805`, CI 49027063877 passed | `f92a98b`, CI 49037345727 passed | **`0a5daa9`**, push CI **49044185334 passed** |
| Commits since previous | — | PR #170: staff invite and remove (#146, D-247), Staff Console only | PR #171: governing chapter and timeshare status (#149, D-258). Migration `20270120000000_governing_chapter.sql`, `src/server/associations/governing-chapter.ts`, `parcel-count.ts`, record and Staff Console forms, tests |
| Chapter 718 status | #125 closed; #149–#156 open | Same | **#149 closed 2026-12-13 00:10 UTC (implemented)**; #150–#156 open; release timing still open (D-248) |
| Records-request gap | Deliberate omission (D-024) | Same | **Same.** No records-inspection workflow found in `origin/main` (searched `src/`, migrations and decisions) |
| Other gap classifications | Wave 1 §4 table | No change (#146 is staff housekeeping) | **No change.** #149 moves Chapter 718 from "approved design, implementation open" to "governing chapter implemented, catalog, notices, Bid Summaries and copy still open" |
| Ecosystem `main` | `340fe13` | — | `340fe13` (unchanged; working tree clean before these drafts) |

**Does the new SHA change the gap findings?** No classification changes. One finding gets stronger: the Request Center's chapter-specific clock and checklist rule can be driven by `association.governing_chapter`, which now exists, rather than by a Manager-entered flag.

**Sources read for this wave** (HOA at `0a5daa9` unless stated): both `AGENTS.md` files; HOA `docs/product/decisions.md` (Approved and Proposed/Open); `GLOSSARY.md`; `docs/legal/florida-720-sources.md` and `florida-718-sources.md`; `docs/product/chapter-718-proposal.md`; issues #27, #125 and #149–#156 (titles, states, #27 body); code under `src/server/clock`, `src/server/owner-area`, `src/server/reminders`, `src/server/records-export`, `src/server/retention`, `src/server/associations`, `src/lib`, and the related migrations. Florida Senate 2026 statutes §718.111 and §720.303 were read directly on 2026-12-12.

**A gap in HOA's own legal notes.** `florida-718-sources.md` covers § 718.111(12)(a)–(c) retention and restricted records only. It does not quote § 718.111(12)(b)'s inspection timing, § 718.111(12)(c)1.a–b (10 working days, presumption, renters' limited rights, directing to the website, the checklist), or § 718.111(13)'s 5-business-day financial-report delivery. Any HOA discovery would need those added by HOA's own change. This research quotes them from the statute (S1).

## 3. What can be reused without changing current callers

The test is whether the piece works for a Records Request **as is**, so that every existing caller keeps its behaviour and tests.

| Piece (HOA `0a5daa9`) | What it does today | Reuse for a Records Request | Callers unchanged? |
|---|---|---|---|
| `src/server/clock/clock.ts` (`Clock`, `systemClock`, `FakeClock`) | One source of "now"; faked in tests and the seed (D-131) | Same "now" for due dates and overdue | **Yes** |
| `src/server/clock/calendar.ts`: `addDays`, `localInstant`, `localDate` | Calendar maths in the Association's time zone | Receipt date to instant; due date to calendar date | **Yes** |
| `calendar.ts`: `isBusinessDay`, `addBusinessDays` | Monday to Friday, **no holidays** (D-131, D-136); starting on a weekend, the first business day counts as one (D-215) | 10-business-day (720) and 10-working-day (718) due date on the conservative reading | **Yes**, if used as is. A holiday-aware count must be a **new** function beside it. Changing these would move A1 due dates (`reminders.ts` `accessRequestDueOn`) and the Access Request "waiting" count |
| `src/server/owner-area/access-requests.ts` `businessDaysSince` (exported) | Business days a request has waited | "Waiting n business days" on the Records Request page | **Yes** |
| `src/lib/calendar-date.ts` `addCalendarYears` | Date maths without time zone | 7-year checklist retention date | **Yes** |
| `association_document_version` + `association_document_publication` + `association_document_removal` (insert-only, D-122) | Each version keeps `posted_file_id`, optional `original_file_id`, publisher, typed authorising director, `redaction_confirmed[]` | A response item points at the **exact posted version** delivered or linked. Replacing the document later creates a new version and never alters what the response pinned | **Yes**: read-only foreign keys |
| `stored_file` (with `sha256`) and the file-store module (no delete; quarantine; 50 MB) | Every kept file | The original written request, authorization letters, delivered copies and delivery proof (certified-mail receipt, e-mail PDF) | **Yes** |
| `src/server/owner-area/access-request-matching.ts` `suggestPeople` (pure, generic over `MatchablePerson`) | Suggests Roster people for an Access Request | Suggests which Parcel Owner a letter is from | **Yes** |
| `roster_holding` (`started_at`, `ended_at`), `roster_representative` (`basis`, `ended_at`) | Who held which Parcel, as recorded | Ownership **as recorded** at the receipt date (owner-turnover test). This is the date of recording in the app, not the deed date | **Yes**: new query, same tables |
| `src/server/associations/governing-chapter.ts` (new in `0a5daa9`) | `GoverningChapter` "720" or "718" | Picks clock wording, checklist duty and redaction list | **Yes** |
| `src/server/pdf/renderer.ts` `PdfRenderer`; tagged-PDF path used by printable Notices and Board Packets (D-129, D-158) | Renders React components to frozen PDFs | The Chapter 718 checklist and a response letter as frozen, accessible PDFs | **Yes** |
| Command definition and audit (`defineCommand`; audit in the same transaction, D-122) | Every change audited | Every Records Request change audited | **Yes** |
| Tenancy and RLS (`current_association_id()` policies; Staff Console role has no Association-table access, D-121) | Workspace-only data | Records Requests stay invisible to Mercurius Staff, like Reminders (D-138) | **Yes**: new tables follow the same policy |
| `redaction-checklist.tsx` | Chapter 720 (5)(g) list only today | Confirmation on each delivered copy | **Yes for Chapter 720.** Chapter 718 needs #151's condominium list (open) |

**Reusable only with additive changes** (existing behaviour kept, but a file must change):

| Surface | Why it must change | Effect on current callers |
|---|---|---|
| **Needs attention** and Reminders (`src/server/reminders/reminders.ts`, `queries.ts`, `digest.ts`) | `ReminderCode` and `ReminderRecordKind` are closed unions. The snapshot query is assembled per record kind. The digest masks names for `access_request` only (D-223). A Records Request line (say "R1") needs entries in all three, plus `recordHref` | The list screen, header count, switcher overdue count and digest consume generic `Reminder` objects, so they need no change. Existing lines are untouched. The new line is statutory, so D-135 forbids "No action needed" on it |
| Records export (`src/server/records-export/tables.ts`) | A test holds `EXPORTED_TABLES` plus `NOT_EXPORTED` to the database, so a new table must be listed | The export of every Association gains new (possibly empty) CSVs. That conflicts with the #125 Heron Reach check wording ("a records export with the same files and rows"). **Owner decision** (§6) |
| E-mail delivery evidence | `email_message` and `email_delivery` are **not exported** (D-227). If the app e-mailed records, the proof would be missing from the export | Delivery must be its own exported record, not the mail log |

**Do not reuse** the Access Request record itself: its table, refusal enum, grant flow, A1 Reminder or the "Access Request" name. Its purpose is credentials for the Owner Area (§ 720.303(4)(b)3; § 718.111(12)(g)1.c; D-057, D-058). A records requester may also need a login. The Records Request should then link to an Access Request rather than become one.

**Do not reuse** **Publish** (D-010, D-088) for delivery. Delivering a record to one requester is not publishing it to the Owner Area. It needs its own confirmation step, even though it reuses the redaction list.

## 4. Walk-through (MER): a written request received outside the app

Synthetic case data only. Run once per chapter, with the same three items.

- **Chapter 720:** Heron Reach HOA (demo seed: 120 Parcels, Lee County, US Eastern).
- **Chapter 718:** Mangrove Point Condominium Association (written scenario in `chapter-718-proposal.md`: 48 Units, Collier County, no timeshare units).

**The letter.** A Parcel Owner (Unit Owner) hand-delivers a signed letter to a director's home on **Wednesday 2026-12-23**. The director forwards a scan to the Manager on **Monday 2026-12-28**. It asks to inspect or receive copies of three items.

| # | Item asked for | Where it is | Expected disposition |
|---|---|---|---|
| 1 | The current adopted annual budget | **Already posted** in the Owner Area (720 (4)(b)1; 718 (g)2.h) | "Available on the website": pin the posted version |
| 2 | Approved minutes of 2024 Board Meetings | **Off-portal.** HOA keeps no general records store (D-091). Condo item e posts only the last 12 months | "Provided": a copy is delivered, or an inspection appointment is offered |
| 3 | The association attorney's 2026 letter on the pool-deck dispute | Held by the Management Firm | "Withheld": attorney-client privilege (720 (5)(g); 718 (c)5.a) |

### Step by step

| Step | What the Manager does (MER) | What the app records (MER) | Built on | Chapter difference |
|---|---|---|---|---|
| 1. Receipt | Opens **Record a Records Request** and attaches the scan as the original | Channel (hand delivery, mail, certified mail, e-mail, other); **received by the Board or its designee on** 2026-12-23, plus who received it; **recorded on** 2026-12-28; certified-mail flag and return-receipt file if any | Access Request intake pattern (D-057); file store | 720: certified mail with return receipt bears on the presumption ((5)(b)). 718: no certified-mail qualifier ((c)1.a) |
| 2. Original requester | Types the requester exactly as the letter gives them | Immutable "requester as written" (name, address, contact). Roster suggestion by `suggestPeople`, checked against `roster_holding` **as recorded on the receipt date** | `suggestPeople`; `roster_holding` | Same |
| 3. Authority | Chooses the requester's capacity: Parcel/Unit Owner; owner's representative (attach the written authorization); renter (718 only); other | Capacity, authorization file, and the Manager's match decision. "Not matched" never stops the clock | New | 718: renters may inspect only the declaration, bylaws, rules and § 553.899 / § 718.301(4)(p) inspection reports ((c)1.a). 720: representative rights need counsel (C4) |
| 4. Clock | Nothing. The app shows the due date | Due date from `governing_chapter` + receipt date. **Conservative** weekday count: **2027-01-06**. Minimum-damages start shown for information: **2027-01-07** (11th day). If the Manager's logging date were used, the due date would wrongly read 2027-01-11 | `addBusinessDays`, `localInstant`, `governing-chapter.ts` | 720: 10 business days after receipt by the Board or designee ((5)(a)). 718: 10 working days after receipt of a written request by the Board or designee ((b), (c)1.a) |
| 5. Item list | Splits the letter into items 1–3 | One row per item, so dispositions are made item by item | New | Same |
| 6. Item 1 (posted) | Picks the posted budget | Disposition "Available on the website", pinned to `association_document_version` id + publication time + file SHA-256. A warning if the requester has **no Owner Area login**, with a link to start an Access Request | Document versions; publications | 718 expressly allows directing authorized requesters to the website ((c)1.a). 720 allows making records available "electronically via the Internet" ((5)(a)). Whether a link satisfies either for a requester without a login is C6 |
| 7. Item 2 (off-portal) | Uploads the 2024 minutes as the delivered copy, or records an inspection appointment (date, place within 45 miles or the county) | Delivered file frozen with SHA-256, plus the chapter's redaction confirmation, recorded per file. The Workspace original is never altered | File store; redaction list | Inspection location: 720 (5)(a) and 718 (b) (the 718 distance rule does not apply to timeshare condominiums). Portable-device copying is allowed free in both |
| 8. Item 3 (withheld) | Marks it withheld and picks the statutory basis | Disposition "Withheld" + basis code from the chapter's restricted list + optional note. Other options: "Unavailable" (reason + recovery note; 718 (b) imposes a good-faith duty to recover lost records) and "Outside renter's rights" | Redaction list items as basis codes | 720 (5)(g) list; 718 (c)5.a–h list |
| 9. Response and delivery | Sends or hands over the response outside the app (MER first slice), then records it | A **Response** (one or more per request): date, method (e-mail, mail, hand, inspection, website link), recipient, files with SHA-256, proof upload, who recorded it. Its own exported table, not the mail log | File store; new table | Same |
| 10. Chapter 718 checklist | Clicks **Produce checklist** with the response | Frozen PDF listing every item "made available" and every official record "not made available", produced **with** that response and kept at least **7 years** (until `addCalendarYears(+7)`; nothing is deleted anyway, D-089) | PDF renderer; `addCalendarYears` | **718 only** ((c)1.b). Delivering it creates a rebuttable presumption of compliance. Chapter 720 has no checklist rule. A 720 association could use the same summary as a product choice |
| 11. Close | Closes the request | Closable only when every item has a final disposition. The **Needs attention** line clears | Reminder catalogue (additive) | Same |
| 12. Later change | (Months later the budget is replaced) | The response still shows the version it pinned. The request page notes "a newer version has been posted since" | Insert-only versions | Same |

**What the requester sees** (MER first slice): whatever the Manager sends outside the app, plus the 718 checklist PDF. No owner-facing status page is proposed in the first slice (owner intake and status are later candidates; §8).

### Tests the design must pass (MER acceptance ideas, not a specification)

| Test | Setup | Expected |
|---|---|---|
| **Owner turnover (seller)** | Requester owned the Parcel on 2026-12-23. The sale is recorded on 2026-12-30, before the response | The requester stays the original requester. The clock is unchanged. The app shows "no longer on the Roster since 2026-12-30" and does not move the request to the buyer. Whether the duty continues is C5 |
| **Owner turnover (buyer not yet on the Roster)** | A new owner's letter arrives before the Roster update | Matching can be held, as an Access Request is held (D-058 pattern). **The clock still runs from receipt**; holding never pauses it |
| **Holiday** | Received Wed 2026-12-23, with Christmas Day and New Year's Day falling on weekdays | Due **2027-01-06** on the conservative count. Any "holidays excluded" date (2027-01-08; 2027-01-11 if Christmas Eve is also observed) is shown only once counsel approves a calendar (C1). Regression: Heron Reach A1 due dates and Access Request waiting counts unchanged |
| **Weekend receipt** | Received Saturday | Day 1 is Monday (D-215 rule), unless counsel says otherwise (C2) |
| **Recorded late** | Received 2026-12-23, recorded 2026-12-28 | The due date comes from receipt, not recording. The Manager is warned if the recorded date is more than one business day after receipt |
| **Partial response** | Items 1 and 3 answered on day 6; item 2 delivered on day 12 | The request is "Partly answered" and goes **Overdue** after day 10 for item 2 only. Each response has its own delivery record and, for 718, its own checklist listing item 2 as "not made available" at that time. Whether a supplemental checklist is required or cures anything is C7 |
| **Incorrect access: renter (718)** | A renter asks for items 1–3 | Items outside (c)1.a renter rights are flagged "Outside renter's rights" before any delivery |
| **Incorrect access: never-publishable record attached** | The Manager attaches the Roster CSV or an Access Request as a delivered copy | Refused for the D-092 never-published kinds, or stopped by a mandatory redaction confirmation (owner decision O6) |
| **Incorrect access: link to a requester with no login** | Item 1 is answered "Available on the website" | A warning plus a prompt to record an Access Request. Disposition still allowed (C6) |
| **Incorrect access: wrong Association** | A Manager with two Associations records the letter on the wrong one | Void with a reason (never deleted). Re-record on the right Association keeping the original receipt date. The audit links both |
| **Incorrect access: Mercurius Staff** | Staff Console role queries Records Request tables | Denied (pgTAP), as for Reminders (D-121, D-138) |
| **Version changed after response** | The budget is replaced after the response | The response pins the old version id and SHA-256 and shows that a newer version exists |
| **718 financial report** | A condo letter asks for "the most recent financial report" | Flagged as a separate 5-business-day delivery duty (due **2026-12-30** for this receipt date) with an officer or director affidavit (§ 718.111(13)). Whether it is part of the same request or separate is C9 |
| **Chapter boundary** | Run the same letter at 99/100 Parcels (720) and 24/25 Units (718) | The records duty and clock are identical either side of the website thresholds: inspection rights do not depend on the website duty (720 (5); 718 (12)(b)–(c)). Only the website-availability disposition depends on what is posted |
| **Export** | Run the full records export | Requests, items, responses, checklists and delivery files are all present with SHA-256 in the index |

## 5. Comparison with HOA Cloud, Community Portal and PayHOA

Evidence grades follow Playbook §5.1 and §5.3. Every source was read on **2026-12-12** (public pages only; no account, trial or demo used). Sources are listed in §9.

| Step | Mercurius HOA today (`0a5daa9`) | Proposed (MER) | HOA Cloud | Community Portal | PayHOA |
|---|---|---|---|---|---|
| Records-request tracking exists | **Deliberate omission** (D-024) | Sibling record, Workspace only | Advertised "in every plan" (MKT, Low; S3) | "Records-request workflow (10-working-day tracking)" on both plans (DOC price-page entitlement, Medium; S6) | Generic Requests module (DOC, Medium; S8). Florida records clock **NF** |
| Request received outside the app | Access Requests only: paper and e-mail with original (D-057) | Channel, receipt vs recording date, original file, certified flag | "Enter the date received" (MKT, Low; S3). Owner portal intake is in the resident portal, which the pricing page puts in Cloud Plus/Suite: plan scope unclear (S3, S4) | **NF** | Manager can "enter a request yourself… sent by email, on paper or by phone" (DOC, Medium; S9). A separate received-date field: **NF** (INF: entry time stands in unless a custom field is added) |
| Requester identity and authority | Roster matching for access only | As written + Roster as at receipt + capacity + authorization file | **NF** | **NF** | Linked to a unit; all unit owners see it on visible forms (DOC; S9). Representative: **NF** |
| Chapter-specific clock | Weekday count exists (D-136) but is unused for this | 720: 10 business days; 718: 10 working days; conservative | "10 working days for condos, 10 business days for HOAs… skipping weekends and holidays" (MKT, Low; S3) | "10-working-day tracking" (DOC entitlement, Medium). HOA-specific clock **NF** (S5, S6) | **NF** |
| Item-level dispositions | — | Per item: website / provided / inspection / withheld (basis) / unavailable / outside renter rights | "Flags records owners are not entitled to see"; "response letter that states the basis for anything withheld" (MKT, Low; S3) | **NF** | Statuses and approvals per request, not per item (DOC; S8). A customer reported difficulty deciding parts of one compound submission (CUS, Low; Wave 1 C17) |
| Approved file versions | Insert-only versions with publication and redaction records (D-087, D-088, D-122) | Pin version id + SHA-256; freeze delivered copies | "Records on file" checklist (MKT; S4). Version pinning **NF** | Compliance snapshot (dated PDF of what is posted; MKT, Low; S5). Version pinning **NF** | "Save request uploads to Documents" (DOC title only; S8). Version pinning **NF** |
| Documented delivery | — | Response record: method, date, recipient, files + hashes, proof | "Delivery record and fees" (MKT, Low; S3) | **NF** | Replies, internal notes and status; export requests (DOC titles; S8). Delivery proof **NF** |
| Chapter 718 checklist and 7-year retention | — | Frozen checklist PDF per response, kept ≥ 7 years | "Builds the inspection checklist for each logged condo request and keeps it with the request for 7 years" (MKT, Low; S7, page reviewed 2026-12-02) | Explains the checklist in law copy; product generation **NF** (INF only; S5) | **NF** |
| Partial response, reopen, correction | — | Multiple responses; closable only when every item is final; void and re-record | **NF** | **NF** | Statuses are configurable (DOC; S8). Partial **NF** |
| Copy costs | — | Optional field (O-list) | Tracked "under each chapter's rules" (MKT, Low; S3). Its Chapter 720 citation was not verified | **NF** | **NF** |
| Portfolio view of open requests | Switcher shows overdue count only (D-134); no multi-Association view (D-024) | Not in first slice | "One dashboard across your whole portfolio" (Enterprise); free dashboard under 10 associations (MKT/DOC price page; S4) | Portfolio view lists "open records requests" (MKT, Low; S5b) | One login across communities; search across communities (DOC price page; S2) |
| Mercurius Staff boundary | Staff never see Association tables (D-121) | Same | n/a | n/a | n/a |

**Reading the comparison.** Florida-specific records-request tracking is a **parity gap** for a Florida compliance positioning. Two newer vendors lead with it. PayHOA covers it only as a generic inbox. Where the Mercurius design could **differ**: per-item dispositions that survive partial responses; version-pinned, hashed delivery evidence in the Association's own export; representative and renter authority; and the separation of receipt date from logging date. None of the three public sources shows those, but **NF is not proof of absence** (Playbook §5.1).

**Public-workflow limits.**

- Feature pages and price pages show what is sold, not what works. No end-to-end run was observed: no login, trial or interactive demo was used (Playbook §5.4). HOA Cloud's public demo with sample data was not opened. Doing so needs the founder's authorization for that specific demo, per the checkpoint.
- HOA Cloud's "included in every plan" for records requests conflicts with its owner-intake description, which relies on the resident portal (Cloud Plus and Suite).
- Community Portal's pricing page shows both "50 founding spots left" and "all 50 founding spots are claimed". Its pages carry `noindex`. It says it is "onboarding our first associations". HOA Cloud offers a founding program for its first 10 associations. Maturity and survival are unknown.
- PayHOA's Gable AI terms differ between its pricing page (free 3 months, then charged) and its billing help article ("free while in beta").
- Screenshots described as "real product" were not opened or inspected, so they count as MKT here.

## 6. What needs counsel or an owner decision

### Florida counsel (proposed questions; HOA would number them L-45 onward in its own notes, by its own change)

| # | Question | Why it matters to the design |
|---|---|---|
| C1 | Do "business days" (§ 720.303(5)) and "working days" (§ 718.111(12)(b)–(c)) exclude legal holidays, and which calendar applies (state, federal, the Association's or the Management Firm's)? | Whether to show only the conservative weekday date (current D-136) or a second date |
| C2 | What counts as "receipt by the board or its designee": a director at home, the Management Firm's office, a Manager's e-mail inbox, a weekend or after-hours delivery? Is the Manager the designee by default? | Which date starts the clock |
| C3 | In Chapter 720, the presumption needs certified mail with return receipt ((5)(b)). Confirm the 10-business-day duty in (5)(a) applies to every written request regardless | Product copy must not imply ordinary mail has no deadline |
| C4 | What written authorization makes someone a member's representative under Chapter 720 (the text mentions an "authorized representative") and Chapter 718 ("any person authorized by an association member as a representative")? Can an attorney's own letter suffice? | Authority field and evidence |
| C5 | If the requester stops owning the Parcel before fulfillment, does the duty continue? | Owner-turnover behaviour |
| C6 | Does directing to the posted copy satisfy § 718.111(12)(c)1.a for a requester without an Owner Area login, or a representative? Does § 720.303(5)(a) "electronically via the Internet" let a Chapter 720 association do the same? | The "Available on the website" disposition |
| C7 | With partial responses, must a Chapter 718 checklist accompany each response? Does a late supplemental response matter for the presumption? What does "provide the records" mean for inspection versus copies? | Partial-response model |
| C8 | How specific must the checklist be ("all 2024 minutes" or each document)? Must withheld items state their legal basis? | Checklist content |
| C9 | Is a condominium request for the financial report governed by § 718.111(13)'s 5-business-day delivery and affidavit instead of, or as well as, the inspection rule? | Separate clock |
| C10 | What copy charges are lawful under each chapter ("reasonable expense"; any per-page figure)? | Whether to track fees at all |
| C11 | How should a Chapter 718 association verify renter status, and what may it ask for? | Renter path |
| C12 | Does operating the request log or sending records from a Mercurius address make Mercurius the Association's "agent" (compare L-9), with any exposure? | Whether the app may send records itself |
| C13 | Are the written request, the response and the delivery evidence Official Records, and for how long? Does L-7 (in-state storage) reach them? | Retention and hosting |

### Owner decisions (HOA product owner and founder)

| # | Decision | Default until decided |
|---|---|---|
| O1 | Whether records-request tracking enters HOA scope after the first release: a new HOA decision amending D-024, and its timing against the Chapter 718 issues (#150–#156) and DEC-ME-016 (HOA engineering time goes to a Tool after the demo build) | Out of scope (D-024) |
| O2 | Whether to promote the opportunity (DEC-ME-117 entry) | Not promoted |
| O3 | Clock policy: conservative weekday count only, or a holiday calendar once C1 is answered | Conservative (D-136) |
| O4 | Owner-facing intake (Owner Area form) and status in the first slice | Out; the Manager records written requests |
| O5 | Whether the app e-mails records to requesters (a new e-mail type) or the Manager delivers outside the app and records proof | Outside the app |
| O6 | Whether delivering a copy needs a typed authorising director (as Publish does, D-010), and whether never-publishable kinds (D-092) are refused outright | Typed director optional; never-publishable kinds refused |
| O7 | Whether new CSVs in the records export are acceptable, and whether #125's Heron Reach regression wording is updated | Must be decided before any build |
| O8 | Mercurius Staff never see requests or counts | Never |
| O9 | Commercial: included in the Association price or a priced module (founder; DEC-ME-119, DEC-ME-107) | No decision |
| O10 | Glossary: a new term (proposed **Records Request**) for HOA `GLOSSARY.md`, distinct from **Access Request** | HOA's call |

## 7. Provisional opportunity score (Playbook §8; not a REA-OPP record yet)

| Criterion | Weight | Rating | Weighted | Basis | Provisional? |
|---|---|---|---|---|---|
| Customer value | 25% | 3 | 15 | Statutory duty with damages (S1, S2); no Lee County CUS evidence of frequency or pain yet | **Yes** |
| Strategic alignment | 20% | 3 | 12 | Serves the HOA segment (DEC-ME-111 rank 3, DEC-ME-054); does not feed Marketplace | No |
| Revenue potential | 15% | 2 | 6 | Supports the price story; no separate revenue path evidenced | **Yes** |
| Differentiation | 15% | 2 | 6 | Two competitors already advertise it (S3, S5, S6); possible edge in evidence quality only | No |
| Cross-product reusability | 15% | 1 | 3 | No second product with a validated need (DEC-ME-101) | No |
| Feasibility | 10% | 4 | 8 | Repository-aware check at `0a5daa9` (§3): mostly reuse; additive changes in three places; depends on #151 for the condo redaction list | No |
| **Total** | | | **50 / 100** | "Defer or reassess" band; provisional ratings block "priority candidate" | |

The score ranks it; it decides nothing. The scorecard does not reward parity features. Whether a Florida compliance product can be sold without this one is a positioning judgement for the founder, and §8 of the decision draft proposes testing that with CAMs before any promotion.

## 8. Recommendation (draft, for the founder)

1. **Do not promote yet.** Test frequency, pain and buying relevance with the 3–5 CAM firms in the approved demo motion (DEC-ME-054), using a static walk-through of §4 and synthetic data (decision draft §1).
2. **If the evidence clears the bar**, promote a narrow first discovery slice to `mercurius-hoa`: "Manager records a written request received outside the app and closes it with documented dispositions" (decision draft §2). Exclude owner intake, e-mail sending, fees, holiday calendars and any portfolio view.
3. **Before any HOA work**, the HOA owner adds § 718.111(12)(b)–(c)1 and (13) to `florida-718-sources.md` and files C1–C13 for counsel, by HOA's own process.
4. **Keep everything else as it is:** first-release scope (D-023, D-024), Chapter 718 sequencing (D-248), DEC-ME-016 engineering allocation, prices (HYP-003, proposed HYP-015) and both issue trackers.

## 9. Evidence (this wave)

All read on 2026-12-12. Wave 1 sources (L01–L08, M01–M05, C01–C17, R01–R11) are not repeated here.

| # | Source | Publisher | Published / updated | Class | What it shows | Confidence | Limitations |
|---|---|---|---|---|---|---|---|
| S1 | <https://www.flsenate.gov/Laws/Statutes/2026/718.111> | Florida Senate | 2026 Florida Statutes | DOC | (12)(b) 45 miles / county, 10 working days after receipt by the Board or designee, timeshare exception; (c)1.a member and authorized representative, renters' limited rights, 10-working-day presumption, $50/day from the 11th working day, directing to website; (c)1.b checklist, 7-year retention, presumption of compliance; (13) 5-business-day financial-report delivery with affidavit | High | Statute text; application needs counsel |
| S2 | <https://www.flsenate.gov/Laws/Statutes/2026/720.303> | Florida Senate | 2026 Florida Statutes | DOC | (5)(a) 10 business days after receipt by the Board or designee, 45 miles / county, Internet or on-screen alternatives, portable devices; (5)(b) certified-mail presumption; (5)(c) damages from the 11th business day | High | As S1 |
| S3 | <https://hoacloud.app/features/records-access-compliance> | HOA Cloud | Not shown | MKT | Request log, date received, weekend and holiday skipping, restricted-record flags, withheld-basis letter, delivery record and fees, owner portal intake | Low | Marketing; plan scope unclear |
| S4 | <https://hoacloud.app/pricing>; <https://hoacloud.app/features/official-records> | HOA Cloud | Not shown | DOC (price page), MKT (features) | Plans, records-request clocks in Compliance Shield, Enterprise terms, onboarding and migration terms, founding program | Medium (prices), Low (features) | Single source |
| S5 | <https://communityportal.co/> | Community Portal | Not shown | MKT | Records-request tracking claims, Chapter 718 website-direct explanation, snapshot and reviewer links, founding offer | Low | `noindex`; contradictory founding copy |
| S5b | <https://communityportal.co/for-property-managers/> | Community Portal | Not shown | MKT | Portfolio view with open records requests; per-association pricing; volume pricing on review | Low | No volume figures |
| S6 | <https://communityportal.co/pricing/> | Community Portal | Not shown | DOC | $59 / $139 per month; annual = 2 months free; entitlement table | Medium | Single source |
| S7 | <https://hoacloud.app/florida-hoa-laws/answers/condo-records-request-checklist> | HOA Cloud | Reviewed 2026-12-02 | MKT (product claim), DOC-like legal summary | Product builds and keeps the condo checklist 7 years | Low | Vendor's own law page |
| S8 | <https://intercom.help/payhoa/en/articles/18450917-requests-overview> | PayHOA | "Updated over a week ago" | DOC | Request forms, statuses, approvals, notes, permissions, export, Gable | Medium | Generic; no Florida handling found |
| S9 | <https://intercom.help/payhoa/en/articles/18450928> | PayHOA | "Updated over a month ago" | DOC | Manager enters requests received by e-mail, paper or phone; unit linkage and visibility | Medium | No received-date field described |
| S10 | HOA `origin/main` @ `0a5daa9`; CI run 49044185334; issues #27, #125, #149–#156 | Mercurius HOA | 2026-12-12 / 13 UTC | Internal / code | §2–§3 | High | Source read, not executed |

## 10. Review notes

| Date | Reviewer | Check | Result |
|---|---|---|---|
| 2026-12-12 | Claude (self-check; not the §3 independent review) | Evidence labels and dates | Every competitor claim labelled and dated; NF used, never read as absence |
| 2026-12-12 | Claude | No private-architecture claim stated as fact | None made; PayHOA received-date point marked INF |
| 2026-12-12 | Claude | No personal data, client financials or credentials | None; walk-through uses synthetic and demo data |
| 2026-12-12 | Claude | Wave 1 spot-check against statute | Wave 1's Chapter 718 clock ("10 working days from receipt by the board or designee") matches (12)(b). The (c)1.a presumption sentence says "after receipt of a written request" without "board or designee"; no conflict. Wave 1's checklist and 7-year retention match (c)1.b |
| 2026-12-12 | Claude | Freshness | All outside sources read 2026-12-12; HOA read at `0a5daa9` the same day |
| — | Codex or founder | Independent Level 3 review | **Pending** |
