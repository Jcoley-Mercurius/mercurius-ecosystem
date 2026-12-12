# REA register

The index of every Reverse Engineering & Analysis investigation and opportunity. Rules: [`REA-PLAYBOOK.md`](REA-PLAYBOOK.md). Statuses: Playbook §4.2. Evidence classes: Playbook §5.1. Promotion, deferral and rejection decisions are DEC-ME entries citing the IDs below (DEC-ME-117).

Rows point to records; they do not copy them. Identifiers are never reused. Existing identifiers (EV-, OQ-, DEC-ME-, product issues, HOA `D-` entries) are kept as they are.

**Last reconciled:** 2026-12-12, against this repository, `mercurius-hoa` `main` (read through the GitHub API at `a96df7c`), `mercurius-marketplace-next` `origin/main` @ `2fdf8a8`, GitHub issues and pull requests in all three, local and Windows user folders, Google Drive (EV-034, EV-038), and the founder's list of historical reports (EV-036).

## Investigations

| ID | Title | Division | Depth | Dimensions | Status | Flags | Records | Last checked |
|---|---|---|---|---|---|---|---|---|
| REA-INV-001 | Jobber visit-specific checklists and job execution evidence | Tools, Marketplace | Not set (likely L2) | D2, D3 | Discovered | **Evidence recovery pending** | Founder identifies the source as `Portfolio-Opportunity-Brief-2026-W48.md` (2026-11-24), not recovered (ledger R-11). Related, already registered: Jobber's Marketing Tools add-on price (EV-022); Jobber affiliate and refer-a-friend terms (EV-026); a Jobber row in "Comp Analysis" (EV-031, unsourced) | 2026-12-12 |
| REA-INV-002 | Mercurius HOA competitor teardown and community management capabilities | Communities | L2 | D1, D3, D5 | Investigating | **Evidence recovery pending** for the teardown packet | (a) Verified: Mercurius HOA's own `docs/research/condo-competitor-comparison.md` (HOA #125, D-248, D-256; researched 2026-12-11), EV-032; scope Chapter 718 condominium websites, 5 products. (b) Identified, not recovered: `Mercurius-HOA-Competitor-Teardown-and-Product-Packet.md` (HOA Express, PayHOA, HOA Cloud, VendorSmart; ledger R-01). Also covers REA-INV-003. Feeds REA-INV-007. Answers part of OQ-015 | 2026-12-12 |
| REA-INV-003 | VendorSmart procurement and Mercurius Bid Desk | Communities | — | D1, D3, D5 | Merged into REA-INV-002 | — | Founder: VendorSmart research is inside the HOA teardown packet, and no standalone VendorSmart report is verified (EV-036). No separate record is kept; the ID is not reused. Context: Bid Desk is DEC-ME-028; HOA's own comparison did not assess VendorSmart (EV-032) | 2026-12-12 |
| REA-INV-004 | Vendor dashboard redesign and competitor analysis | Marketplace | Not set (likely L2) | D2, D3 | Discovered | **Evidence recovery pending**; historical baseline | Identified, not recovered: `Jobber-Dashboard-and-Mercurius-Improvement-Study-2026-11-05.md` (baseline Marketplace `cbd65a7`, EV-037, historical; ledger R-08); `JobTread-Dashboard-and-Vendor-Experience-Study-2026-11-02.md` (R-09); a Vendor dashboard redesign plan in a ChatGPT conversation (R-10). Marketplace's Phase 7 analytics slice excludes a dashboard redesign (`governance/PHASE-7-ANALYTICS-COVERAGE-CONTRACT.md`, D-6). Any Vendor dashboard change is Marketplace's decision | 2026-12-12 |
| REA-INV-005 | Managed marketplace differentiation | Marketplace | L1 (existing material) | D1, D6 | Discovered | Figures unsourced | Marketplace's managed-marketplace positioning is product authority (EV-033). "Comp Analysis" (EV-031, 2026-04-05) has unsourced cost and close-rate figures: treat as HYP until sourced. Approved outreach positioning "Mercurius isn't a lead seller" (EV-023) | 2026-12-12 |
| REA-INV-006 | Existing market intelligence (index) | All | Mixed | D1, D5 | Reviewed (each item as registered) | Some items older than 90 days | Already registered, not repeated here: photo-based AI visualization tools (EV-019); Solutions Package prices (EV-022); Sales Partner compensation (EV-026); historical AI features gap analysis (EV-015; not authority); "Comp Analysis" (EV-031) | 2026-12-12 |
| REA-INV-007 | **Mercurius HOA — Competitive Reverse Engineering, Market Intelligence & Extension Roadmap** (first formal REA pilot) | Communities | **L3** | D1–D6 | Discovered | Recovery of R-01 to R-05 first | Brief: [`investigations/REA-INV-007-mercurius-hoa-deep-dive.md`](investigations/REA-INV-007-mercurius-hoa-deep-dive.md). Decisions: DEC-ME-115, DEC-ME-119 (pricing in scope). Tracking issue: #8. Builds on REA-INV-002 | 2026-12-12 |
| REA-INV-008 | Jobber reverse engineering and onboarding adaptation | Tools, Marketplace | Not set | D2, D3, D5 | Discovered | **Evidence recovery pending**; historical baseline | Identified, not recovered: `Jobber-Reverse-Engineering-Report-2026-11-11.pdf` (baseline Marketplace `11c05b0`, EV-037, historical; ledger R-06); `Jobber-Onboarding-Teardown-and-Mercurius-Adaptation.md` (R-07). Registered separately from REA-INV-001 and REA-INV-004 because its subject (the product overall and onboarding) differs; merge if recovery shows overlap | 2026-12-12 |

### Notes

- **Historical baselines.** Findings tied to Marketplace `11c05b0` or `cbd65a7` describe Marketplace as it was in early November 2026, 502 and 558 commits before `2fdf8a8` (EV-037). They are never presented as the current implementation; a gap analysis re-reads `origin/main`.
- **REA-INV-002 status.** Its verified part (HOA's own research) meets the Level 2 bar under HOA's labels (crosswalk in Playbook §5.1) and stays HOA's record. The investigation as a whole is Investigating until the teardown packet is recovered and checked.
- **Missing evidence** blocks a research conclusion or promotion that depends on it, not the REA framework (founder, 2026-12-12, EV-036).

## Evidence recovery ledger

One row per artifact the founder identified (EV-036). Searched on 2026-12-12 and not found anywhere readable from here (EV-038). Work tracked in issue #10, HOA first.

Stages: **1** reference identified; **2** original artifact recovered; **3** content verified (read, sources spot-checked, evidence labels applied, Playbook §11.1); **4** canonical location established; **5** findings reconciled against current product decisions.

| Ref | Artifact | Where it is said to be | 1 | 2 | 3 | 4 | 5 | REA ID | Notes |
|---|---|---|---|---|---|---|---|---|---|
| R-01 | `Mercurius-HOA-Competitor-Teardown-and-Product-Packet.md` | ChatGPT history | Yes | No | No | No | No | REA-INV-002 (and 003) | HOA Express, PayHOA, HOA Cloud, VendorSmart. **Priority** |
| R-02 | Mercurius HOA Product Definition and Florida Records | ChatGPT research | Yes | No | No | No | No | REA-INV-007 | Product and legal content is HOA's authority (HOA decisions, `docs/legal/`); reconcile, don't import |
| R-03 | Mercurius Southwest Florida HOA Opportunity | ChatGPT research | Yes | No | No | No | No | REA-INV-007 | Market demand evidence. **Priority** |
| R-04 | `Mercurius-Communities-Sales-Operations-Playbook.md` | Not stated | Yes | No | No | No | No | REA-INV-007 | Sales rules must match MCS §5.3 and DEC-ME-054 |
| R-05 | `Mercurius-Communities-Prospect-Tracker.xlsx` | Not stated | Yes | No | No | — | No | REA-INV-007 | Likely holds contact details: never committed here (`AGENTS.md`); keep in private Drive like the Vendor leads sheet (DEC-ME-102). Reference totals only |
| R-06 | `Jobber-Reverse-Engineering-Report-2026-11-11.pdf` | Not stated | Yes | No | No | No | No | REA-INV-008 | Baseline `11c05b0` exists (EV-037), historical |
| R-07 | `Jobber-Onboarding-Teardown-and-Mercurius-Adaptation.md` | Not stated | Yes | No | No | No | No | REA-INV-008 | |
| R-08 | `Jobber-Dashboard-and-Mercurius-Improvement-Study-2026-11-05.md` | Not stated | Yes | No | No | No | No | REA-INV-004 | Baseline `cbd65a7` exists (EV-037), historical |
| R-09 | `JobTread-Dashboard-and-Vendor-Experience-Study-2026-11-02.md` | Not stated | Yes | No | No | No | No | REA-INV-004 | |
| R-10 | Vendor dashboard redesign plan | ChatGPT conversation | Yes | No | No | No | No | REA-INV-004 | Contains design and implementation references; anything built is Marketplace's record |
| R-11 | `Portfolio-Opportunity-Brief-2026-W48.md` (2026-11-24) | Not stated | Yes | No | No | No | No | REA-INV-001 | May also hold other opportunities; register each once recovered |
| R-12 | Mercurius SEO Playbook v0.1 and SEO-R-001 | ChatGPT "SEO Workflows and Research" workspace | Yes | No | No | No | — | Not REA (DEC-ME-118) | Location only; SEO delivery authority stays with the SEO Playbook |

**Canonical placement when recovered:** REA research reports go under `investigations/` as the record of their REA ID (Playbook §9). Product-level material stays in, or goes to, the owning product repository by that repository's own change. Spreadsheets with contact or client data stay in private Drive. No duplicate copies.

## Opportunities

None yet. Opportunities are created from Level 2 or Level 3 investigations using `templates/opportunity.md`. Deferred and rejected opportunities stay listed (DEC-ME-117).

| ID | Opportunity | From | Division and owning repository | Score | Status | Decision | Owning-repository link |
|---|---|---|---|---|---|---|---|

## Competitor profiles

None yet. Created with `templates/competitor-profile.md`, starting with REA-INV-007.

| ID | Competitor | Divisions it competes with | Profile | Last checked |
|---|---|---|---|---|

## Measurements

None yet.

| ID | Opportunity | Result | Record |
|---|---|---|---|
