# Elite Organic — E-Commerce Infrastructure Proposal Webpage

## Implementation approach

Build a static, responsive, single-page proposal website that preserves the full 12-page source proposal while translating specialist language into client-readable explanations. The page will use semantic HTML sections with anchored navigation, a sticky proposal rail, responsive data tables, accessible status badges, and progressive visual emphasis for critical findings, package decisions, and commercial terms. No backend, authentication, checkout, or database is needed for this proposal presentation.

The site will run as a static document on the managed Preview runtime. Uploaded brand assets will be copied into `public/brand/` and used directly in the header, proposal cover, package cards, and footer. The static route manifest will declare `/` as the only page route.

## Project structure

- `index.html` — complete proposal content, semantic sections, tables, callouts, and navigation.
- `styles.css` — responsive visual system, shared brand palette, print styles, table layouts, accessibility states, and motion rules.
- `script.js` — mobile navigation, active section tracking, package-card interactions, scroll affordances, and current-year/date presentation.
- `public/brand/elite-organic-logo.webp` — supplied Elite Organic logo.
- `public/brand/machfold-ventures.png` — supplied Machfold Ventures logo.
- `public/manus-routes.json` — route declaration for the static site.
- `app.config.ts` — project logo metadata.
- `TODO.md` — outcome-oriented delivery checklist.

## Design direction

### Three style directions considered

1. **Botanical Boardroom / 0.04** — a quiet organic palette, oversized editorial typography, and evidence-led report panels that feel premium but grounded.
2. **Dark Infrastructure / 0.03** — a more technical dark interface with neon data accents and dense engineering dashboards.
3. **Burgundy Ledger / 0.02** — a high-contrast commercial quotation aesthetic with formal rules, fine borders, and finance-report hierarchy.

### Chosen style: Botanical Boardroom

**Design Movement:** Contemporary editorial due-diligence report: part premium food brand, part trusted infrastructure advisory.

**Core Principles:** Make risk legible; preserve evidence; give decisions a clear path; let whitespace separate urgency from detail.

**Color Philosophy:** Elite Organic’s deep leaf green and warm cream communicate trust, provenance, and food quality. Machfold’s dark charcoal, burgundy, and cobalt are used as a disciplined infrastructure layer, signaling engineering rigor without overpowering the client brand. Amber is reserved for warnings and the single most important commercial emphasis.

**Layout Paradigm:** An asymmetrical reading rail: a narrow sticky section index and metadata column beside a wide long-form document, with occasional full-bleed risk bands and split comparison panels. Avoid generic centered marketing grids.

**Signature Elements:** (1) a split-brand cover ribbon using both logos, (2) evidence cards with severity rails, and (3) olive/cream “decision gates” that punctuate the report.

**Interaction Philosophy:** Navigation should feel like moving through a boardroom dossier. The reader can jump to a decision, but the page never hides the supporting evidence. Tables remain readable and horizontally scrollable on small screens; package cards expose the commercial choice without collapsing the underlying terms.

**Animation:** Use restrained reveal transitions, a subtle progress rail, and animated status bars only when reduced motion is not requested. Never animate critical warnings or create moving backgrounds behind body copy.

**Typography System:** Use a high-contrast editorial serif stack for display headlines (`Georgia`, `Times New Roman`, serif) paired with a clean system sans stack for labels, body copy, tables, and technical details. Headings are compact and decisive; paragraphs use generous line height for long-form reading.

**Brand Essence:** A production-ready digital commerce roadmap for Elite Organic, built for a business that needs dependable revenue, search visibility, and operational control — not just a polished visual preview. Personality: candid, exacting, reassuring.

**Brand Voice:** Direct, plain-English, evidence-led, and commercially respectful. Example lines: “The current prototype looks like a store, but it cannot yet operate as one.” “The safest route is to repair the domain’s reputation before asking Google to trust the new storefront.”

**Wordmark & Logo:** Preserve both supplied marks without recoloring or distortion. Elite Organic appears on warm light surfaces; Machfold Ventures appears on dark infrastructure surfaces.

**Signature Brand Color:** Deep leaf green `#234a28`, paired with a warm cream `#f5f0e5` as the ownable proposal canvas.

## Content coverage

The page will include the full source detail:

- Executive readiness scorecard and overall verdict.
- Live-domain Japanese SEO spam incident, sample URLs, observed behavior, and migration impact.
- Prototype backend and application security findings SEC-01 through SEC-07.
- Backend and e-commerce infrastructure gap analysis.
- Frontend functional audit and edge-case matrix FE-01 through FE-05.
- Accessibility, SEO, Core Web Vitals, payload sizes, missing metadata, and asset findings.
- Project objective and package comparison for Essential Commerce (₹80,000) and Commerce Plus (₹1,00,000).
- Full workstream allocations and deliverables for both packages.
- Optional and negotiable components, mandatory controls, and Essential exclusions.
- Maintenance and support terms.
- Estimated 8–12 week timeline.
- Milestone payment tables.
- Third-party costs and exclusions.
- Client approval and commercial flexibility.
- Prepared-for, prepared-by, date, and quotation reference metadata.

## Runtime and delivery

Use the managed static runtime on port 3000 with a simple foreground Python HTTP server command. Configure TypeScript diagnostics for the metadata config file and validate the site with source inspection, the static route manifest, an HTTP request to `/`, and a local syntax check for JavaScript. Save the finished work as a checkpoint on the canonical remote.
