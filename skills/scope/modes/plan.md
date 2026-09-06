# Scope Mode: plan

The order below is real: the route file sets the context before the questions, the questions settle before decomposition, the approach is chosen before slicing, and the tier and the references consent are settled before the write.

### Step 1: Locate the scope and classify the repo

Detect (skip `node_modules/` and `.git/`): source files (`.ts`, `.tsx`, `.js`, `.py`, `.go`, `.rs`; present means brownfield, none means greenfield), root `AGENTS.md`, and an existing scope under `docs/scope/` (`scope.md`, or `index.md` + epic files; monorepo: `docs/scope/<workspace>/`), noting its shape.

Read exactly one route file, then continue with Step 2:
- `modes/plan-monorepo.md`: workspace markers or several app/package manifests.
- `modes/plan-brownfield.md`: source files or a manifest, or an existing scope being extended.
- `modes/plan-greenfield.md`: no source code and no manifest yet.

### Step 2: Ask (decision panels)

Generate the planning dimensions this product needs from the idea and `AGENTS.md`. Infer what the idea already states and ask the rest in rounds of up to 4 questions, until business, product, and go to market are each settled; the count of rounds follows the product, not a script. Cover at least:

- **Product & business**: MVP boundary (the smallest version delivering the core value; the most important answer); primary audience (only if unclear); monetization (free / subscription / one time / usage based / ads / none yet); success metric (signups, activation, revenue); hard constraints (deadline, budget, team size, compliance scope).
- **Capabilities**: the cross cutting capabilities the product plausibly needs (authentication, multi tenant orgs, payments/billing, email/notifications, file/media upload, search, realtime, admin panel, public API), as a multi select confirming in scope this slice vs deferred. Name capabilities, not the implementing tool.
- **Cross cutting & go to market** (routinely forgotten): SEO (public pages, metadata, sitemap, structured data, social cards, SSR/SSG; skip for internal or auth walled apps); performance (Core Web Vitals targets, caching, expected load); analytics & tracking (product analytics, error monitoring, conversion events); accessibility (WCAG target); internationalization (locales, RTL); legal/compliance (cookie consent, privacy/terms, GDPR/CCPA, age gating).

Each yes becomes its own feature or folds into a feature's acceptance criteria seeds (e.g. "SEO metadata present" on each public page; cookie consent its own feature).

### Step 3: Build approach (decision panel)

Reason from this product (goal, the Step 2 constraints, production build vs throwaway), then one panel of the named approaches, each stated by its principle, exactly one `(recommended)` with a one line why in terms of this product:

- **Tracer Bullet**: vertical slices; every feature end to end through every layer, working. The default for a production build.
- **Skateboard**: the thinnest usable whole first, then grow it. For fast validation of one core loop.
- **Facade**: a clickable shell on placeholder data, the backend wired after. Prototype grade (fast to demo, not production complete); say so plainly.
- **Journey**: one complete user path per phase. When the experience or the funnel is the product.

The approach shapes how, not with what: no tool named. Read the chosen `approaches/<name>.md` (only that one) and slice by its rules in Step 4; a per feature override reads that feature's approach file and applies it to that feature only.

Record it in the scope header as `Build approach: <name> (<one-line principle>)`. It is the project default: `/audit` and `/sync` persist it into root `AGENTS.md`; `/architect`, `/develop`, `/check verify` honor it; it sets each feature's Phase. A feature carries a tag beside its heading (e.g. `· Facade`) only when it differs; no tag inherits.

### Step 4: Decompose and order (you reason; don't ask)

Foundations first, then the slices as the approach directs, then the explicitly deferred nice to haves. Greenfield (a greenfield workspace too): the ordered foundation features are in `modes/plan-greenfield.md`. Brownfield: the foundations exist; plan the next slice on top per `modes/plan-brownfield.md` and enroll what is built instead of laying foundations again. Phase column: `Foundation`, `Skeleton`, the slice or journey (e.g. `Slice 2`), or `Deferred`; Order column: the integer build sequence across the whole scope.

Per feature:
- Small: one page or one cohesive unit (a listing, a product page, and a cart are three features, not one storefront); split anything spanning unrelated screens.
- **Intent**: 1 to 2 lines, what it is and why it matters.
- **Done when**: one line of observable, load bearing outcomes (e.g. "user can filter the list and the URL reflects it; empty and error states render"). Seeds only; `/architect` grows them into requirements and acceptance criteria.
- **Workflow tier tag** only when the feature warrants more or less rigor than the project default (Step 5), from its risk, scope, and compliance sensitivity.
- **Approach override** only when a feature is genuinely best built differently: a panel for that feature with `(recommended) inherit the project default` on top plus the four named approaches; tag and precedence per Step 3.
- **Needs spec?** by the invent test in `SKILL.md`. One decision per spec: several distinct decisions in one feature means one `Needs spec: yes` item each, not one lumped "strategy" spec. Several features sharing one broad decision get an umbrella the dependents reference; a dependent that carries its own decision is still `yes`.

A not yet designed feature carries exactly one box, its entry command: `/architect <feature>` when it `needs a decision`, else `/develop <feature>` (`/audit` for the coding standards and tooling foundation). Sub tasks (UI, data model, API, tests) are `/architect`'s to fill at spec capture; the next step is always the first unticked box. Analysis and inventory work (cataloguing duplication, listing call sites, auditing current state) is decision support that lives with the spec in its `rationale.md`, not a scope row; no row or step writes a `.md` into `docs/scope/`.

### Step 5: Workflow tier (decision panel)

With the features in hand, recommend the project default tier: the stages a feature normally runs after `/develop`. It leaves the `/architect` gate alone: at every tier a feature that owes a load bearing decision runs `/architect` first (or records an `Assumed` spec); a lean tier just means most features are `Needs spec: no`.

- question: "How much workflow do you want by default for this project? Each level sets the stages a feature normally runs after `/develop`; a risky feature can still be bumped up, and `/architect` still applies whenever a decision is owed."
- header: "Workflow"
- options (exactly one `(recommended)` by the signals below, one line why):
  - `Prototype`: "Just `/develop`. Nothing after it, you rely on `/develop`'s own build time self check (typecheck, and rendering the screen when it can) and your own eye. `/develop` can mark the feature `done` itself. Best for throwaway prototypes, experiments, and personal projects."
  - `Alpha`: "After `/develop`, `/check verify` on the real app. No separate test suite or second model review unless a feature needs it. Best for low risk features and internal tools you still want proven."
  - `Beta`: "After `/develop`, `/check verify` then `/test`. No fresh model review by default. Best for most real products."
  - `GA`: "After `/develop`, `/check verify`, `/test`, a fresh model `/check review`, then `/document`; most features are treated as needing a spec. Best for high risk, payments, auth, compliance, regulated, or team projects."

Signals: a throwaway prototype, experiment, or personal one off → `Prototype`; a low risk product or internal tool you still want proven → `Alpha`; a normal production product → `Beta`; payments, auth, PII, compliance, regulated, or a team codebase → `GA`. Record the pick on the scope header `**Workflow:**` line (see `scope-template.md`).

### Step 6: References consent (one panel, sources and links)

Ask before adding any `(basis: …)` citation or `## References` content; one question covers both:
- question: "Add a References section to the scope (where the recommendations come from, and optionally links)? The intent and reasoning stay either way. The links option runs a subagent that web searches and fetches pages to confirm official docs and standards, which costs some extra tokens."
- header: "References"
- options:
  - `No references, keep it clean (recommended)`
  - `Sources only (named project sources and practices, no web fetch)`
  - `Sources plus web verified links (fetches pages to confirm the links, costs some extra tokens)`

No references (or no answer): no `## References` section and no `(basis: …)` anywhere; the scope reads clean.

Sources only (also the fallback when there are no web tools): wherever the scope recommends something the engineer did not dictate (a phasing choice, an order rationale, a suggested capability, a `Needs spec` flag, a tier call), append a short `(basis: …)` naming a project source (`your AGENTS.md`, a spec, the existing stack) or a named practice (`vertical slices ship real value early`, `foundations before features`, `data model is the costliest thing to redo`), never a URL. Add a `## References` section with *Project sources* (verifiable) and *Practices & standards* (named); no Links group.

Sources plus web verified links: as Sources only, then a read only researcher subagent on a fast, low cost model (`Read`, `WebSearch`, `WebFetch`; it fetches, you write) checks that each load bearing `(basis: …)` is sound and, where a canonical source is worth linking (an official doc, a named standard), web searches and fetches it to confirm it exists and says what is claimed. It returns only the verified links (title + URL) or "none verified", and invents no URL. You write the `## References` *Links* group from that list; the fetch happens once here, and nothing fetches these links again. They are for a human to follow.

### Step 7: Write the scope

List the scope location again right before writing (a teammate may have changed it), then write per `scope-template.md`:
- Small product: single file `docs/scope/scope.md` (monorepo: `docs/scope/<workspace>/scope.md`): At a glance table (brownfield enrolled features included) + phase grouped sections + legend.
- Large product: the epic split per Artifact ownership, only once `scope.md` has outgrown a comfortable scan.
- Run again (living update): edit in place. Append new rows with the next free `#`, sharpen existing intent and seeds, leave existing statuses untouched, set a now out of scope row to `dropped`. Brownfield: enrolled `existing`/`in-progress` rows sit above the `planned` ones.

### Step 8: Report

Print the `## /scope complete` block from `scope-template.md` with this run's specifics. `/scope` hands you the ordered, coarse, weighted list to walk feature by feature; it runs neither `/architect` nor `/develop` for you.
