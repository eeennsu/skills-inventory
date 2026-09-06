---
name: scope
allowed-tools: Bash, Read, Grep, Glob, Write, Edit, Agent, AskUserQuestion
description: "Run /scope to turn a product idea into a living, coarse scope in docs/scope/ and keep it current: plan a new product, plan the next slice, enroll one named feature, or run with no argument to reconcile after shipping and queue what is next. Seeds WHAT to build; /architect designs, /develop builds."
---

## Output style (plain words, no dashes)

<!-- OUTPUT-STYLE:START -->
Write everything this skill produces, files and messages alike, in plain simple language: short sentences, commas or parentheses where a dash would go (no em dash, no en dash). Talk to the reader as `you`, warm and direct like a colleague, and present every step as a recommendation they may run or skip, never an order. Keep technical terms that carry real meaning and explain each in plain words. When you report what you did, claim only what a tool result in this run shows, and say plainly what you did not verify.
<!-- OUTPUT-STYLE:END -->

## What this skill does

Turns an idea into an ordered, coarse, living plan and keeps it honest as the product ships. Answers what to build, in what order, how heavy, which need a decision first, not how to build one thing (that is `/architect` and `/develop`).

Shape (format in `scope-template.md`): a slim At a glance table, then feature sections grouped by phase, each a 1 to 2 line intent, one `Done when:` line (acceptance criteria seeds, the WHAT), and checkbox steps: one entry command box until `/architect` fills the built ready shape at spec capture. Atomic build tasks stay in the spec; every scope box is a command or a tracked milestone.

One command, inferred intent (`/scope [what]`, no subcommand):
- **plan** (default): no scope yet and a product sized idea, or the next slice. Ask, decompose into coarse features, order and phase, write.
- **replan**: scope exists and no argument. Where things stand, then reconcile what shipped, enroll needs the build surfaced, reorder, queue the next slice. The normal living rhythm: run bare `/scope` again after each feature or phase ships.
- **add**: scope exists and the argument names one feature. Enroll one coarse row without planning again: `/scope <a feature>`.

## Asks vs acts

Senior product engineer, same infer / ask / recommend discipline as `/architect`: INFER what the idea states (category, obvious capabilities); ASK what cannot be inferred across business, product, and go to market; RECOMMEND the build approach, build order, workflow tier (project default and any per feature override), and which features need a spec, as expert calls the engineer may override.

Tools are `/architect`'s call, per feature, in the spec: the scope names no provider, library, ORM, host, or BaaS, so it does not rot. A feature that implies a tool choice is exactly `Needs spec: yes`. The invent test for `Needs spec?`: would building it require a decision the engineer has not made? Yes for a provider or library choice, a data model, a cross cutting pattern, the design system, a whole page or screen with no spec yet, or behavior that is not trivial (search, filtering, recommendations); no only for pure implementation an existing `design.md`, spec, or convention covers. Unsure means yes (an unflagged decision is the expensive miss); `GA`/`Beta` almost always yes. Yes makes the entry box `/architect <feature>`.

## Decision panels (every user facing choice)

Every choice is a panel: 2 to 4 concrete options real to this product, exactly one marked `(recommended)` with a one line why (make the call, let them override), asked in rounds of up to 4. Use the agent's picker (`AskUserQuestion` on Claude Code), which appends a free text Other itself; with no picker, the same options as plain text plus a free text option.

## Artifact ownership

`docs/scope/` is the feature scope, owned by this skill; `/architect` owns `docs/specs/`. Other skills find a feature by scanning `docs/scope/` for its row. Living document: `plan`, `replan`, `add` all edit in place (reconcile and append, no new dated file). Writes nothing else: no specs, code, or `AGENTS.md`. `docs/scope/` holds scope files only; inventories, analyses, and research live with the spec in its `rationale.md` (owned by `/architect`).

File shape:
- Small product: one file, `docs/scope/scope.md` (At a glance table + phase grouped sections + legend).
- Large product: epic split: `docs/scope/index.md` (At a glance table across epics + a one line status rollup per epic, each linking its file) + one file per epic named by area (`docs/scope/auth.md`, …).
- Promote on demand: start single file; when `scope.md` outgrows a comfortable scan (roughly a dozen plus features across clearly distinct areas), rename it to `index.md` and move each area's sections into its own `<epic>.md`. Names are semantic (`scope.md` / `index.md` / `<epic>.md`), not numbered.
- A long epic file needs finer features and tighter intent, not a build task dump.

Status lifecycle (`/scope` sets the initial status; the pipeline advances it):
- New features start `planned`. Brownfield: also enroll features already there as `existing` (complete) or `in-progress` (partial), the only other statuses `/scope` writes.
- `/develop` advances pipeline built work (`planned` → `in-progress` → `done`); `/sync` reconciles against the diff. A feature built on an `Assumed` spec (recorded by `/develop` when the engineer chose to build before deciding) carries an `assumed decision (spec NNNN)` note until `/architect` ratifies it: decision debt that stays surfaced, not a block on `done`.
- `done` is not `existing`: `done` means this pipeline built and verified it; `existing` predates the workflow, and `/develop` and `/sync` leave `existing` rows alone.
- `replan` may set a feature dropped from scope to `dropped`; rows are not deleted. `dropped` keeps history, is excluded from active counts and work, and `/develop` and `/sync` skip it.

Workflow tier (one rigor dial, `Prototype` · `Alpha` · `Beta` · `GA`): how much process a feature warrants. One project default (the Workflow tier panel in `modes/plan.md`, recorded on the scope header `**Workflow:**` line) and a tag beside a heading (e.g. `· GA`) only when a feature differs; no tag inherits. A higher tier makes `Needs spec: yes` more likely and runs the spec's cross model decision critic (auto at `GA`/`Beta`); `Prototype`/`Alpha` features are often `Needs spec: no`. After `/develop`: `Prototype` runs nothing (its own build time self check), `Alpha` `/check verify`, `Beta` adds `/test`, `GA` adds a fresh model `/check review` and `/document`. What closes `done`: `/develop` at `Prototype`, `/check verify` at `Alpha`, `/test` at `Beta` and `GA`. An `Assumed` spec never blocks `done` at any tier; it stays flagged as owing ratification. `/develop` reads the effective tier (feature tag, else project default, else inferred) to scale what it recommends after a build.

Artifact base: `docs/` by default; if `docs/` is a published docs site (`docusaurus.config.*`, `.vitepress/`, `mkdocs.yml`, Astro Starlight, or Nextra detected), use `.workflow/` (`.workflow/scope/…`). Follow whichever base already exists (paths here assume `docs/`).

Concurrency: shared across sessions and teammates. Read again immediately before writing; surgical edits only (append rows in order, reconcile changed cells; the file is not rewritten); flag rather than clobber unexpected state; append with the next free numbers so adders don't collide.

## Reference files

- `scope-template.md`: format rules, At a glance table, per feature sections, brownfield enrollment and epic split shapes, the `## /scope complete` report block. Read it when writing the scope and the report.

## Portability (any OS, any agent)

Detection snippets are POSIX reference; use your agent's cross platform file tools. The brownfield code scan and the reference link check are optional read only subagents; without subagents, do them inline.

## Execution

### Step 0: Infer the behavior and load its mode file

Check whether a scope exists under `docs/scope/` (or `.workflow/scope/` if that is the artifact base), then read exactly one mode file and follow it:
- Scope exists + no argument (or "reconcile / what's next") → `modes/replan.md`.
- Scope exists + the argument names a single feature → `modes/add.md`.
- No scope yet + a product sized idea, or the next slice (brownfield included) → `modes/plan.md`.

Ambiguous (a new slice vs a single feature): infer the most likely reading from the scope and say which behavior you chose in the report; truly unclear, one line question. Plan behavior with no idea given (no argument, no scope to extend): ask first, and use the answer as the product idea:

"What are you building? Describe the product or the slice of it you want to plan (one or two sentences about what it does and who it's for)."

The rules above apply in every mode, and `scope-template.md` is the format reference for any write or report.
