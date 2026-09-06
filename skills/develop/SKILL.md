---
name: develop
allowed-tools: Bash, Read, Grep, Glob, Write, Edit, Agent, AskUserQuestion
description: "Run /develop to build a feature, UI or backend, from an approved design, a page, component, API, service, or data slice. If something load bearing is undecided and no spec records it, it stops and routes you to /architect; otherwise it reads the spec plus AGENTS.md, builds, and advances the scope."
---

## Output style (plain words, no dashes)

<!-- OUTPUT-STYLE:START -->
Write everything this skill produces, files and messages alike, in plain simple language: short sentences, commas or parentheses where a dash would go (no em dash, no en dash). Talk to the reader as `you`, warm and direct like a colleague, and present every step as a recommendation they may run or skip, never an order. Keep technical terms that carry real meaning and explain each in plain words. When you report what you did, claim only what a tool result in this run shows, and say plainly what you did not verify.
<!-- OUTPUT-STYLE:END -->

## What this skill does

The builder: turns a spec plus project conventions into working code. Tracks: **UI** (components, pages, layouts; `ui-guide.md`), **Logical** (APIs, services, data layers, business logic, integrations; `logical-guide.md`), or both (e.g. "auth" = sign in pages plus session logic → run both). Step 0 gates on the spec so load bearing choices (an auth approach, a payment provider) are decided in `/architect`, not invented partway through the build.

## Asks vs acts

Gates, then acts: no upfront question rounds like `/architect`. Read the decision, build, ask only what the design left open (the visual direction when no reference was given; a business rule the spec didn't settle). Infer from the spec, `AGENTS.md`, and codebase; recommend local implementation choices.

## Artifact ownership

- Writes app code (plus CSS/tokens for UI).
- Scope (`docs/scope/`): only the Step 4 touches (feature status → `in-progress`, milestone sub boxes, `Build it` box, code pointer). Marks a feature `done` only at the `Prototype` workflow tier (build plus its own self check; the engineer opted out of separate verification). At `Alpha`/`Beta`/`GA` it leaves the feature `in-progress` for `/check verify` and `/test` to close, and leaves `Verify it` and `Test it` unticked. Creates no files in `docs/scope/` (analysis and research belong in the spec's `rationale.md`, via `/architect`).
- Spec content and decisions belong to `/architect` (flag the need, defer); restructuring root `AGENTS.md` to `/audit`; new area conventions go via `/sync` afterwards. One narrow exception: on `Build now, record it as an assumed spec` (Step 0), `/develop` creates a spec in `Status: Assumed` carrying only the assumption record fields (owed decision, assumption built on, authorized by, code area, requirements seeds), no rationale. That is the only spec `/develop` creates.
- One touch on an existing spec: its `**Status**:` line (umbrella decision → the `index.md`'s, never a child's), plus filling the feature's spec pointer line. Build start: `Proposed` → `In Progress`; feature `done`: `In Progress` → `Accepted` (a spec is `Accepted` only once its feature ships). Surgical: read the line again right before writing; unexpected state (already `Accepted`, `Superseded`) → flag, don't clobber. An `Assumed` spec stays `Assumed` through the build, whatever the feature's status: ratification is `/architect`'s job, so `/develop` never advances it, and the feature can still be marked `done` with the spec flagged as owing ratification.
- Artifact base: `docs/` by default, `.workflow/` if `docs/` is a published docs site. Read from whichever exists (paths here assume `docs/`).
- Shared scope: read it again right before ticking, edit only the specific checkbox, status, or pointer line (never rewrite the file); feature not as expected (already `done`, reworked) → flag, don't overwrite.

---

## Portability (any OS, any agent)

Any Agent Skills client, macOS/Linux/Windows. Detection snippets are reference; use your agent's own cross platform file tools. The build runs inline on the main thread; the only subagents are a read only scout (Step 2.5) and a read only researcher for a doc check (Step 2.6), both on a fast, low cost model. Bundled guides and `flow/build.md` are paths relative to this skill's folder. No interactive question picker → ask the prompts as plain text with the same options.

## Execution

### Before you build: the project must already exist (except the scaffold task)

The scaffold sub task of the Stack and architecture foundation feature (prompt says `scaffold`, or the step initializes the project from the stack spec) → creating the project is the job: read the ARCHITECTURE spec's `## Proposed stack`, run the framework's own initializer for the stack it names, install only what the first slice needs (each later feature installs its own libraries when built; cross cutting tooling such as lint, format, and type strictness comes early via `/audit` and the tooling task), lay out directories, confirm a dev server or build runs. Keep the repo the initializer creates, including when you relocate the project; if it made none and git integration is on, `git init`. Scaffold steps derive from the stack decision (a decision spec has no build plan). Then proceed.

Otherwise `/develop` builds into an existing project. No skeleton (no manifest such as `package.json`, `pyproject.toml`, or `go.mod`, no source tree) and not the scaffold task → stop:

> No project found to build into. Run the scaffold step first (the Stack and architecture feature's scaffold sub task, per your architecture spec), then run `/develop` again.

A project exists (even a bare scaffold) → proceed.

### Before you build: freshness and collaboration

Before mutating anything (skip silently if solo, offline, or not using git): `git fetch` quietly; base = `main`, else `master`; behind count (`git rev-list --count HEAD..origin/<base>`); uncommitted work (`git status --short`).

- Behind (count > 0) → stop and warn: "You're N commits behind `origin/$BASE`. A teammate may have already changed or shipped this. Pull first, then run again."
- Uncommitted work in the area you'll touch → warn: "You have uncommitted changes here. Commit or stash first so this build doesn't tangle with them." Let them proceed if they insist.
- Feature `in-progress` in the scope and its code area (pointer line's path) has recent commits by another author (`git log --format='%an' -- <area>`) → warn: "*<feature>* looks like it's partway through the build by someone else. Coordinate before continuing it." Confirm before proceeding.

Warnings, not hard blocks, but surface them.

**Git integration:** if the nearest `AGENTS.md` `## Git` says `integration: on`, read `flow/git.md` and follow it (branch before building, commit as milestones land); absent or `off` → do no active git.

### Step 0: The spec gate (always first)

Is a decision owed and unrecorded? Judge it with the input coverage test below rather than by asking whether you feel you're inventing something: a real decision is easy to rationalize as "just wiring", and the test is mechanical.

> **Enumerate every value this build must produce, compute, or display (from the acceptance criteria and the spec's design). For each, does the spec name where it comes from (an input, a DB column, a derivation from a named value, a prior decision)? Any required value with no named source is an owed decision.**

Any source unnamed → route to the gate (`/architect`, or record an `Assumed` spec; `/develop` implements decisions, it doesn't make them). A decision is also owed when you'd have to invent:

- **A provider, library, integration, data model, or cross cutting pattern** (e.g. auth provider, DB/ORM, caching strategy).
- **A whole UI page or screen**: its design system (`design.md` there? if not, which direction?), sections/composition, component inventory, asset strategy (no screenshot, no repo images → e.g. an online source). Owed unless a `design.md` and a page level spec pin these down.
- **A feature's behavior** (search, a wizard: "what exactly should it do?" is open; `/architect` asks those questions). Owed unless a spec defines it.

A local implementation detail, the narrow exception, is a choice among options the spec's named sources already permit: a loop style, a variable name, which helper to call. The moment a choice determines a value's source, or a behavior an acceptance criterion constrains, it is load bearing however small it looks: deriving "the user's today from the timezone on their last read row" picks the source of a value an AC constrains, so it is owed. Not owed: a small bug fix, a component matching an existing `design.md`, wiring pieces whose sources the spec already names, a copy tweak, anything an existing spec, `design.md`, or `AGENTS.md` fully governs.

The timezone case illustrates the pattern; apply the test to whatever was asked, not to page names or examples. The costly miss is building a real decision without noticing, so when a source is unnamed, or you are unsure, treat it as owed and ask (panel below).

Read only what this feature needs: its one scope file and its one governing spec (single file, or umbrella `index.md` plus the one child speccing this sub task), not the whole `docs/` tree, other features' rows, other workspaces, or unrelated specs.

**Check, in order:**
1. **Locate this feature's scope file (only that one).** Monorepo → `docs/scope/<workspace>/` for the task's package. Pick the file (`scope.md`, or the matching `<epic>.md` in a split) from the At a glance table alone; read just this feature's section. `needs a decision` with no spec pointer yet → decision owed and missing. Malformed → flag and ask, don't guess.
2. **Open the governing spec via the feature's `spec` pointer**, reading only its build spec sections as defined in `flow/build.md` Step 2 item 1. Found → it's the spec; proceed. No pointer and no linked spec → targeted look in `docs/specs/<workspace>/` for one matching this feature's scope, never a blanket read.
3. The **nearest** `AGENTS.md` (workspace/area) may already capture the decision, synced from an earlier feature (e.g. "the auth provider is already chosen") → proceed without a new spec.

Decision owed and unrecorded → ask (single select; `AskUserQuestion` on Claude Code):

- **question**: "This looks like it needs an architecture decision first: `<name the specific load-bearing choice, e.g. 'which auth provider + session model'>`. How do you want to handle it?"
- **header**: "spec first?"
- **options**:
  1. `Architect it first`: "Recommended. Capture the decision in a spec before building, so the build has a spec." → **end here** with the handoff below. Do not build.
  2. `No, not needed`: "I've judged there's no real decision here; build directly." → proceed to the build flow (`flow/build.md`).
  3. `Build now, record it as an assumed spec`: "Build it, but write the assumption down first so the decision lives in the repo, not just this chat. The `Assumed` spec stays flagged as owing ratification (`/architect`), but that never blocks marking the feature `done`." → write an `Assumed` spec (below), then proceed to the build flow (`flow/build.md`), leaving the feature `in-progress` with an `assumed decision (spec NNNN)` note in the scope (`docs/scope/`).

The tool appends "Other" as a free text option automatically.

On `Build now, record it as an assumed spec`, write the `Assumed` spec before building. Resolve `$SPEC_DIR` the way `/architect` does (single repo → `docs/specs/`; monorepo workspace → `docs/specs/<workspace>/`), take the next free `NNNN`, and write `$SPEC_DIR/NNNN-<slug>.md`:

```markdown
# NNNN · <feature>

**Status**: Assumed
**Date**: <today>
**Authorized by**: <engineer>, during /develop

## Owed decision
<the specific load bearing choice that was not made>

## Assumption built on
<the concrete assumption this build will use>

## Code area
<the paths this build will touch>

## Requirements
<acceptance criteria seeds carried from the scope Done when, if any>

## Ratify
This decision was recorded by /develop, not deliberated. Run `/architect <feature>`
to deliberate and ratify it; until then it stays flagged as an owed decision.
```

Point the feature's scope `spec` line at this file, so the assumption survives `/clear`, teammates read it, and a later `/develop` builds against it instead of guessing again.

On `Architect it first`, end with:

> Run this next, then come back to `/develop`:
> ```
> /architect <feature>: <the specific decision to settle>
> ```
> Once the spec exists, run `/develop <task>` again and I'll build to it.

No decision owed (pure implementation) → skip the question, proceed.

### Build flow (Steps 1-4)

Once the gate clears (no decision owed, or the engineer chose `No, not needed` / `Build now, record it as an assumed spec`), read `flow/build.md` and follow it: classify the track, load the decision and conventions, explore, optional doc check, build, then update the scope and report. When the gate ends the run (`Architect it first`), stop there without reading it.

---

## Reference files

- Build flow after the gate (Steps 1-4): `flow/build.md`
- UI build track: `ui-guide.md`
- Logical build track: `logical-guide.md`
- Accessibility checklist (UI track, Phase 5): `checklist.md`
- Project design system (UI track): `./design.md`
