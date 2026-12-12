# REA register

The index of every Reverse Engineering & Analysis investigation and opportunity. Rules: [`REA-PLAYBOOK.md`](REA-PLAYBOOK.md). Statuses: Playbook §4.2. Evidence classes: Playbook §5.1.

Rows point to records; they do not copy them. Identifiers are never reused. Existing identifiers (EV-, OQ-, DEC-ME-, product issues, HOA `D-` entries) are kept as they are.

**Last reconciled:** 2026-12-12, against this repository, `mercurius-hoa` `main` (read through the GitHub API at `a96df7c`), `mercurius-marketplace-next` `origin/main` @ `2fdf8a8`, GitHub issues and pull requests in all three, local files under the home folder, and a Google Drive search (EV-034).

## Investigations

| ID | Title | Division | Depth | Dimensions | Status | Flags | Records | Last checked |
|---|---|---|---|---|---|---|---|---|
| REA-INV-001 | Jobber visit-specific checklists and job execution evidence | Tools, Marketplace | Not set (likely L2) | D2, D3 | Discovered | **Evidence recovery pending** | No report found (EV-034). Related only: Jobber's Marketing Tools add-on price in EV-022; Jobber affiliate and refer-a-friend terms in EV-026; a Jobber row in the April 2026 "Comp Analysis" sheet (EV-031) | 2026-12-12 |
| REA-INV-002 | Mercurius HOA competitor teardown and community management capabilities | Communities | L2 (existing HOA research); a broader teardown is folded into REA-INV-007 | D1, D3, D5 | Reviewed (HOA research, see notes) | **Evidence recovery pending** for any separate "HOA competitor teardown" report | Found: Mercurius HOA's own research `docs/research/condo-competitor-comparison.md` (HOA #125, D-248, D-256; researched 2026-12-11), EV-032. Scope: Chapter 718 condominium statutory websites, 5 products. Not found: a broader HOA teardown report (EV-034). Open question this answers in part: OQ-015 | 2026-12-12 |
| REA-INV-003 | VendorSmart procurement and Mercurius Bid Desk | Communities | Not set (likely L2) | D1, D3, D5 | Discovered | **Evidence recovery pending** | No report found (EV-034). Context: Bid Desk is defined by DEC-ME-028; HOA research found no product that collects bids, compares them and sources Vendors in one flow, but did not assess VendorSmart (EV-032) | 2026-12-12 |
| REA-INV-004 | Vendor dashboard redesign and competitor analysis | Marketplace | Not set (likely L2) | D2, D3 | Discovered | **Evidence recovery pending** | No report found (EV-034). Marketplace's own record says no dashboard redesign is in its Phase 7 analytics slice (`governance/PHASE-7-ANALYTICS-COVERAGE-CONTRACT.md`, D-6). Any Vendor dashboard change is Marketplace's decision | 2026-12-12 |
| REA-INV-005 | Managed marketplace differentiation | Marketplace | L1 (existing material) | D1, D6 | Discovered | Figures unsourced | Marketplace's positioning as a managed marketplace is product authority (EV-033). The "Comp Analysis" sheet (EV-031, 2026-04-05) compares Thumbtack, Angi, Housecall Pro, Jobber and ServiceTitan with cost-per-lead, cost-per-job and close-rate figures that cite no sources: treat every figure as HYP until sourced. Approved outreach positioning "Mercurius isn't a lead seller" (EV-023) | 2026-12-12 |
| REA-INV-006 | Existing market intelligence (index) | All | Mixed | D1, D5 | Reviewed (each item as registered) | Some items older than 90 days | Already registered research, not repeated here: photo-based AI visualization tools (EV-019, 2026-12-09); Solutions Package prices (EV-022, `research/2026-12-09-package-price-research.md`); Sales Partner compensation (EV-026, `research/2026-12-10-sales-partner-compensation-research.md`); historical AI features gap analysis and roadmap (EV-015; historical, not authority); "Comp Analysis" (EV-031) | 2026-12-12 |
| REA-INV-007 | **Mercurius HOA — Competitive Reverse Engineering, Market Intelligence & Extension Roadmap** (first formal REA pilot) | Communities | **L3** | D1–D6 | Discovered | — | Brief: [`investigations/REA-INV-007-mercurius-hoa-deep-dive.md`](investigations/REA-INV-007-mercurius-hoa-deep-dive.md). Decision: DEC-ME-115. Tracking issue: #8. Consolidates REA-INV-002 and, if recovered, REA-INV-003 | 2026-12-12 |

### Notes on reconciliation

- **REA-INV-002 status.** "Reviewed" here means the HOA research already meets Level 2's evidence bar under its own labels (DD, VC, NF; crosswalk in Playbook §5.1) and was produced under the HOA repository's rules. It is HOA's record; REA links to it and does not re-review or relabel it. Any opportunity drawn from it still needs its own promotion.
- **Reports named in the REA foundation instruction** (Jobber, a broader HOA teardown, VendorSmart, Vendor dashboard redesign) were not found in any source searched (EV-034). They may exist in the founder's ChatGPT projects or another place not searched. Their contents have not been seen, are not assumed, and nothing in this repository relies on them.
- **Recovery:** the founder commits each report under `investigations/` (Playbook §11.1), or confirms it does not exist; the row then moves to Investigating or Rejected. Tracked as OQ-040.

## Opportunities

None yet. Opportunities are created from Level 2 or Level 3 investigations using `templates/opportunity.md`.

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
