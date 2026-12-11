# Evidence register

Sources that decisions and hypotheses rest on. Entries point to the source; they do not copy it. Each carries the date it was last checked.

Classification: **Public** (in a public repository), **Internal** (private to Mercurius), **Confidential** (client or financial detail: reference only, never copy).

## Founder sources

| ID | Source | Location | Checked | Class | Supports |
|---|---|---|---|---|---|
| EV-001 | Master Initiative Brief V3.0 | `sources/2026-12-09-master-initiative-brief-v3.md` | 2026-12-09 | Internal | DEC-ME-001 to 006, 011, 012; HYP-001 to 007 |
| EV-020 | Founder statement that Mercurius Solutions is the company's LLC name | Claude Code session, 2026-12-09 | 2026-12-09 | Internal | The legal entity is the LLC named Mercurius Solutions (exact registered form not yet confirmed). Supports DEC-ME-029, OQ-024. |

## Marketplace (`mercurius-marketplace-next`, `origin/main` @ `44ed5c6`)

| ID | Source | Location | Checked | Class | What it shows |
|---|---|---|---|---|---|
| EV-002 | DEC-2026-067 and the 10% commission record | `governance/DECISION-LOG.md`; `governance/PILOT-COMMISSION-10.md`; `AGENTS.md` "Approved launch configuration" | 2026-12-09 | Public | The 10% standard / 5% promotional rate is approved policy, stamped per booking, prospective from migration `20261201001000`. Whether that migration was pushed to hosted was not checked. |
| EV-003 | Layered launch decision | `governance/LAYERED-LAUNCH-DECISION.md` | 2026-12-09 | Public | R0 is public recruiting with no homeowner transactions; R1 is an invited transactional beta; R2 is wider opening. Quote Tool, Route Tool, My Home and a Commercial pilot have separate R1-relative gates. |
| EV-004 | Plan Builder page | `governance/PLAN-BUILDER-PAGE.md` (TRACE-165) | 2026-12-09 | Public | `/plan-builder` is built; `PUBLIC_BOOKING_OPEN = false`; prices come only from the live catalog. |
| EV-025 | Layered launch decision: Credits | `governance/LAYERED-LAUNCH-DECISION.md`; `governance/PHASE-6-CLOSURE-REPORT.md` (P-2b) | 2026-12-10 | Public | Both-role Credits C0–C4, a consumer retention and incentive mechanism, belong to the R1 gate, so Marketplace designs them before R1. Relevant to OQ-001 and the timing of ME-04 discovery. |
| EV-027 | Marketplace "My Home" surface and reminders | `governance/PLAN-BUILDER-PAGE.md`; `governance/DECISION-LOG.md` (recurring cadences, reminder timing as a Phase 7 gate); `roadmap/MERCURIUS-REBUILD-ROADMAP.md` | 2026-12-10 | Public | The "Build my home plan" Plan Builder at `/plan-builder` lets homeowners assemble recurring services (weekly to every two months). No per-home completed-job history or maintenance-reminder feature found in the Markdown authorities; reminder and email timing is an open Phase 7 gate. Searched Markdown only, not code. Relevant to OQ-033 and DEC-ME-081. |
| EV-029 | Marketplace phase status for R1 timing | `origin/main` @ `44ed5c6` (2026-12-09): `roadmap/MERCURIUS-REBUILD-ROADMAP.md`; `docs/agent/HANDOFF.md` | 2026-12-10 | Public | As of 2026-12-09, the handoff records "Phase 7 not accepted" (M1-B release verified read-only, TRACE-162). The roadmap lists Phase 8 (security, recovery, release automation) and Phase 9 (private beta, which proves the R1 gate: booking to payout plus Credits C0–C4) after Phase 7, with no status recorded for either. Relevant to OQ-012 and DEC-ME-095. |
| EV-005 | Current handoff | `docs/agent/HANDOFF.md` (2026-12-09 entries) | 2026-12-09 | Public | Phase 7 not accepted; no booking or payment activation. |
| EV-006 | Pricing governance | `governance/PRICING-FINANCE-REVIEW.md`, `PRICING-IMPROVEMENTS.md`, `PRICING-ROLLOUT.md`; DEC-2026-039, 046, 051 | 2026-12-09 | Public | Vendor-based pricing; catalog prices are reference defaults. Not yet reviewed for this repository. |
| EV-007 | Agent roles | `AGENTS.md`, `CLAUDE.md` | 2026-12-09 | Public | Codex is architect and reviewer; Claude implements; merging to `main` deploys to production (DEC-2026-037). |

## Communities (`mercurius-hoa`, `origin/main` @ `ae65abf`)

| ID | Source | Location | Checked | Class | What it shows |
|---|---|---|---|---|---|
| EV-008 | HOA decision log | `docs/product/decisions.md` D-002, D-020 to D-034, D-040; Open: Association price | 2026-12-09 | Public | No pilot Association lined up; the Association pays for the product; Mercurius earns a vendor-paid Referral Fee on referred selections, rate unset; no in-app billing in the first release. |
| EV-009 | ADR-0002 | `docs/adr/0002-hoa-work-is-contracted-directly-not-booked-on-marketplace.md` | 2026-12-09 | Public | HOA work never becomes a Marketplace booking; Association money never passes through Mercurius. |
| EV-010 | Florida 720 legal items L-10, L-11 | `docs/legal/florida-720-sources.md` | 2026-12-09 | Public | Referral Fee conflict disclosure; kickback risk if any fee value or free/discounted product benefits a Manager. Counsel review is a gate before a live Association. |

## Tools

| ID | Source | Location | Checked | Class | What it shows |
|---|---|---|---|---|---|
| EV-011 | Tools repositories | `mercurius-quote-tool` (last commit 2026-07-26), `mercurius-reimagine` (single commit 2026-07-14), `mercurius-quote` (private, updated 2026-06-10) | 2026-12-09 | Public / Internal | Quote Tool and Reimagine exist as early builds. No Route Tool repository found. |
| EV-017 | Commit activity on `origin/main` since 2026-11-25 | `git log` in each repository | 2026-12-09 | Public / Internal | Marketplace 278 commits; HOA 156; Quote Tool and Reimagine none (last commits 2026-07-26 and 2026-07-14). Engineering is going entirely to Marketplace and HOA. |
| EV-018 | Tool maturity and Marketplace's Quote Tool gate | `mercurius-quote-tool` `app/` routes; `mercurius-reimagine` `AGENTS.md`; Marketplace `origin/main` `governance/LAYERED-LAUNCH-DECISION.md` line 36, `governance/PHASE-6-QUOTES.md` | 2026-12-09 | Public | Quote Tool (52 commits) is a Vendor business app: customers, properties, jobs, quotes, opportunities, team, storefront, messages, analytics. Reimagine (1 commit) turns a homeowner's photo into styled before/after images. Marketplace treats Quote Tool as a separate product, outside Marketplace quotes, but its layered launch decision keeps "separate R1-relative roadmap gates" for Quote Tool and Route Tool and bars presenting them as live in recruiting copy. |
| EV-019 | Web scan for photo-based AI visualization tools | Web search; for example reimaginehome.ai, MyPoolDesigner.ai (Capterra listing), visualizee.ai, Pool Planner AI, several App Store "AI pool design" apps | 2026-12-09 | Public | The category is crowded. Some tools target pool and outdoor-living professionals (MyPoolDesigner.ai, Visualizee.ai), and a company called REimagineHome sells photo-based home and exterior redesign. Capability and pricing claims come from vendor marketing and are unverified. |
| EV-028 | Operating-system skill locations | `~/home-school-haven/.agents/skills/mercurius-product-system` (last commit `9aa872b`, 2026-08-27; folder is outside `~/projects`); `~/.agents/skills/mercurius-design-system`; `~/.agents/skills/mercurius-technology-system` | 2026-12-10 | Internal | MPS exists only inside one repository; MDS and MTS are installed globally. No other copy of the MPS skill found on this machine. Relevant to OQ-009. |
| EV-030 | Installed workflow skills | Matt Pocock skills plugin under `~/.claude/plugins/synced/.../skills/` (engineering: grill-with-docs, wayfinder, to-spec, to-tickets, triage, implement, tdd, code-review, prototype, research, domain-modeling and others; in-progress: retro, implement-spec, pr); Mercurius HOA `origin/main` @ `d275905` vendors about 20 skills under `.agents/skills/` and uses `GLOSSARY.md` | 2026-12-10 | Internal / Public | Verifies the skills named in DEC-ME-103 exist; documents the HOA difference behind OQ-010. |

## Google Drive (owner: Mercurius)

Not yet read; listed as candidate evidence for the workstreams named.

| ID | Title | Checked | Class | Candidate for |
|---|---|---|---|---|
| EV-012 | "Shared Operations — Mercurius & Freelance v1.1" (sheet, modified 2026-12-09); "GBP Outreach Prospects — SW Florida"; "Fiverr Gig Kit — Mercurius"; "Upwork Profile Kit — Mercurius"; "Freelance Pipeline" | 2026-12-09 | Confidential | ME-09, ME-14 (Solutions delivery and revenue evidence) |
| EV-013 | "Mercurius Vendor Leads"; "Mercurius Vendor Go-Live Tracker"; "Mercurius Vendor Conversions"; "Vendor Feedback: Safe Family Garage Repair Objection (Oct 13, 2026)" | 2026-12-09 | Confidential | ME-06, ME-12 (vendor acquisition) |
| EV-021 | Solutions materials in Drive, read 2026-12-09: "Fiverr Gig Kit — Mercurius", "Upwork Profile Kit — Mercurius", "GBP Outreach Prospects — SW Florida", "Shared Operations — Mercurius & Freelance v1.1" | 2026-12-09 | Confidential | Two separate Solutions lines exist. (1) Local profile and SEO care for SWFL home-service businesses: a prospect list of Vendors (HVAC, pool, pressure washing, handyman), none yet contacted as of 2026-10-14. (2) Remote freelance developer services sold on Fiverr and Upwork under the Mercurius Solutions name: fixed three-tier packages (for example a Supabase/Next.js launch-readiness audit) and an hourly Upwork rate. The operations sheet tracks Mercurius and freelance work together; its task to collect capacity, rates and client commitments (OPS-004) was still open. No delivery records for past Solutions clients were found (OQ-007). |
| EV-023 | Vendor recruitment records in Drive, read 2026-12-09 (totals only): "Mercurius Vendor Leads" dashboard (modified 2026-12-09), "Mercurius Vendor Go-Live Tracker" (2026-10-20), "Mercurius Vendor Conversions", "Vendor Feedback: Safe Family Garage Repair Objection", two pool-vendor sprint trackers (April to June 2026) | 2026-12-09 | Confidential | Cold email to Lee County Vendors: 389 leads, 320 emailed, 10 replies (3.1%), 6 applied or approved (1.9% of emailed), 0 onboarded; 72 follow-ups overdue. Approved Vendors stall at profile completion (photos, services, pricing). Discovery calls preceded every approval or agreement recorded. A common objection is "lead sourcing agencies"; approved positioning since 2026-10-14: "Mercurius isn't a lead seller." October outreach quoted a 15% fee (Marketplace's rate is 10% for bookings after migration `20261201001000`, EV-002), and one Vendor was offered 5%. The 2026 pool-vendor sprints targeted 22 Vendors and recorded 1 signed. The Go-Live tracker already has a "GBP audit done" column. |
| EV-022 | Package price research (OQ-026), `research/2026-12-09-package-price-research.md` | 2026-12-09 | Internal | Published list and "starting at" prices from local (Lee County) and national providers, Fiverr/Upwork floors, and DIY software costs, each cited with source and access date. Proposed low/mid/high ranges for founder review; none approved. Caveats: list prices, not what clients actually pay; several local pages are new, one possibly not a real business; some figures come from snippets; the Ahrefs survey is 2023/2024 and worldwide; WebFX and Squawkia unverified. |
| EV-026 | Sales Partner compensation research (OQ-030, OQ-028), `research/2026-12-10-sales-partner-compensation-research.md` | 2026-12-10 | Internal | About 25 partner, referral and agency programs plus official legal sources, each cited with access date. Upfront, residual, hold, clawback, payout, bonus and registration norms; independent-contractor background (not legal advice). Options for the founder; none approved. Caveats: several programs do not publish terms; agency figures from job posts relayed by job boards; four small agency pages unverified; legal items need counsel. |
| EV-024 | "Mercurius KPI Spreadsheet" (private Drive spreadsheet, DEC-ME-030), created 2026-12-10: https://docs.google.com/spreadsheets/d/17CO6UxT72tnyvuelEMESMqorK3LAk8CaYGaoleRw-o8/edit. Tabs: Hours, Clients, Revenue, Costs, Vendor Audits, Baseline, Dashboard | 2026-12-10 | Confidential | KPIs by Offer (DEC-ME-026); Vendor motion measures and the 6-week review on 2027-01-21 (DEC-ME-052); OQ-011 baseline. No figures entered yet; dated totals are added here when a decision cites them. |
| EV-015 | "Loyalty Program"; "Mercurius_Harbor_Club_Loyalty_Guide"; "Mercurius_Loyalty_Program_Full_Deck"; "Project Helios Pricing"; "Project Helios- Founders Value Offer"; "Ai Features Roadmap"; "MERCURIUS SOLUTIONS: AI FEATURES GAP ANALYSIS & ENHANCEMENT REPORT" | 2026-12-09 | Internal | Historical proposals for ME-04, ME-05, ME-10. Harbor Club and loyalty files are outdated and not product authority (DEC-ME-080). |

## Searches with no result

| ID | Search | Checked | Result |
|---|---|---|---|
| EV-014 | Local files and Google Drive for sales representative agreements, onboarding, Sales V1, commission ladders, residuals and Grok sales research | 2026-12-09 | None found. Founder confirmed none exist (DEC-ME-010). |
| EV-016 | Local repositories and Drive for "Mercurius Connect", "DNA Home", "Bid Desk", "Seven Star" | 2026-12-09 | None found. "Spiffy Clean Canz" appears only as a Marketplace vendor (DECISION-LOG). |
