# Authority map

Who decides what, and where the authoritative record lives. When two records conflict, stop and record the conflict in `registers/open-questions.md`; do not pick one silently.

Verified as of **2026-12-09**.

## What this repository owns

- Corporate vision, brand and division architecture.
- Cross-division commercial policy: catalog, packaging, Commercial Product Records, sales channels and sales compensation (the Mercurius Commercial System, MCS).
- Company financial framework, organizational roadmap, cross-product roadmap and coordination. The master roadmap is `roadmap/MASTER-ROADMAP.md` (DEC-ME-112, DEC-ME-113).
- The company glossary (`CONTEXT.md`) and the company decision, evidence and open-question registers.
- Company research records, including Reverse Engineering & Analysis (REA): `research/` and `research/reverse-engineering/` (DEC-ME-114). Product repositories may keep research about their own product; REA links to it rather than moving it.

## What it does not own

Each product repository keeps authority over its own MPS, MDS and MTS records, decision log, specifications, implementation, tests, migrations and releases. A company-level decision that changes a product becomes an issue and a reviewed pull request in that product's repository, approved under that repository's own rules.

## Operating systems

| System | Status | Where it lives |
|---|---|---|
| MPS | Established, per product | Skill: `home-school-haven/.agents/skills/mercurius-product-system` only (not installed globally). Records: each product's `mps/` |
| MDS | Established, per product | Skill: `~/.agents/skills/mercurius-design-system`. Records: each product's `mds/` |
| MTS | Established, per product | Skill: `~/.agents/skills/mercurius-technology-system`. Records: each product's `mts/` |
| MCS | **v0 approved** (DEC-ME-006, DEC-ME-087) | `mcs/MCS.md` in this repository (DEC-ME-086); whether it later becomes separately versioned is OQ-005. Commercial Product Records: `catalog/`, indexed by `catalog/README.md` (DEC-ME-048) |
| REA | **Established** (DEC-ME-114); Playbook v1.0 approved (DEC-ME-116) | `research/reverse-engineering/REA-PLAYBOOK.md`, register `REA-REGISTER.md`. Supplies evidence to MPS, MDS, MTS and MCS; decides nothing itself |
| SEO Playbook | **Approved** v0.1 Foundation Edition, 2026-12-08 (founder statement; DEC-ME-118); owned by Mercurius Solutions | Founder's ChatGPT "SEO Workflows and Research" workspace; canonical location pending (issue #10). REA supplies research to it and holds no SEO delivery authority |
| Agents MD | Established, per repository | Each repository's `AGENTS.md` (DEC-ME-009). Templates: `AGENTS-TEMPLATE.md` inside the MDS and MTS skills |

## Product repositories

All under GitHub account `Jcoley-Mercurius`.

| Division | Repository | Visibility | Local path | Authorities to read |
|---|---|---|---|---|
| Marketplace | `mercurius-marketplace-next` | **Public** | `~/projects/mercurius-marketplace-next` (read `origin/main`; about 25 worktrees hold stale copies) | `AGENTS.md`; `governance/OWNER-APPROVALS.md`, `governance/CONFIGURATION-DECISIONS.md`, `governance/DECISION-LOG.md`; `mps/PROPOSED-MPS.md`; `mds/DESIGN-SYSTEM-BLUEPRINT.md`; `mts/TECHNOLOGY-BLUEPRINT.md`; `roadmap/MERCURIUS-REBUILD-ROADMAP.md` |
| Marketplace (legacy) | `mercurius-marketplace` | Private | `~/projects/mercurius-marketplace` | Historical only |
| Communities | `mercurius-hoa` | **Public** | `~/mercurius-hoa` | `AGENTS.md`; `docs/product/decisions.md`; `docs/adr/`; `docs/legal/florida-720-sources.md`; Wayfinder map issue #3 |
| Tools | `mercurius-quote-tool` | Public | `~/projects/mercurius-quote` | `AGENTS.md` |
| Tools | `mercurius-quote` | Private | — | Earlier Quote Tool; status unverified |
| Tools | `mercurius-reimagine` | Public | `~/projects/mercurius-solutions` (folder name predates the division names) | `AGENTS.md` |
| Tools | Route Tool | — | — | No repository found (OQ-008) |
| Solutions | none | — | — | Working material in Google Drive (see `registers/evidence.md`) |

Because the Marketplace and HOA repositories are public, company strategy, pricing analysis and compensation material must never be copied into them.

## Coordination

- Tracker: GitHub Issues on this repository.
- The company-wide GitHub Project, **Mercurius Ecosystem Roadmap** (https://github.com/users/Jcoley-Mercurius/projects/1, private, linked to this repository), is a view of the Track B issues with a Horizon field matching the master roadmap. Created 2026-12-10 (DEC-ME-112, amending DEC-ME-007).
