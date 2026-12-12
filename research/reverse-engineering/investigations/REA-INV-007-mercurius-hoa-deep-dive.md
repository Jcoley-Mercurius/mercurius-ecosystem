# REA-INV-007: Mercurius HOA — Competitive Reverse Engineering, Market Intelligence & Extension Roadmap

**Status:** Discovered (brief written; research not started)
**Depth:** Level 3, strategic deep dive (first formal REA pilot)
**Dimensions:** D1–D6
**Division and owning repository:** Mercurius Communities; `mercurius-hoa` (public)
**Decisions:** DEC-ME-115 (founder selected this pilot, 2026-12-12); DEC-ME-119 (commercial and pricing research in scope)
**Tracking issue:** #8 in this repository
**Where the research runs:** mainly the founder's dedicated ChatGPT REA project; results come back through Playbook §11.1
**Related records:** DEC-ME-014, DEC-ME-016, DEC-ME-028, DEC-ME-054, DEC-ME-101, DEC-ME-102, DEC-ME-108, DEC-ME-111; DEC-ME-004, DEC-ME-117; OQ-002, OQ-014, OQ-015, OQ-016, OQ-017, OQ-023; HYP-003, HYP-010; EV-008, EV-009, EV-010, EV-032, EV-036; REA-INV-002 (which absorbed REA-INV-003); recovery ledger R-01 to R-05; issue #10

> This is a research brief, not a specification. It authorizes no change to Mercurius HOA, its release scope, its price, its Referral Fee rate or any agreement. Findings become opportunities; opportunities need promotion (Playbook §7); promoted work goes to `mercurius-hoa` under its own rules.

## 1. Objectives

1. **Consolidate** previous HOA research: Mercurius HOA's Chapter 718 competitor comparison (REA-INV-002, EV-032), the HOA decision log and legal sources (EV-008, EV-010), and the founder-identified sources once recovered: the HOA teardown and product packet with its VendorSmart research (R-01), the HOA product definition and Florida records research (R-02), the Southwest Florida HOA opportunity research (R-03), the Communities sales operations playbook (R-04) and prospect tracker totals (R-05). Recovery comes first (issue #10).
2. **Investigate competitors in greater depth** across the products a small independent Manager would consider (§4).
3. **Identify gaps** in the current Mercurius HOA product, read from `mercurius-hoa` `origin/main` (§6).
4. **Identify extension opportunities** across Mercurius Communities: Bid Desk beyond landscaping, other trades, and later Communities customers (DEC-ME-028, DEC-ME-111).
5. **Evaluate market demand, commercial positioning and pricing** (§5 D5; DEC-ME-119; limits in §3).
6. **Establish evidence-backed improvement priorities**: scored opportunities (Playbook §8).
7. **Prepare a repository-aware gap analysis** (Claude, after the outside research returns).
8. **Protect the current approved HOA release scope** (§2).

## 2. Protected scope: what this research must not disturb

The current release is governed by Mercurius HOA's own records, read from `origin/main`. They are linked here, not copied:

- First-release spec: `mercurius-hoa` issue #27 (open), from the Wayfinder map #3 (closed).
- First-release contents and exclusions: HOA `docs/product/decisions.md`, in particular D-023 (what the first release includes), D-024 and D-083 (what it leaves out), D-015 and D-017 (who logs in), D-021 (no data connection to Marketplace).
- Condominium (Chapter 718) work decided from #125 (D-248 onward) and its open issues (#149 to #156).
- ADR-0001 (Mercurius Staff never see competing bids) and ADR-0002 (HOA work is contracted directly, never booked on Marketplace; EV-009).

**Rules for this research:**

- Items excluded from the first release (for example payments, accounting, elections and voting, violations, a mobile app, e-mailed Notices) are **extension candidates**, never "gaps to close now". In the gap matrix they are marked *Deliberate omission* with the decision cited.
- No finding is turned into a ticket in `mercurius-hoa` until the founder promotes it, and then only under that repository's rules (DEC-ME-011).
- HOA engineering time is not redirected by this research (DEC-ME-016 governs that).

## 3. Gates that apply whatever the findings

- **Live pilot gates (DEC-ME-014):** Association price (HOA D-031), Referral Fee rate (HOA D-032, OQ-002; HYP-010 unapproved), and Florida counsel review of L-1 to L-11 (OQ-017). No research output may imply these are settled.
- **Manager benefit (HOA D-031, L-11, DEC-ME-054, OQ-023):** no opportunity may give the Manager or the Manager's firm anything of value funded by Referral Fees. Any opportunity touching Manager incentives, staff help to the Manager, or Vendor fees is flagged for counsel.
- **Prices (DEC-ME-119):** commercial and pricing reverse engineering is in scope. Its output is evidence and options for the founder; it changes no commercial policy. Any HOA price, setup fee, discount or free offer still needs the founder's quoted approval, Florida counsel review where L-11 applies, and the live-pilot gates above. Vendor procurement fee and managed-service findings are flagged for counsel (OQ-023).
- **Integration (DEC-ME-101, DEC-ME-102):** HOA keeps its own database and deployment; Marketplace data only through a defined interface; a shared capability needs a second product's validated need.
- **Public repository:** positioning, pricing analysis and scores stay in this repository (Playbook §9).

## 4. Competitors and comparators

Starting set, to be confirmed in phase 1. Mercurius HOA's own research already covers five for condominium websites (EV-032); this pilot widens the lens to the whole Manager workflow and to HOAs under Chapter 720.

| Group | Candidates | Why |
|---|---|---|
| Florida statutory website specialists | Community Portal, Florida 1021, and others marketing § 720.303(4) or § 718.111(12)(g) compliance (CONDUU, KindHOA, Mosaic, PropertyPop, MyCommunitySite, EasyHOA) | Closest to the first release's statutory website |
| Small-association platforms | PayHOA, HOA Express, HOA Cloud | What small and self-managed associations use |
| Management-firm platforms | Buildium, AppFolio, Vantaca, CINC, TownSq, FRONTSTEPS, Condo Control | What a CAM firm already runs; HOA research did not check most of these |
| Procurement and vendor management | VendorSmart and similar vendor-compliance or bid tools | Bid Desk's nearest comparators (VendorSmart research is in R-01, REA-INV-002) |
| Indirect | Spreadsheets, e-mail and paper bid processes; Marketplace-style directories | The real status quo for a small Manager |

## 5. Questions

Grouped by dimension. Phase 1 may trim or reorder them.

**D1 Competitive and positioning.** Who does a small independent Lee County Manager actually use today? Which claims do competitors lead with? Where is Mercurius HOA's statutory website plus Bid Request workflow clearly different, and where is it behind?

**D2 Design and UX.** How do competitors handle owner access, notices, document posting and bid comparison from the Manager's side? What accessibility evidence do they publish? (Mercurius HOA keeps its own accessibility research; link, do not repeat.)

**D3 Workflows and business rules.** How do competitors run vendor bids end to end: scope, invitation, collection, comparison, Board selection, contract, renewal and re-bid? What rules and exceptions (conflicts of interest, minimum number of bids, insurance and licence checks) do they enforce?

**D4 Technical and integration (public information only).** What integrations do they document (accounting, payments, e-mail, DBPR licence lookup, document storage)? What import and export do they offer? No claims about private architecture.

**D5 Commercial and pricing (DEC-ME-119).** Investigate, for each key competitor and the Mercurius options:

- subscription pricing; per-unit and per-association pricing; CAM and multi-association portfolio pricing;
- setup, onboarding and data migration charges; free trials and introductory offers; contract terms;
- premium modules and feature restrictions; extension monetization;
- Vendor procurement fees and managed-service revenue models (counsel flag, §3); software and managed-service bundles;
- willingness to pay (customer-reported and any direct evidence); likely delivery cost and margin implications;
- who pays (the Association, the firm or Vendors), the disclosures vendor-paid models make, and how competitors acquire CAM firms.

Mercurius references to test against, with their **current status**; none is approved, and where one conflicts with approved authority, the approved authority governs:

| Reference | Status | Record |
|---|---|---|
| HOA software at $129 a month | Hypothesis | HYP-003; conflicts open under OQ-002 |
| Setup fee, amount pending | Hypothesis | HYP-003 |
| First five HOAs free | Hypothesis; terms must be reconciled; conflicts with HOA D-002, D-031 and L-11 are open | HYP-003; OQ-002 (annotated 2026-12-12) |
| Referral Fee ("community contract fee") 2.5–3% | Hypothesis; rate open | HYP-010; HOA D-032 |
| Software and managed services sold individually or bundled | Approved principle | DEC-ME-004 |

**D6 Differentiation and extension.** Which Bid Desk extensions (more trades, other Communities customers, Vendor sourcing from Marketplace through a defined interface) have evidence of demand? What would make a CAM firm switch or add Mercurius HOA? What should Mercurius deliberately not build?

**Market demand.** How many associations and CAM firms are in Lee County and Florida, from official sources (for example Florida DBPR licence data, Sunbiz, county records)? What do Managers and boards report as their biggest pains (customer-reported, at least 2 channels)?

## 6. Phases and deliverables

| Phase | Who | Deliverable | Done when |
|---|---|---|---|
| 0. Recover | Founder with Claude | R-01 to R-05 recovered, checked and placed (issue #10) | Ledger stages 2–4 done for R-01 to R-05, or each confirmed unavailable |
| 1. Frame | Founder with Claude | Confirmed competitor set and questions (edit §4 and §5) | Founder agrees the scope |
| 2. Outside research | ChatGPT REA project | Competitor profiles (`templates/competitor-profile.md`), one per key competitor; workflow deconstructions; customer-reported evidence; market sizing with sources | Profiles committed under `competitors/` |
| 3. Synthesis | ChatGPT REA project, then Claude | Investigation report in this file's sections 7 onward (from `templates/investigation.md`); MER reconstructions | Report committed |
| 4. Repository-aware gap analysis | Claude | Gap matrix (`templates/gap-matrix.md`) against `mercurius-hoa` `origin/main`, with commit recorded; feasibility ratings | Matrix committed |
| 5. Scoring and review | Claude drafts; Codex or founder reviews | Scored opportunities (`templates/opportunity.md`); review notes | Status Reviewed |
| 6. Decision | Founder | Promotion requests; DEC-ME entries for each promote, defer or reject | Every opportunity decided |
| 7. Retrospective | Claude | Short note on how the REA process worked, and any Playbook change (Playbook §13) | Note committed; tracking issue closed |

**Evidence bar:** Level 3 (Playbook §3). Each key competitor at Level 2; customer-reported evidence from at least 2 independent channels; sourced demand evidence; the repository-aware check.

## 7. Research handoff (for the ChatGPT REA project)

Give the research project this brief (sections 1 to 6), including the D5 reference table with its statuses, plus the Playbook's §5 (evidence) and §6 (reconstruct, don't copy). Ask it to:

- label every consequential finding OBS, DOC, MKT, CUS, INF, HYP, MER or NF, with source URL, publication date where shown and research date;
- read public pages only, submit no forms and start no trials unless the founder authorizes a specific one;
- state nothing about competitors' private architecture as fact;
- keep proposed Mercurius solutions separate and labelled MER;
- return output in the template structure so it can be committed directly.

Do not give it customer personal data, client financials, credentials or anything from the private KPI spreadsheet.

---

*The investigation report (the template's summary, evidence, deconstruction, evaluation, reconstruction, gap analysis, opportunities, risks and review notes) is added below this line when phase 3 returns.*
