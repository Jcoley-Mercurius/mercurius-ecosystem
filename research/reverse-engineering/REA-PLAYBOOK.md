# Mercurius Reverse Engineering & Analysis (REA) Playbook v1.1

**Status:** v1.0 approved as written, 2026-12-12 (DEC-ME-116). v1.1 brings §4.2, §7 and §10 into line with DEC-ME-117 and DEC-ME-118 (change log, §13). REA established by DEC-ME-114.
**Date:** 2026-12-12
**Authority:** DEC-ME-114 (discipline), DEC-ME-116 (v1.0 text), DEC-ME-117 and DEC-ME-118 (v1.1 changes). `registers/decisions.md` wins if this document differs from it (DEC-ME-106).
**Register:** [`REA-REGISTER.md`](REA-REGISTER.md). **Templates:** [`templates/`](templates/).

---

## 1. What REA is for

REA turns outside research into Mercurius improvements that are engineered independently and backed by evidence. It studies competitors, adjacent products and markets for all divisions: Marketplace, Communities (including Mercurius HOA), Connect, Solutions, Tools, and later products.

REA is a research discipline. It supplies evidence to the systems that already decide things; it does not replace them:

| Decides | Where | REA's role |
|---|---|---|
| What a product is and must do | That product's MPS (`AUTHORITY-MAP.md`) | Supplies findings and opportunities |
| How it looks and behaves | That product's MDS | Supplies interaction and accessibility patterns |
| How it is built | That product's MTS | Supplies integration and architecture patterns (public information only) |
| What Mercurius sells and at what price | MCS (`mcs/MCS.md`) and `catalog/` | Supplies pricing, packaging and positioning evidence |
| Company decisions | `registers/decisions.md` | Promotion is a founder decision recorded there (§7) |
| Sources | `registers/evidence.md` | Each REA report that a decision relies on gets one EV entry |

### What REA does not do

- **Copy features.** A competitor having something is never on its own a reason to build it. Every opportunity starts from a Mercurius customer problem (§6, "Reconstruct").
- **Expand products by default.** Most findings should end as "noted", "deferred" or "rejected". A high score does not authorize anything (§8).
- **Get into systems it has no right to.** No bypassing logins, paywalls, rate limits, technical protections or licence terms; no misrepresenting who we are; no creating accounts with false details; no scraping against a site's terms (§5.4).
- **Claim to know private architecture.** Competitor database schemas, private APIs, internal architecture and undisclosed business rules are never stated as fact. At most they are labelled inference or hypothesis (§5).
- **Change approved scope.** Research never changes an approved release, spec, price or agreement. Changes go through the owning repository's own process after promotion (DEC-ME-011).

## 2. Six dimensions of investigation

Dimensions are the **lenses**: what is being looked at. An investigation names the dimensions it covers; it need not cover all six.

| # | Dimension | Typical questions | Main destination |
|---|---|---|---|
| D1 | Competitive research and positioning | Who competes, for which customer, with what claim? Where are the gaps? | MCS, MPS |
| D2 | Design and user experience | How does the workflow feel? Where is friction? Accessibility? | MDS |
| D3 | Functional workflows and business rules | What steps, states, rules, exceptions and edge cases? | MPS |
| D4 | Technical architecture and integration patterns | What integrations, data flows and standards are publicly documented? | MTS |
| D5 | Commercial models and customer acquisition | How is it priced, packaged, sold, onboarded and retained? | MCS |
| D6 | Strategic differentiation and improvement | What should Mercurius do differently, and why would a customer choose it? | Promotion decision |

## 3. Three investigation depths

Depths are the **effort and evidence bar**: how far an investigation goes. Any depth can use any dimension.

| | Level 1: Rapid intelligence | Level 2: Functional investigation | Level 3: Strategic deep dive |
|---|---|---|---|
| **Scope** | One feature, announcement, release or emerging opportunity | One workflow, interface, business rule set, commercial mechanism or capability, across one or a few products | A product category, major competitor, market segment, architectural opportunity or ecosystem expansion decision |
| **Typical effort** | Up to about 1 hour | A few hours to 2 days | Several days or more, in phases |
| **Minimum evidence** | 1 official source (the vendor's own page, docs or release notes), dated | 3 or more sources; every key workflow claim backed by direct observation or official documentation; customer reports labelled as such | Everything in Level 2 for each key competitor (usually 4–6); customer-reported evidence from at least 2 independent channels; sourced demand or market evidence; a repository-aware check of the current Mercurius product |
| **Deliverable** | A row in the register with a 2–5 line note and sources; an opportunity record only if one is worth tracking | An investigation report (`templates/investigation.md`): workflow deconstruction, business rules and exceptions, evidence table, Mercurius reconstruction, scored opportunities | Everything in Level 2, plus competitor profiles, a product gap matrix, a scored opportunity portfolio, risks and gates, and a 1-page summary for the founder |
| **Review before "Reviewed"** | Not required | Citation spot-check by a second agent or the founder | Independent review (Codex or the founder) of evidence labels, scoring and gates |
| **Score** | Optional, marked provisional | Required for each opportunity | Required for each opportunity |

Start at the lowest depth that answers the question. A Level 1 note may lead to a Level 2 investigation; it does not become one by itself.

## 4. Lifecycle

```
Discover → Collect evidence → Deconstruct → Evaluate → Reconstruct for Mercurius → Gap analysis
   → Promotion decision → Engineering discovery → Implementation and validation → Measurement
```

| Step | What happens | Output |
|---|---|---|
| 1. Discover | A question, competitor, feature or signal is noticed | Register row, status **Discovered** |
| 2. Collect evidence | Sources gathered to the depth's bar (§3), labelled (§5) | Evidence table |
| 3. Deconstruct | The workflow, rules, exceptions and commercial mechanics broken into parts, observed facts kept apart from inference | Deconstruction section |
| 4. Evaluate | What works, what does not, for whom, and why, using customer-reported evidence where available | Evaluation section |
| 5. Reconstruct for Mercurius | Start from the Mercurius customer's problem; design an independent approach; record what is deliberately different | Proposed Mercurius solution, labelled as such |
| 6. Gap analysis | Compare against the current Mercurius product, read from the owning repository's `origin/main` | Gap matrix (`templates/gap-matrix.md`) |
| 7. Promotion decision | The founder promotes, defers or rejects each opportunity (§7) | Decision entry; register status |
| 8. Engineering discovery | In the owning repository: Grill Me, Wayfinder, prototype, per DEC-ME-103 | Product records in that repository |
| 9. Implementation and validation | In the owning repository, after its readiness gate (DEC-ME-104) | Product's own release acceptance |
| 10. Measurement | Did it work? Measured against the success measure set at promotion | Measurement record (`templates/measurement-retro.md`) |

Steps 1 to 7 happen in this repository. Steps 8 to 10 happen in the owning repository under its own rules; the REA register only links to them.

### 4.1 How this fits the approved six-stage lifecycle (DEC-ME-103)

REA does not add a second lifecycle. It is the research part of Stage 1 and hands off to the stages already approved.

| REA step | DEC-ME-103 stage | Workflow skills |
|---|---|---|
| 1–6 Discover to Gap analysis | 1. Discover | `research`, `grill-with-docs` or `grilling` |
| 7 Promotion decision | End of 1. Discover (founder decision, DEC-ME-107) | — |
| 8 Engineering discovery | 1. Discover (in the product repository), 2. Map, 3. Validate | `grill-with-docs`, `wayfinder`, `prototype` |
| Specification | 4. Specify | `to-spec`, `to-tickets`, `triage` |
| 9 Implementation and validation | 5. Build (readiness gate first, DEC-ME-104) | `implement`, `tdd`, `code-review` |
| 10 Measurement and retrospective | 6. Measure and improve | KPI spreadsheet, `retro`, `[OS]` issues (DEC-ME-089) |

As DEC-ME-103 says, small changes skip what they do not need. A Level 1 finding that leads to a one-line copy fix in a product goes straight to that product's tracker after promotion.

### 4.2 Statuses

Investigations use the first three statuses, plus Deferred and Rejected. Opportunities use all nine.

| Status | Meaning | Who sets it |
|---|---|---|
| **Discovered** | Recorded; no evidence collected yet | Any agent |
| **Investigating** | Evidence being collected or analysed | Any agent |
| **Reviewed** | Evidence meets the depth's bar and has passed the review in §3; ready for a promotion decision. Not a decision | Reviewer (§3) |
| **Promoted** | The founder authorized it to enter discovery in the owning repository. **Not authorization to implement** | Founder only (§7) |
| **Deferred** | Postponed by the founder, with the trigger for revisiting | Founder only |
| **Rejected** | Declined by the founder, with the reason | Founder only |
| **Specified** | An approved specification exists in the owning repository (linked) | Mirrors the owning repository |
| **Implemented** | Accepted under the owning repository's release acceptance (linked) | Mirrors the owning repository |
| **Measured** | Measured against its success measure; measurement record written | Any agent, from data the founder holds |

**Evidence recovery pending** is a flag, not a status: a report is referred to somewhere but its contents are not available in any record we can read. Its contents are never assumed or summarized from memory; the register lists what is pending and what would recover it.

The owning repository is authoritative for Specified and Implemented; the register only mirrors them by link.

**Merged into REA-…** marks a register row found to duplicate another record. No separate record is kept, and the ID is never reused (founder direction, 2026-12-12, EV-036).

## 5. Evidence standards

### 5.1 Evidence classes

Every consequential finding carries one class. A finding is consequential if a score, a gap, a recommendation or a decision depends on it.

| Code | Class | What counts | Can support |
|---|---|---|---|
| **OBS** | Directly observed | Seen working: a public demo or sample site, a free tool used as intended, a public sample output, help-centre screenshots that were opened, a sign-up page read but not submitted | Any finding |
| **DOC** | Officially documented | The vendor's own documentation, help centre text, API docs, terms, pricing page, release notes, filings | Any finding; note it is not seen working |
| **MKT** | Vendor marketing claim | Marketing copy, feature lists, mock-ups, sales decks | Weak support; never alone for a key claim at Level 2 or 3 |
| **CUS** | Customer-reported | Reviews (G2, Capterra, app stores), forums, communities, case studies, interviews | Pain points and satisfaction; label sample size and channel |
| **INF** | Reasonable inference | A conclusion drawn from labelled evidence, with the reasoning written down | Hypotheses and design; never a "verified" claim |
| **HYP** | Unverified hypothesis | A guess to be tested, including anything about private architecture or undisclosed rules | Nothing on its own |
| **MER** | Independently proposed Mercurius solution | Our own design, written after the evidence | Opportunities; always labelled as ours |
| **NF** | Not found | Looked for on the sources read and not found. It does not mean the product lacks it | Gap candidates, carefully |

**Crosswalk to Mercurius HOA's labels** (HOA D-256, used in HOA research): HOA's **DD** = OBS; HOA's **VC** = DOC or MKT (REA splits documentation from marketing); HOA's **NF** = NF. HOA research keeps its own labels; REA reads them through this crosswalk without relabelling HOA's records.

### 5.2 What every source records

Each row in an evidence table records: source URL or location; publisher; publication or last-updated date where shown; **research date** (the day it was read); class (§5.1); what it shows; confidence (**High**, **Medium**, **Low**); limitations (excerpt only, region, plan level, possibly outdated); and any artifact (screenshot path, sample file). Artifacts are stored only if they contain no personal data and their licence allows it.

### 5.3 Confidence

- **High:** OBS, or DOC confirmed by a second independent source, read within the freshness window.
- **Medium:** a single DOC source, or consistent CUS reports from 2 or more channels.
- **Low:** MKT only, a single CUS report, an excerpt, or anything older than the freshness window.

### 5.4 Ethical and legal limits

- Public information only. No bypassing authentication, access restrictions, paywalls, rate limits or licence terms.
- No trial or demo account unless the founder authorizes that specific one, under Mercurius's real identity, used within the product's terms. Without that, forms are read, never submitted (as HOA research already does).
- No copying of a competitor's copy, images, code, or distinctive interface; describe what it does, then design our own. Respect trademarks (DEC-ME-110 is an example of checking names).
- Customer reports are paraphrased; no reviewer names or personal details are stored.
- No customer personal data, client financials or credentials in any REA record (`AGENTS.md`).
- Research briefs handed to outside tools (for example the ChatGPT REA project, §11) carry no customer personal data, client financials or credentials.

### 5.5 Freshness

DEC-ME-106 applies: outside-market evidence older than 90 days, and evidence about another Mercurius repository or a hosted service older than 30 days, is re-checked before a new decision relies on it, and its date is updated.

## 6. Reconstruct, don't copy

Every opportunity record answers these before it can be scored:

1. **Customer problem.** Which Mercurius customer (`CONTEXT.md`) has this problem, and what evidence says so (CUS, our own data)?
2. **Why it matters to Mercurius.** Which approved direction does it serve (cite DEC-ME IDs)?
3. **Independent approach.** How would Mercurius solve it, designed from the problem, not from the competitor's screen?
4. **Deliberate differences.** What we do differently, and why a customer would choose Mercurius.
5. **What we will not do.** Parts of the competitor's approach we reject, and why.
6. **Fit with existing decisions.** Does it fit the integration principle and rule of two (DEC-ME-101), the data-ownership map (DEC-ME-102), the brand (DEC-ME-108) and the product's approved scope?

## 7. Promotion

**Promotion** means the founder authorizes an opportunity to enter discovery in the owning repository. It does not authorize a specification, implementation, price, launch, hire or spend (DEC-ME-011, DEC-ME-107).

- An agent prepares a **promotion request** (`templates/promotion-request.md`) for each opportunity at **Reviewed**: summary, score, evidence, gates, the owning repository, the first discovery step and the success measure.
- The founder decides: promote, defer (with trigger) or reject (with reason).
- **Recording (DEC-ME-117):** each formal promotion, deferral or rejection is a `DEC-ME-` entry in `registers/decisions.md` under its existing conventions: next number, the founder's quoted statement and date, the `REA-INV-` and `REA-OPP-` IDs, and no research content repeated. Routine findings and recommendations get no DEC-ME entry until the founder decides them. The REA register links the entry; deferred and rejected opportunities stay visible there.
- Product-level approvals that follow a promotion stay in the owning repository's own record (for example Marketplace `governance/OWNER-APPROVALS.md`; HOA `docs/product/decisions.md`).
- After promotion, the owning repository gets an issue under its own rules, linking back to the opportunity record. Its contents follow §9 (public repositories never receive company strategy, pricing analysis or compensation material).

## 8. Opportunity scoring

### 8.1 Scorecard

| Criterion | Weight | 1 means | 5 means |
|---|---|---|---|
| Customer value | 25% | Nice to have for few customers | Removes a frequent, costly problem for the Anchor Customer or a ranked segment (DEC-ME-111) |
| Strategic ecosystem alignment | 20% | Unrelated to approved direction | Directly serves approved decisions and feeds Marketplace or another division |
| Revenue potential | 15% | No credible revenue path | Clear, evidenced revenue path within the planning horizon |
| Competitive differentiation | 15% | Parity at best; widely available | Rare, hard to copy, and something customers say they want |
| Cross-product reusability | 15% | Useful in one place only | A second product has a validated need now (rule of two, DEC-ME-101) |
| Implementation feasibility | 10% | Large build, new infrastructure, or blocked | Small, within existing architecture, confirmed by a repository-aware check |

**Score** = Σ (rating ÷ 5 × weight), giving 20 to 100.

| Score | Interpretation |
|---|---|
| 80–100 | Priority candidate |
| 65–79 | Investigate further |
| 50–64 | Defer or reassess |
| Below 50 | Low priority |

### 8.2 Scoring rules

- Each rating cites the evidence IDs or sources behind it. A rating with no evidence is marked **provisional**; an opportunity with any provisional rating cannot be presented as a Priority candidate.
- Feasibility is rated only after a repository-aware check of the owning repository's `origin/main` (§11, Claude's role). Until then it is provisional.
- Reusability above 3 needs a second product's **validated** need, not a possible one (DEC-ME-101).
- **Gates override scores.** A legal, security, privacy, architectural, commercial or founder-authorization gate blocks an opportunity whatever its score. Examples already on record: Florida counsel review before a live HOA pilot (DEC-ME-014, HOA L-11); Marketplace's roadmap and R1 protected (DEC-ME-002, DEC-ME-021); the Quote Tool gate (DEC-ME-022); no price without founder approval (DEC-ME-107).
- Scores rank opportunities for the founder's attention. They never decide.

## 9. Where records live, and what crosses repository lines

```
research/reverse-engineering/
├── REA-PLAYBOOK.md          this document
├── REA-REGISTER.md          the index: every investigation and opportunity, with status
├── templates/               one template per record type
├── investigations/          REA-INV-NNN-<slug>.md: briefs and reports (created as needed)
├── competitors/             REA-CMP-NNN-<slug>.md: competitor profiles (created as needed)
├── opportunities/           REA-OPP-NNN-<slug>.md: opportunity records (created as needed)
└── measurements/            REA-MSR-NNN-<slug>.md: measurement and retrospective records (created as needed)
```

Gap matrices and promotion requests are sections of, or attachments to, their investigation or opportunity, so they do not get a top-level folder. Folders are created when their first record is written.

**Identifiers** are stable and never reused: `REA-INV-NNN` (investigation), `REA-CMP-NNN` (competitor profile), `REA-OPP-NNN` (opportunity), `REA-MSR-NNN` (measurement). Existing identifiers (EV-, OQ-, DEC-ME-, product issue numbers, HOA `D-` entries) are kept and cross-referenced, never renamed.

**One authoritative record.** Each investigation's report lives here once. Product repositories link to it rather than copy it.

**Public repositories.** Marketplace and Mercurius HOA are public (`AUTHORITY-MAP.md`). Company strategy, pricing analysis, positioning, scores and compensation material stay in this private repository. What a product repository receives after promotion is a product-level issue: the customer problem, the behaviour wanted and public sources. Product repositories may run their own research for their own purposes (Mercurius HOA's #125 comparison is an example); REA links to it and does not move it.

**Evidence register.** `registers/evidence.md` stays the single evidence register. An REA report gets one EV entry when a decision relies on it, as the existing `research/` files do (EV-022, EV-026). Individual sources stay in the report's own evidence table.

## 10. Supplying the operating systems

| System | REA supplies | How it gets there |
|---|---|---|
| **MPS** (per product) | Product opportunities, requirements evidence, roadmap inputs | After promotion: an issue in the product repository; the product's MPS process decides |
| **MDS** (per product) | Interaction patterns, accessibility observations, design improvements | Same, labelled D2; never a copied interface |
| **MTS** (per product) | Publicly documented integration patterns, standards, technical requirements | Same, labelled D4; never claims about private architecture |
| **MCS** (`mcs/MCS.md`) | Pricing, packaging, positioning, sales and retention evidence | A promotion or MCS decision in `registers/decisions.md`; the MCS section is updated in the same commit (DEC-ME-086). No price changes without the founder's quoted approval |
| **Mercurius SEO Playbook** (Mercurius Solutions, v0.1 Foundation Edition, DEC-ME-118) | Relevant marketing and search research | Findings tagged `seo` in the register are offered to the SEO Playbook's owner. REA holds no SEO delivery authority. Its canonical location is pending (issue #10); until then the handoff is to the founder |
| **`AGENTS.md`** (this repository; product repositories by their own change) | How agents handle research, authority and evidence | This repository's `AGENTS.md` points here. A product repository adds a pointer only by a separate change in that repository |
| **Operating-system gaps** | A gap or conflict in MPS, MDS, MTS or MCS found during research | An `[OS] <system>: <gap>` issue in this repository (DEC-ME-089) |

## 11. Who does what

This is the preferred operating model. It does not make any stage depend on one tool; any capable agent may do a step if the founder chooses.

| Participant | Role in REA |
|---|---|
| **ChatGPT** (dedicated REA project) | External research, competitor analysis, workflow deconstruction, strategic synthesis, proposed improvements. Its output becomes a record only when committed here |
| **Claude** (Claude Code) | Repository inspection, registering and checking research, repository-aware gap analysis and feasibility, engineering discovery, specifications, and implementation once authorized |
| **Codex** | Independent review of architecture, security, implementation and regressions; independent review of Level 3 reports before Reviewed |
| **GitHub** | The authoritative record: this repository's files, decisions and issues; product repositories' specifications and issues; traceability between them |
| **Founder** | Prioritization, commercial decisions, promotion, and authorization of implementation (DEC-ME-107) |

### 11.1 Bringing outside research in

1. The founder (or an agent at the founder's request) commits the report under `investigations/` using the investigation template, or Claude converts a pasted report into it.
2. Claude checks it against §5: every consequential finding labelled; no private-architecture claim stated as fact; sources dated; no personal data. Gaps are listed in the report's **Review notes**, not silently fixed.
3. Claude runs the repository-aware gap analysis against the owning repository's `origin/main`.
4. Review per §3; status moves to **Reviewed**; promotion requests are drafted.

## 12. Measurement and retrospectives

Each promoted opportunity names one success measure and how it is read (usually from the private KPI spreadsheet, DEC-ME-030, or the product's own analytics). After implementation, a measurement record (`templates/measurement-retro.md`) states the result, what the research got right or wrong, and any change to this playbook. Figures stay in the spreadsheet; the record cites dated totals only, as EV entries.

Once a quarter, alongside the `[OS]` review from April 2027 (DEC-ME-089), the founder may review the register: stale investigations, scoring accuracy against measured results, and weights.

## 13. Changing this playbook

Changes are proposed as a pull request or `[OS]` issue and take effect when the founder approves them in a recorded decision. Version numbers follow the approval: v1.0 on approval of this text, v1.1 and so on after.

| Version | Date | Change | Authority |
|---|---|---|---|
| 1.0 | 2026-12-12 | First approved text | DEC-ME-116 |
| 1.1 | 2026-12-12 | §7: promotion records settled. §10: SEO Playbook identified as a separate Mercurius Solutions framework. §4.2: "Merged into" marker for duplicate register rows | DEC-ME-117, DEC-ME-118; founder direction in EV-036 |
