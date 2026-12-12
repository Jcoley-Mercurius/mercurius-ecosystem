# Mercurius Ecosystem

Corporate strategy, commercial governance and institutional memory for Mercurius.

**One ecosystem. Endless connections.**

This repository records what the company has decided, why, on what evidence, and what is still open, across five divisions: Marketplace, Connect, Communities, Solutions and Tools. It coordinates work across product repositories; it does not contain product code.

## What lives here

| File | Purpose |
|---|---|
| [`AGENTS.md`](AGENTS.md) | Instructions every agent reads at session start |
| [`AUTHORITY-MAP.md`](AUTHORITY-MAP.md) | Who owns which decisions, repository boundaries, pointers to MPS/MDS/MTS/MCS |
| [`CONTEXT.md`](CONTEXT.md) | Shared company vocabulary (glossary only) |
| [`registers/decisions.md`](registers/decisions.md) | Every company-level decision, its status and its reason |
| [`registers/evidence.md`](registers/evidence.md) | Sources that decisions and hypotheses rest on |
| [`registers/open-questions.md`](registers/open-questions.md) | Unresolved questions, who owns them, what they block |
| [`registers/workstreams.md`](registers/workstreams.md) | Strategic discovery workstreams ME-01 to ME-18 |
| [`research/`](research/) | Dated research inputs (none approved by being here) |
| [`research/reverse-engineering/`](research/reverse-engineering/) | REA Playbook, register, templates and investigations (DEC-ME-114) |
| [`sources/`](sources/) | Founder-supplied source documents, kept verbatim |
| [`docs/agents/`](docs/agents/) | Issue tracker, triage labels and glossary conventions for the workflow skills |

`docs/adr/` is created when the first architectural-scale decision needs one.

## What does not live here

- Product specifications, code, tests, migrations or deployments: those stay in each product repository.
- Copies of MPS, MDS, MTS or a repository's `AGENTS.md`: link to them instead.
- Secrets, credentials, customer personal data, or private client financials.

## Record statuses

Every decision and claim carries one status:

| Status | Meaning |
|---|---|
| **Approved** | The founder decided it. Cites the founder's statement and date. |
| **Active policy** | Approved and in force in a product or operation. |
| **Hypothesis** | A working assumption to be validated; not a commitment. |
| **Historical** | An earlier proposal kept for context; not in force. |
| **Verified evidence** | A fact checked against a named source on a named date. |
| **Rejected** | Considered and declined, with the reason. |
| **Deferred** | Deliberately postponed, with the trigger for revisiting. |
| **Open** | Unresolved; tracked in `registers/open-questions.md`. |

Superseded decisions are marked superseded and kept, never deleted.

## How work happens

Discovery runs through the Matt Pocock workflow skills (`/grill-with-docs`, `/wayfinder`, `/to-spec`, `/to-tickets`). Decisions reached in discovery are recorded here. Approved changes that affect a product become scoped issues and reviewed pull requests in that product's repository.
