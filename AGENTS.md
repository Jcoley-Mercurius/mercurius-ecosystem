# Mercurius Ecosystem

Company-level strategy, commercial policy and cross-product coordination for Mercurius. Not a code repository.

## Before you propose anything

- Read `AUTHORITY-MAP.md` to see which repository owns the topic. Product behaviour, specs, prices inside a product, and deployments are owned by that product's repository, not by this one.
- Read `registers/decisions.md`. Only **Approved** and **Active policy** entries are settled. Present everything else as a proposal or hypothesis.
- Use the vocabulary in `CONTEXT.md`.

## Rules

- Only the founder approves. An entry marked Approved quotes the founder's statement and its date. Never mark a price, discount, compensation term, contract term or financial commitment Approved without that.
- Cite sources. A claim of fact gets an entry in `registers/evidence.md` with location and verification date.
- Link to other authorities; never copy them here.
- Read Mercurius Marketplace authorities from `origin/main` of `mercurius-marketplace-next`, never from a worktree under `~/projects`.
- Do not modify any other repository, hosted service, database, deployment, price, agreement or GitHub resource outside this repository without separate explicit founder authorization.
- No secrets, credentials, customer personal data or private client financials in this repository.
- Record superseded decisions as superseded; do not delete them.
- Agents propose; the founder approves. Draft records freely, but commit or push only when the founder asks, and never act alone on pricing, contracts, compensation, financial commitments, production systems, other repositories or outside communication (DEC-ME-107).

## Research (REA, DEC-ME-114)

- Competitive, market and product research follows `research/reverse-engineering/REA-PLAYBOOK.md` (v1.0, approved by DEC-ME-116) and is indexed in `research/reverse-engineering/REA-REGISTER.md`. Check the register before starting research, so nothing is duplicated.
- Label every consequential finding with its evidence class (Playbook §5). Never state a competitor's private architecture, schema, APIs or undisclosed rules as fact. Public information only; no bypassing logins, paywalls or licence terms.
- A score never authorizes anything. Promotion is the founder's decision and authorizes discovery only, not implementation (DEC-ME-011, DEC-ME-107).
- Strategy, pricing analysis and scores stay here. A public product repository receives only a product-level issue after promotion.

## Memory rules (DEC-ME-106)

- **Freshness.** Before a new decision relies on evidence, re-check it if it is older than 30 days and concerns another repository or a hosted service, or older than 90 days and concerns the outside market. Update its "Checked" date when you do.
- **Conflicts.** A product's own repository wins on that product (`AUTHORITY-MAP.md`). Inside this repository, `registers/decisions.md` wins over `mcs/MCS.md`, `catalog/` and `CONTEXT.md`. A newer decision wins over an older one only if it explicitly amends or supersedes it. Record any other conflict as an open question for the founder; never resolve it silently.
- **Size.** Keep each register as one file until it can no longer be read in a single pass (about 150 KB). Then split the Approved decisions by year (`registers/decisions-2026.md`, and so on) without changing any ID.

## Agent skills

### Issue tracker

GitHub Issues on `Jcoley-Mercurius/mercurius-ecosystem`. See `docs/agents/issue-tracker.md`.

### Triage labels

The five default triage roles, label string equal to role name. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `CONTEXT.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.
