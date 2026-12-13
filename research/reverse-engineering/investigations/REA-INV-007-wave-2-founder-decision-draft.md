# REA-INV-007 Wave 2: Draft founder decision and first discovery slice

**Status:** **Proposed. Not approved.** Drafted by Claude on 2026-12-12 for the founder. Nothing here takes effect until the founder approves it in words that can be quoted in `registers/decisions.md` with a date (AGENTS.md; DEC-ME-107).
**Reads with:** [`REA-INV-007-wave-2-records-request-center.md`](REA-INV-007-wave-2-records-request-center.md) (the "report") and [`REA-INV-007-wave-2-commercial-model.md`](REA-INV-007-wave-2-commercial-model.md) (the "model").

## 1. Draft decision: what to test with CAMs

**Proposed DEC-ME-120 (draft text):**

> Within the approved HOA demo motion (3–5 small Lee County CAM firms; nothing of value goes to the CAM; DEC-ME-014, DEC-ME-054), the founder will test four questions in the same conversations, using synthetic data only and a static walk-through. Interactive competitor demos are not part of it. The questions: (1) how often written records requests arrive, how they are handled today and what goes wrong; (2) whether the Request Center walk-through (report §4) is worth switching for or only expected; (3) who chooses and who pays for association software, and how a CAM firm with several associations buys; (4) what associations pay today and how they react to price ranges presented as research, not an offer. The test authorizes no price, offer, discount, pilot, product change or outside written material that names a price. Results go to the private KPI spreadsheet (DEC-ME-030) and a dated REA-INV-007 Wave 3 note. They decide whether the founder considers promoting the Request Center (DEC-ME-117) and whether HYP-003 / HYP-015 move.

### What each test asks and what would count

| Test | Ask (no forms, no recordings without consent, no client personal data kept) | Evidence that supports going on | Evidence that argues against |
|---|---|---|---|
| T1: Frequency and pain | In the last 12 months: how many written records requests per association; how they arrived; the last one, start to finish; the deadline method; any dispute, damages claim or complaint to the Division | At least 2 of 3–5 firms report a request a quarter or more per association, **or** report a dispute or near miss in the last 2 years | Requests are rare (about one a year) and handled in under an hour by e-mail |
| T2: Walk-through reaction | Show report §4 on paper or screen. Which steps they already do, which they would drop, what is missing | Unprompted interest in at least two of: per-item dispositions, receipt-vs-logging date, delivery proof, condo checklist | "Our accounting/portal system already does this," named and confirmed |
| T3: Who buys | Who picks the software (Board, CAM, firm owner)? Who pays? Do firms buy per association or per portfolio? Contract timing? | The Board pays per association and the CAM recommends (consistent with HOA D-031) | Firms buy one portfolio licence and bill it back. That would raise D-031 / L-11 questions before any offer |
| T4: Price reaction (research only) | Current annual spend on portal/website/compliance tools per association; then "would a range of about $1,500 to $1,800 a year per association be in or out of range for the compliance + bid workflow you just saw?" Say plainly that this is not an offer | At least half place $1,500–$1,800 a year inside budget for a 75–150-parcel HOA | Consistent anchoring on $600–$1,000 (Community Portal, PayHOA) or "only with payments/accounting" |

**Founder choices inside the draft** (pick one each):

- **A. Price wording.** (i) Say the range ($1,500–$1,800 a year) as research only, *recommended*; (ii) say the exact anchors $129 and $149 a month; (iii) ask current spend only and name no figure. Option (ii) gives cleaner data but sounds more like a quote. All three stay unapproved prices (HYP-003, HYP-015).
- **B. Request Center in the demo.** (i) Show the walk-through as "being explored", *recommended*; (ii) leave it out and only ask T1. Showing an unbuilt feature must never be described as available (D-024).
- **C. Condo.** Include at least one firm that manages a Chapter 718 association of 25+ units? *Recommended yes*: the 48-unit case is where the hypotheses compare worst (model §4).

**Explicitly not authorized by this draft:** any written proposal or one-pager naming a price; a live pilot; any HOA issue, branch or code; a holiday calendar; a change to D-024 or #27; free or discounted service; anything of value to a CAM; contacting competitors or using their demos or trials.

## 2. First product discovery slice (outline, only if promoted)

Only after the T1–T3 evidence and a founder promotion record (DEC-ME-117). The product repository then receives **one product-level issue** with no pricing, scores or competitor analysis (AGENTS.md; brief §2).

**Working name:** "Manager records and closes a written records request" (Workspace only).

**Problem (product terms):** A Manager receives a written request to inspect or copy Official Records outside the app. The Manager needs to know the deadline and answer each item. Later the Manager must show what was provided, withheld or not available, which version was sent, how and when, and (for Chapter 718) the checklist.

**In the slice:**

1. Record a request: channel, received-by-Board-or-designee date, recorded date, original file, requester as written, Roster suggestion, capacity and authorization file.
2. Due date from the governing chapter on the conservative weekday count (existing `addBusinessDays`, unchanged).
3. Items with dispositions: on the website (pinned version), provided (frozen copy + redaction confirmation), inspection offered, withheld (statutory basis), unavailable (reason), outside renter rights (718).
4. One or more Responses with delivery evidence, recorded manually.
5. Chapter 718 checklist PDF per Response; kept with the request.
6. A **Needs attention** line for an open request (new catalogue code; statutory, so it cannot be dismissed).
7. New tables registered in the records export; never visible to Mercurius Staff.

**Out of the slice:** owner-facing request form or status; e-mailing records from the app; copy-cost tracking; a holiday calendar; a portfolio view; any change to Access Requests or A1; integration with accounting or document systems outside HOA; AI drafting of responses.

**Discovery questions the slice must answer before build:** counsel C1–C9 and C12–C13 (report §6); owner decisions O1, O3, O5–O8 and O10; whether Chapter 718's condo redaction list (#151) must land first; Heron Reach regression wording (#125) for the export.

**Acceptance ideas:** report §4 test table (owner turnover, holiday, weekend, recorded late, partial response, the five incorrect-access cases, version changed, financial-report flag, chapter boundaries, export).

**Size:** unknown until the HOA owner reviews it. The reuse table (report §3) suggests mostly new tables and screens over existing modules. There is no estimate here, and none should be read into the score.

## 3. Proposed register entries (draft text for the founder; not entered)

These follow the existing formats. They are written here, not in the registers, because the checkpoint asked for private drafts. Entering them is a separate step.

**HYP-015 (proposed).**
> An HOA price anchor of $149 a month per Association, as an alternative to HYP-003's $129, for testing with CAMs. **Unapproved.** Source: Wave 2 checkpoint, 2026-12-12. Tested under proposed DEC-ME-120 T4; changes nothing in HYP-003, OQ-002 or HOA D-031/D-032.

**Evidence (proposed EV-039 to EV-044; next free number at `340fe13` is EV-039).**

| Proposed ID | Claim | Location | Checked |
|---|---|---|---|
| EV-039 | HOA `origin/main` is `0a5daa9` (PR #171, #149 closed); push CI run 49044185334 passed; records-request tracking still out of scope (D-024) | HOA repository, GitHub Actions | 2026-12-12 |
| EV-040 | Statutory records-inspection timing, Chapter 718 checklist and 7-year retention, representative and renter rights, 718.111(13) 5 business days | flsenate.gov 2026 §§ 718.111, 720.303 | 2026-12-12 |
| EV-041 | HOA Cloud advertises records-request clocks with holiday skipping, withheld-basis letters, condo checklist kept 7 years; prices as in model §3 | hoacloud.app features, pricing and checklist pages | 2026-12-12 |
| EV-042 | Community Portal advertises 10-working-day records-request tracking on $59/$139 plans; portfolio pricing undisclosed; `noindex`; contradictory founding copy | communityportal.co home, pricing, for-property-managers | 2026-12-12 |
| EV-043 | PayHOA documents a generic Requests module, manager entry of paper and e-mail requests; no Florida records clock found; unit-band and management-company prices | payhoa.com pricing; intercom.help/payhoa articles | 2026-12-12 |
| EV-044 | HOA's `florida-718-sources.md` does not cover § 718.111(12)(b), (12)(c)1 or (13) | HOA `docs/legal/florida-718-sources.md` @ `0a5daa9` | 2026-12-12 |

**Open questions (proposed OQ-042 to OQ-045; next free number is OQ-042).**

| Proposed ID | Question | Owner |
|---|---|---|
| OQ-042 | Should records-request tracking be an HOA extension after the first release (amending D-024), and when relative to Chapter 718 and DEC-ME-016? | Founder, then HOA owner |
| OQ-043 | May the founder name price figures or ranges in CAM research conversations, and in what wording (decision draft §1 choice A)? | Founder |
| OQ-044 | If CAM firms buy per portfolio, how does that sit with HOA D-031 (the Association pays), DEC-ME-054 (nothing of value to the CAM) and L-11 / L-17? | Founder + counsel |
| OQ-045 | Register status of REA-INV-007: the register says Discovered; the Wave 1 report says Investigating | Founder |

## 4. What stays as it is

HOA first-release scope (D-023, D-024) and #27; Chapter 718 sequencing (D-248, #150–#156); DEC-ME-016 engineering allocation; HYP-003, HYP-010 and OQ-002 (no price, setup fee, free tier or Referral Fee rate is set); Vercel and Supabase deployments (D-225, D-226); both GitHub issue trackers. Nothing in these drafts was committed, pushed, posted or sent.
