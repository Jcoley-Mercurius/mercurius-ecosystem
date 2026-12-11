# Strategic discovery workstreams

Discovery initiatives, not approved implementation work. A workstream produces decisions, recorded in `registers/decisions.md`; any resulting product change goes to that product's repository.

No earlier ME-numbered workstreams were found on 2026-12-09, so there is nothing to trace back to. Related product-level work is referenced in each row.

Status values: **Not started**, **Seeded** (inputs gathered), **In discovery**, **Validating** (discovery done for now; waiting on evidence from Track B), **Decided**, **Deferred** (DEC-ME-060).

**Track** (DEC-ME-059): **A** = corporate discovery in Grill Me sessions; **B** = commercial execution and validation, tracked as `[Track B]` GitHub Issues. A decided individual record does not close a workstream; a workstream closes when its **Close when** criterion is met.

## Sequence

Confirmed by the founder on 2026-12-09 (DEC-ME-031); order after the commercial core amended on 2026-12-10 (DEC-ME-061).

| Step | Workstreams | Why this order |
|---|---|---|
| 1. Direction | ME-02, ME-01, ME-14 (baseline only: fill the private KPI spreadsheet, DEC-ME-030; created 2026-12-10, EV-024; figures pending, OQ-011) | Segment choice and the revenue baseline shape everything else. Mostly decided on 2026-12-09. |
| 2. Commercial core | ME-09, ME-10, ME-12 | Catalog and economics first. Decided for the Solutions Packages; now **Validating** through Track B. |
| 3. Sales Partner Program | ME-11 | Design decided 2026-12-10 (DEC-ME-062 to DEC-ME-077); now **Validating**: rates, partner agreement and legal and tax review wait for the gate (DEC-ME-062). |
| 4. Consumer direction | ME-04 | Direction and stages decided 2026-12-10 (DEC-ME-078 to DEC-ME-085); now **Validating**: Stage 1 opens after R1 (DEC-ME-085). |
| 5. Commercial System | ME-16, starting with MCS v0 | MCS v0 approved 2026-12-10 (DEC-ME-087); now **Validating**: `[OS]` issues reviewed quarterly from April 2027, MCS v1 after 2027-01-21 (DEC-ME-089). |
| 6. Finance and organization | ME-14, ME-13 | ME-14 structure, bootstrap rule, margin target, capacity and R1 assumptions decided 2026-12-10 (DEC-ME-090 to DEC-ME-095); **Validating** until the Baseline is entered and the Model tab is built (issue #7). ME-13 stages, contractor trigger, readiness tests and likely first role decided 2026-12-10 (DEC-ME-096 to DEC-ME-098); **Decided** (close criterion met); revisited when a stage gate is reached. No hiring. |
| 7. Intelligence, platform, workflow, memory | ME-05, ME-15, ME-17, ME-18 | ME-05 and ME-15 follow ME-04 and ME-08 direction. |
| 8. Close and synthesize | ME-01, ME-02, then ME-03 | ME-01 and ME-02 decided 2026-12-10 (DEC-ME-108 to DEC-ME-111); ME-03 roadmap approved (DEC-ME-113) and GitHub Project created 2026-12-10; **Decided**. |
| Alongside (in their own repositories) | ME-06 (Marketplace Phases 7–9), ME-07 (HOA release, demo pilot, Lee County scoping), ME-08 (Quote Tool reassessment) | Already committed engineering; they do not wait for a step. |
| Alongside (Track B) | Vendor motion, Founding Clients, delivery | Runs throughout; 6-week review 2027-01-21 (DEC-ME-052). |

## Register

| ID | Workstream | Track | Status | Depends on | Close when | Inputs and related records |
|---|---|---|---|---|---|---|
| ME-01 | Corporate vision and brand architecture | A | Decided | — | Brand and product architecture decided, including how products are presented (OQ-021, OQ-024, OQ-020) | DEC-ME-001, 003, 029, DEC-ME-108 (one brand), DEC-ME-109 (Solutions name internal), DEC-ME-110 (Reimagine codename); EV-019, EV-020; OQ-020, OQ-021, OQ-024 (all closed) |
| ME-02 | Customer segments and market opportunities | A | Decided | — | 2027 secondary segments ranked after the Anchor Customer | DEC-ME-013, DEC-ME-025, DEC-ME-027, DEC-ME-051, DEC-ME-055, DEC-ME-111 (2027 segment order); HYP-014 |
| ME-03 | Expansion and strategic roadmap | A | Decided | All others | Master roadmap approved; GitHub Project created once the `project` scope is added (DEC-ME-112) | DEC-ME-112 (roadmap form), DEC-ME-113 (roadmap approved); `roadmap/MASTER-ROADMAP.md`; EV-003 (R0/R1/R2 gates) |
| ME-04 | Mercurius Connect and consumer retention | A | Validating | ME-02 | Connect strategy and roadmap decided, including OQ-001 | DEC-ME-003, HYP-013 (Smart Scan direction), DEC-ME-061 (discovery now), DEC-ME-078 (direction), DEC-ME-079 (monetization principle), DEC-ME-080 (Harbor Club disregarded), DEC-ME-081 (first reason to return), DEC-ME-082 (first homeowners), DEC-ME-083 (home record principle), DEC-ME-084 (success measure), DEC-ME-085 (stages); OQ-033, OQ-034; EV-027; HYP-002, HYP-012; OQ-001 (closed); EV-015, EV-025 |
| ME-05 | Proactive intelligence and Smart Scan | A | Decided | ME-04 | Smart Scan direction and a validation experiment decided | DEC-ME-085 (Stage 2 pilot), DEC-ME-099 (first job: data-plate scan), DEC-ME-100 (concierge test); HYP-002, HYP-012, HYP-013 (long-term direction) |
| ME-06 | Marketplace commerce | A, B | Seeded | ME-02 | Marketplace's role in catalog, finance and Connect recorded; R1 reached in its own repository | DEC-ME-002; HYP-001; EV-002 to EV-006; OQ-012 |
| ME-07 | Mercurius Communities | A, B | In discovery | ME-02, ME-10 | Demo pilot results in; HOA price, Referral Fee and counsel review settled for a live pilot | DEC-ME-014, DEC-ME-016, DEC-ME-028, DEC-ME-054; HYP-010; HYP-003; OQ-002, OQ-014 to OQ-017, OQ-023; EV-008 to EV-010 |
| ME-08 | Tools and software portfolio | A, B | Seeded | ME-02 | Tools portfolio and roadmap decided; Quote Tool sellable at R1 | DEC-ME-015, DEC-ME-016, DEC-ME-018 to DEC-ME-022, DEC-ME-025, DEC-ME-027, DEC-ME-053 (DEC-ME-017 superseded); HYP-008; EV-011, EV-017, EV-018; OQ-008, OQ-020 |
| ME-09 | Solutions and unified commercial catalog | B | Validating | ME-02 | Custom software and AI automation record approved; client cap set (OQ-022) | DEC-ME-004, DEC-ME-015, DEC-ME-023, DEC-ME-024, DEC-ME-032 to DEC-ME-039, DEC-ME-047, DEC-ME-053; EV-021; OQ-022, OQ-025, OQ-026; HYP-004; OQ-007; EV-012 |
| ME-10 | Pricing, packaging and Commercial Product Records | B | Validating | ME-09, ME-14 | Founding Client hours logged and Package prices re-checked (DEC-ME-044) | DEC-ME-005, DEC-ME-040 to DEC-ME-049, DEC-ME-056, DEC-ME-057; catalog/README.md; EV-022; EV-004, EV-006 |
| ME-11 | Sales Partner Program | A, B | Validating | ME-09, ME-10, ME-14 | Program design approved, legal and tax review done, gate met (DEC-ME-062) | DEC-ME-010 (no history; scope from scratch), DEC-ME-062 (design now, recruitment at the gate), DEC-ME-063 (what partners sell), DEC-ME-064 (pay structure), DEC-ME-065 (activation bonus), DEC-ME-066 (Book of Business), DEC-ME-067 (book lasts while active), DEC-ME-068 (attribution), DEC-ME-069 (hold and recovery), DEC-ME-070 (pilot shape), DEC-ME-071 (recruitment profile), DEC-ME-072 (selling rules), DEC-ME-073 (commission timing), DEC-ME-074 (Custom Engagement referrals), DEC-ME-075 (handoff), DEC-ME-076 (training), DEC-ME-077 (pilot tools); OQ-032; OQ-031; EV-026; OQ-030; OQ-029; OQ-028; DEC-ME-031 (after the commercial core), DEC-ME-043 and DEC-ME-046 (partners cannot waive minimums or discount), DEC-ME-048 (sales-facing view), DEC-ME-052 (6-week data); HYP-005, HYP-009, HYP-011 |
| ME-12 | Go-to-market and distribution | B | Validating | ME-02, ME-09 | 6-week review held (2027-01-21) and the motion kept, changed or stopped | DEC-ME-050 to DEC-ME-055, DEC-ME-058; EV-013, EV-023, EV-024; OQ-027 |
| ME-13 | Organizational structure and staffing | A | Decided | ME-14 | Organizational roadmap with hiring-readiness criteria approved | DEC-ME-096 (first capacity: delivery contractors), DEC-ME-097 (first-employee readiness), DEC-ME-098 (stages and likely first role); HYP-011 |
| ME-14 | Finance, unit economics and bootstrap strategy | A, B | Validating | — | Baseline entered; conservative, base and aggressive models approved | DEC-ME-025, DEC-ME-026 (KPIs), DEC-ME-030 (where numbers live), DEC-ME-090 (model structure), DEC-ME-091 (bootstrap rule), DEC-ME-092 (Package margin target), DEC-ME-093 (delivery capacity), DEC-ME-094 (Freelance Work occasional), DEC-ME-095 (R1 assumption); EV-029; OQ-035; EV-024 (KPI spreadsheet); HYP-001, HYP-006; OQ-011, OQ-012, OQ-022 (closed), OQ-025 (closed) |
| ME-15 | Shared platform and integration architecture | A | Decided | ME-04, ME-07, ME-08 | Integration principles and a data-ownership map approved | DEC-ME-101 (integration principle), DEC-ME-102 (data-ownership map); EV-009 (HOA does not book through Marketplace) |
| ME-16 | MPS, MDS, MTS and MCS evolution | A, B | Validating | ME-10 | MCS v0 approved; MPS, MDS and MTS improvement backlogs agreed | DEC-ME-006, DEC-ME-061 (MCS v0 next after ME-04), DEC-ME-086 (MCS v0 form, `mcs/MCS.md`), DEC-ME-087 (MCS v0 approved), DEC-ME-088 (MPS skill global), DEC-ME-089 (improvement process); EV-028; MCS parts already decided: DEC-ME-045 (record fields), DEC-ME-046 (discount authority), DEC-ME-048 (where records live), DEC-ME-049 (readiness); OQ-005, OQ-009 (closed) |
| ME-17 | Agents MD and Matt Pocock workflow integration | A | Decided | — | Agents MD and workflow decisions recorded (HYP-007, OQ-010) | DEC-ME-008, 009, 012, DEC-ME-103 (six-stage lifecycle), DEC-ME-104 (readiness gate), DEC-ME-105 (no forced migration); HYP-007 (superseded); OQ-010 (closed); EV-030 |
| ME-18 | Institutional memory and future agentic systems | A | Decided | — | Institutional memory and agentic-readiness framework approved | This repository's structure (DEC-ME-007); DEC-ME-106 (memory rules), DEC-ME-107 (agents propose, founder approves) |
