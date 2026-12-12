# Mercurius Ecosystem

The company-level vocabulary shared across Mercurius divisions, products and operating systems. Product repositories keep their own glossaries for product-specific terms; where a term here differs from a product's meaning, the product's meaning governs inside that product.

## Company structure

**Mercurius**:
The company as a whole, operating one ecosystem of divisions, products and shared functions.

**Mercurius Solutions LLC**:
The legal entity that operates Mercurius: it signs contracts and holds accounts. Not the same as the Mercurius Solutions division.
_Avoid_: "Mercurius Solutions" alone when the legal entity is meant

**Division**:
One of the five strategic groupings of Mercurius products and services: Marketplace, Connect, Communities, Solutions, Tools. A division is not a legal entity, department, repository or infrastructure stack.
_Avoid_: Business unit, company, subsidiary

**Mercurius Marketplace**:
The division that is the central commerce and transaction engine for residential services: discovery, requests, quotes, bookings, payments and repeat bookings between consumers and vendors.

**Mercurius Connect**:
The homeowner-facing division and long-term product experience: property intelligence, proactive home management, maintenance and planning, connecting homeowners to the rest of Mercurius. The home, not the single service transaction, is its persistent object. Its first building blocks are Marketplace's My Home and consumer Credits. Replaces or evolves DNA Home and DNA Home Pro.
_Avoid_: DNA Home, DNA Home Pro, Harbor Club (outdated)

**Home Record**:
The persistent record of one home in Mercurius Connect: its services, Vendors, dates, equipment and warranties. It belongs to the home; the current homeowner controls it and may pass its history to a buyer at sale.
_Avoid_: Account, profile (for the home's record), DNA

**Smart Scan**:
A Mercurius Connect capability that identifies a home's equipment from phone photos of labels, model and serial numbers, barcodes or the item itself, and saves it to the Home Record. Not a standalone app. Proposed long-term parts: Asset Scan, Condition Scan, Project Scan (HYP-013).
_Avoid_: Scanner app, AI inspection (Inspect is a separate Tool)

**Mercurius Communities**:
The division for property and community management customers: HOAs, CAM managers, property managers, vacation-rental operators, rental owners and commercial property managers.

**Mercurius HOA**:
The first specialized product of Mercurius Communities, for Florida Chapter 720 homeowners' associations.

**Mercurius Bid Desk**:
The procurement Offer of Mercurius Communities: helping an association get, compare and choose Vendor bids. Mercurius HOA is its first implementation, and Mercurius Marketplace is one source of qualified Vendors. Inside Mercurius HOA, the workflow is called a Bid Request.
_Avoid_: Managed contract service, bid management, procurement platform

**Community Association Manager (CAM)**:
A licensed manager who runs an association's day-to-day business as its agent. Mercurius HOA calls this person the Manager.
_Avoid_: Property manager (a different Communities customer), admin

**Mercurius Solutions**:
The division (not the legal entity) selling business growth and technology services (for example SEO, Google Business Profile care, websites, managed advertising, custom software, AI integration).

**Mercurius Tools**:
The division of Modular Products, such as Route Tool, Quote Tool and Reimagine.

**Modular Product**:
A product that does one job very well (for example, quoting), sold on its own or in a bundle, then specialized for particular segments. It is narrow in the job it does, not in who it serves.
_Avoid_: Platform, suite, all-in-one

## Operating systems

**Mercurius Product System (MPS)**:
The authority for what a product is and must do: users, problems, outcomes, scope, rules, acceptance criteria.

**Mercurius Design System (MDS)**:
The authority for how a product looks and behaves to its users.

**Mercurius Technology System (MTS)**:
The authority for how a product is built, integrated, secured and operated.

**Mercurius Commercial System (MCS)**:
The authority for what Mercurius sells, at what price, through which channels, and on what economics.

**Mercurius SEO Playbook**:
Mercurius Solutions' framework for repeatable SEO delivery, research adoption, measurement, client case studies and profitability (DEC-ME-118). Separate from REA, which supplies research to it.
_Avoid_: SEO system, SEO standard

**Agents MD**:
A repository's `AGENTS.md`: the file an agent reads at the start of every session in that repository. Not a separate company-wide document.
_Avoid_: Agent standard, agents manual

## Research

**Reverse Engineering & Analysis (REA)**:
The company discipline that turns outside research on competitors, products and markets into independently engineered, evidence-backed Mercurius improvements (DEC-ME-114). It supplies evidence to MPS, MDS, MTS and MCS and decides nothing itself.
_Avoid_: Competitive intel (alone), teardown (for the discipline as a whole)

**REA Investigation**:
One piece of REA research with a stable `REA-INV-` ID, a depth (Level 1, 2 or 3) and the dimensions it covers.
_Avoid_: Study, report (for the record as a whole)

**Opportunity**:
A possible Mercurius improvement drawn from an REA Investigation, with a stable `REA-OPP-` ID and a score. Not scope and not a commitment.
_Avoid_: Feature request, backlog item

**Promotion**:
The founder's decision that an Opportunity may enter discovery in the repository that owns it. It does not authorize a specification, build, price or launch.
_Avoid_: Approval (for implementation), greenlight

## Commercial

**Anchor Customer**:
The customer segment Mercurius sells to first in a given year, and whose needs win when they conflict with another segment's. Other segments are still served.
_Avoid_: Target market, ICP

**Vendor**:
A home-service business that sells residential services to consumers or associations. Inside a product, that product's own definition governs.
_Avoid_: Provider, contractor, pro

**Commercial Product Record**:
The commercial definition of one sellable product or service: identity, customer and value, offering, economics, delivery and governance, and performance. Distinct from an engineering specification and from marketing copy.
_Avoid_: Product spec, SKU sheet

**Offer Catalog**:
Everything Mercurius sells, across all five divisions, each Offer with its Commercial Product Record. The "unified catalog".
_Avoid_: Catalog (alone), price list, service catalog

**Service Catalog**:
Mercurius Marketplace's catalog of homeowner services that Vendors perform, with Vendor-set prices. Marketplace's own definition governs.
_Avoid_: Offer Catalog, catalog (alone)

**Offer**:
One line in the Offer Catalog: a Package, a Custom Engagement, a Tool subscription, or a bundle of them. Each Offer has a Commercial Product Record, and KPIs are measured per Offer.
_Avoid_: SKU, product (when meaning a catalog line)

**Package**:
A Solutions offer with a fixed scope, standard deliverables and a set price, sold the same way to every client.
_Avoid_: Plan, tier (unless naming a level within one Package)

**Founding Client**:
One of the first clients of a Package, who receives its draft scope while every hour is logged so the scope can be set from real data.
_Avoid_: Beta client, pilot client

**Custom Engagement**:
Solutions work scoped and priced for one client, such as custom sales work or custom workflows. It is offered alongside the Packages.
_Avoid_: Custom package, project (alone)

**Freelance Work**:
The founder's remote developer services sold on third-party platforms such as Fiverr and Upwork. Outside the Mercurius catalog; not a Solutions Offer.
_Avoid_: Solutions (for this work), Custom Engagement

**Sales Partner**:
An independent 1099 contractor who sells Mercurius Offers to Vendors and is paid commission on revenue collected from the clients they bring. Not an employee and not an account manager.
_Avoid_: Sales rep, account manager, agent (an agent is an AI agent)

**Book of Business**:
The clients a Sales Partner originated. The partner earns commission on every Offer those clients buy and on their Marketplace activation; Mercurius owns the client contract, delivery, support and billing. Keeping in touch with the book is the partner's choice, never a duty.
_Avoid_: Accounts, portfolio, territory

**House Account**:
A Vendor or client Mercurius already has a relationship with, which is not open to Sales Partners unless the founder assigns it.
_Avoid_: Protected lead, company account

**Platform Fee**:
On Mercurius Marketplace, the percentage of a booking's final service subtotal that Mercurius keeps, stamped on each booking.
_Avoid_: Commission (in customer-facing use), take rate

**Referral Fee**:
In Mercurius HOA, the percentage of a signed contract's first-year value that a referred Vendor pays Mercurius when selected. Never paid from Association funds.
_Avoid_: Managed contract fee, platform fee, commission
