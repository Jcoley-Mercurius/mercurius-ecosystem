# Decision register

Company-level decisions. Product-level decisions stay in each product's own decision log (see `AUTHORITY-MAP.md`).

Each entry: ID, date, status, the decision, why, and its source. Superseded entries stay, marked with what superseded them.

Sources: **Brief** = `sources/2026-12-09-master-initiative-brief-v3.md` (founder, 2026-12-09). **Session** = founder's instruction in the Claude Code session of 2026-12-09, quoted.

## Approved

| ID | Date | Decision | Why | Source |
|---|---|---|---|---|
| DEC-ME-001 | 2026-12-09 | Mercurius is one ecosystem with five divisions: Marketplace, Connect, Communities, Solutions, Tools, supported by shared sales, marketing, operations, finance, customer success and engineering. Divisions are not legal entities, departments, repositories or infrastructure stacks. | One customer relationship can span several products; separate structures would add overhead a bootstrapped company cannot carry. | Brief §3 |
| DEC-ME-002 | 2026-12-09 | Marketplace is the central commerce and transaction engine. Its roadmap and live commitments are protected; corporate discovery does not authorize a Marketplace rebuild. | Marketplace is the transaction layer the other divisions feed. | Brief §3, §5 |
| DEC-ME-003 | 2026-12-09 | Mercurius Connect is the consumer-facing name direction replacing or evolving DNA Home. Its responsibility is consumer acquisition, activation, retention and repeat commerce. | Consumers should use Mercurius for ongoing utility, not only when hiring a provider. | Brief §6 |
| DEC-ME-004 | 2026-12-09 | Customers can buy software and managed services together in bundles, and each individually. Internally, software, labor, infrastructure and AI costs and their margins stay distinguishable. | Easy buying without hiding different economics. | Brief §10 |
| DEC-ME-005 | 2026-12-09 | Every sellable product or service gets a Commercial Product Record. Its minimum fields are to be set in discovery (ME-10). Commercial readiness is never inferred from technical readiness alone. | One consistent commercial source for the catalog, Plan Builder, sales representatives and future agents. | Brief §11 |
| DEC-ME-006 | 2026-12-09 | The Mercurius Commercial System (MCS) is approved as a shared business operating framework alongside MPS, MDS and MTS. It is a set of standards, not a software platform. | Commercial decisions currently have no owning system. | Brief §12 |
| DEC-ME-007 | 2026-12-09 | Workspace initialization: local folder `~/projects/mercurius-ecosystem`; private repository `Jcoley-Mercurius/mercurius-ecosystem` with the first commit on `main`; GitHub Issues as the tracker with the five default triage labels; the GitHub Project is deferred until the first Wayfinder map exists and the token has `project` scope. | Minimal structure first; coordination tooling once there is work to coordinate. | Session: "Approve A through D." |
| DEC-ME-008 | 2026-12-09 | The company glossary is `CONTEXT.md`. | Matches the globally installed `domain-modeling` skill. Mercurius HOA uses `GLOSSARY.md` because of its vendored skill version (OQ-010). | Session: "confirm context MD is the glossary name" |
| DEC-ME-009 | 2026-12-09 | "Agents MD" means each repository's `AGENTS.md`, the file an agent reads at the start of every session. There is no separate company-wide Agents MD document. | Founder clarification. | Session: "Agent MD is just what the agent refers to when starting every session." |
| DEC-ME-010 | 2026-12-09 | No sales or compensation history exists. The Sales Partner Program (ME-11) is scoped from first principles; the Brief's references to earlier agreements, onboarding docs, Sales V1, commission ladders and Grok research describe nothing to reconcile. | Founder confirmation; consistent with the search of local files and Google Drive on 2026-12-09 (EV-014). | Session: "There is no sales and compensation history. We will need to scope that." |
| DEC-ME-011 | 2026-12-09 | Discovery does not authorize: changes to Marketplace `main` or any application repository; rewriting shared authorities; hosted database, infrastructure or deployment changes; authentication migration; shared runtime infrastructure; new consumer features; new application repositories; publishing catalog prices or compensation agreements; changing customer agreements; recruiting or hiring; financial commitments; product launches. Each needs separate explicit authorization. | Protect live delivery commitments while strategy is unsettled. | Brief §26 |
| DEC-ME-012 | 2026-12-09 | Grill Me sessions ask one question at a time, each with a recommended answer and its tradeoffs. | The founder's instruction overrides the `grilling` skill's default of asking every open question per round. | Brief §28 |

## Hypotheses (not decisions)

Working assumptions from the Brief. Each must be validated before it becomes a decision.

| ID | Hypothesis | Status note | Workstream |
|---|---|---|---|
| HYP-001 | Use a 10% residential commission for financial modeling. | Already **active policy** on the Marketplace: DEC-2026-067 (owner, 2026-11-23), 10% of the final service subtotal for bookings published after migration `20261201001000`, 5% with one valid promotion. Public booking is not open yet (EV-003). | ME-06, ME-14 |
| HYP-002 | Five free AI-generated estimates per month for Connect consumers. | AI cost, demand, accuracy and margin unvalidated. | ME-04, ME-05 |
| HYP-003 | HOA: first five accounts free in an introductory pilot, then $129 per month, setup fee under evaluation, managed contract fees about 2.5–3%. | Conflicts with Mercurius HOA decisions D-002, D-031, D-032, D-040 and legal item L-11 (OQ-002, OQ-003). | ME-07, ME-10 |
| HYP-004 | Solutions historical prices as starting points: GBP care $299/mo; SEO $299 / $799 / $1,499 per month; website about $800–$1,200; landing page $300; campaign testing setup $300. | Starting points only; not approved for future use. | ME-09, ME-10 |
| HYP-005 | Sales Partner pilot: two representatives in Southwest Florida over 90 days. | Compensation not to be set before catalog economics are validated; legal and tax review required before launch. | ME-11 |
| HYP-006 | $300,000 annual revenue in 2027. | An unvalidated ambition, not a forecast. | ME-14 |
| HYP-007 | The 15-stage Mercurius lifecycle (opportunity intake to shared-system improvements). | A proposed adaptation of the Matt Pocock workflow, not the original. | ME-17 |

## Superseded

None yet.

## Rejected

None yet.
