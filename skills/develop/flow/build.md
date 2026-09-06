# Develop: build flow (Steps 1-4, after the Step 0 spec gate passes)

Read this once the Step 0 gate in `SKILL.md` clears (a decision is not owed, or the engineer chose to build anyway). Tracks are additive: a feature can be UI, Logical, or both (and may also carry a tooling sub task); classify in Step 1 and run each part. Guide paths below (`ui-guide.md`, `logical-guide.md`, `checklist.md`) are relative to the develop skill folder (the parent of this `flow/` directory).

### Step 1: Classify the track

| Signals | Track |
|---|---|
| "page", "component", "screen", "layout", "ui"; a screenshot is attached; visual work against `design.md` | **UI** → `ui-guide.md` |
| "api", "endpoint", "service", "functionality", "logic", "data", "job", "webhook", "integration" | **Logical** → `logical-guide.md` |
| Both present (e.g. "auth": pages + session logic) | **Both**: run each track for its part |

Genuinely ambiguous → ask once: "Is this the UI, the logic behind it, or both?"

### Step 2: Load the decision and conventions (both tracks)

Read:
1. **The governing spec** (feature's `spec` pointer, or Step 0), build spec sections only: `## Requirements` (user stories plus IDed acceptance criteria `AC-1…`, the contract and the source of the Step 4 verify steps), `## Decision`, the design section (`## Feature design` / `## Proposed stack` / spec table), `## Build plan` (ordered tasks tagged "satisfies AC-N"; the data model migration sized to the feature), `## Consequences` (constraints). Skip `## Context`, `## Options considered`, `## Rationale`, and `rationale.md` (decision history, not build input) unless a constraint needs the reasoning. Umbrella `index.md` → read the index (decision, child list, `## Structure`, any cross child contract), then only the child spec(s) this sub task touches (usually one; a second only if it truly spans two, never all). **Check the `Status`** (single file or umbrella `index.md`; children carry none): `Proposed` means agreed and not yet built (`Accepted` is reserved for shipped), so build it and advance it to `In Progress` in Step 3 with no warning; pause to confirm only a clearly unconfirmed draft (no scope link) or an unratified standalone decision spec. `Superseded` → use the superseding spec. `Assumed` → a decision recorded but not deliberated (the Step 0 escape hatch, on a resumed build): build against the recorded assumption and carry the ratify reminder into Step 4.
2. **The nearest `AGENTS.md`** to the target code area (read it explicitly even where the client loads it automatically). It carries decisions synced from earlier features: don't ask again what's settled.
3. **`design.md`** (UI track only): the visual source of truth.
4. **The build approach**, precedence: the feature's scope row `Approach` override if declared, else the project default in root `AGENTS.md`, else the scope file's header. Strategies: vertical end to end slice, thinnest usable whole, UI shell first prototype wired later, full user journey per phase. It governs *how you assemble* the slice in Step 3, not *what* it contains (the spec fixes that). None recorded → a coherent end to end slice, every layer the feature spans (data → logic → interface → UI). Reason from the strategy's principle, not a fixed per approach recipe.
5. **Tool skills**: the spec's `## Decision` **Implementation skills** field names them (e.g. an ORM, an auth library); `AGENTS.md`'s `## Agent skills` section lists what's installed, one bullet per skill with its location. Read the `SKILL.md` of each one that materially governs the code you're about to write (only those this sub task touches) and follow its conventions, even where the client activates it on its own. Unreadable → build from the spec plus knowledge, note it.

**Monorepo: work inside the target workspace.** Workspaces config or `apps/*`/`packages/*` manifests → identify the feature's workspace (code pointer, or task path) and operate there: its nested `AGENTS.md` and `design.md`, its `package.json`/stack, write into its tree, run its commands (`dev`/`build`/`test`, scoped to that workspace, e.g. `<pkgmgr> --filter <workspace> …` or the monorepo task runner's filtered command). The checks before you start apply to that workspace; its scope is `docs/scope/<workspace>/`.

**Precedence on conflict:** the spec wins for the feature it governs (a feature specific override beats the project default); `AGENTS.md` is the general convention. Flag the conflict ("spec <NNNN> diverges from `AGENTS.md` on X, `/sync` should reconcile") rather than silently picking. Spec silent on a point → `AGENTS.md` governs.

**Spec completeness check (before any code, not partway).** Two passes:

1. **Sections present:** logical → data model, API surface, security model, key invariants; UI → screens and their states. Missing or placeholder → ask (panel below).
2. **Input coverage:** the Step 0 test again, now per code path and against the spec's **Value sourcing** table: every value a path must produce or display for the ACs has a named source (input, DB column, derivation, prior decision). An unnamed source is a load bearing gap, not local wiring (it decides the source of an AC constrained value): ask, never invent it.

A gap → ask. Options depend on whether it is **load bearing** (data model, API surface, security model, provider, feature behavior, or an unnamed source for a required value) or a **local detail** the spec already governs (pagination size, sort order, label):

- **question**: "The spec for this is missing `<section>`. How do you want to proceed?"
- **header**: "spec gap"
- **Load bearing** → `Update the spec first` (recommended: paste ready `/architect <feature>: fill in <section>`) · `Tell me the answer now` (persist it before building, below). `Use your best judgment` is not offered here: inventing one of these is `/architect`'s call, and it must be persisted, not left in chat.
- **Local detail** → the above two, plus `Use your best judgment` (proceed on a stated assumption, surfaced in the report).

**Persist a load bearing answer before building** (`Tell me the answer now`), so a known decision never stays only in chat: deliberated spec (`Proposed`/`In Progress`/`Accepted`) → `/develop` can't write its content, route to `/architect <feature>: fill in <section>` and resume. Already `Assumed` → append to its `## Assumption built on` (the one write `/develop` owns), then build. No spec (you passed Step 0 as "no real decision") → a decision is owed after all: back to the Step 0 panel (`Architect it first`, or `Build now, record it as an assumed spec` folding this answer in).

### Step 2.5: Explore before building (isolate the reading)

Locating the files to touch and the patterns to match means reading code, and every file opened on the main thread stays in context all session. Run this when that reading would bloat the main context (a large repo or monorepo, many files, an unfamiliar area); skip it when the change is tiny and you know the file, or on a fresh session where context is light.

Spawn a read only scout on a fast, low cost model (on Claude Code the `scout` subagent type; else your agent's read only exploration subagent, or inline if it has none) with read, grep, and glob tools only, no edit or write. Brief: target workspace, exact sub task, the spec's key interfaces. It returns a compact map (about 1 to 2k tokens): files to create or edit (paths), patterns and conventions to match (`file:line`), symbols, types, and helpers to reuse, and gotchas; no file contents or dumps. Build from the map in Step 3: the reading is offloaded, the deciding and writing stay on the main thread. Large repos and monorepos: hold the Step 0 read scope, one sub task per run.

### Step 2.6: Doc check (only when needed)

Only when you need the current usage or API of a tool the spec already decided (fast moving or newly released) and you're unsure your knowledge is current; on a stable stack, build from knowledge and let the typecheck/build/lint loop catch a stale API. Look up *how to use* the decided tool, never *whether* (choosing is `/architect`'s job; if the docs show it can't work, that is the "spec wrong" path in Step 3, not a swap). The spec's reference links were verified at design time; no second fetch.

Spawn a read only researcher on a fast, low cost model (on Claude Code the `researcher` subagent type, which carries the web tools; else your agent's web or browse tool), briefed with the exact tools and versions from the spec and the one thing you need. It returns a compact usage summary (current call, config, setup, version notes, gotchas), never raw pages. No web capability → build from knowledge, lean on the build/typecheck loop, note the assumption.

### Step 3: Resume check, then build

**Task source.** Governing spec → its `## Build plan` is the atomic checklist (tasks tagged with their AC; the data model migration sized to the feature, one or sliced per slice): build from it and tick progress there, the resume trail. The scope carries only the milestone rollup under the feature's `Build it: /develop <feature>` box (2 to 5 sub items), updated in Step 4; `Verify it` and `Test it` belong to `/check verify` and `/test`. No spec → the scope checkboxes are the tasks.

**Cover the surface.** Assemble the coherent slice the Step 2 approach calls for, and let the approach visibly shape it (not the same build relabeled). Cross check the task list against `## Requirements` (`AC-1…`) and the spec's API/UI surface before building: required but uncovered → flag it and add the task. Every `AC-N` is satisfied by a task you build, or explicitly deferred with the engineer's agreement.

**Resume first.** Use the Step 0 scope file only (the workspace's, in a monorepo). Status **`existing`** (shipped) or **`dropped`** → not active: say it's marked `<status>` and confirm reviving or modifying it (a new task, possibly needing a spec) before building. Else find the first unchecked `[ ]` in the spec's `## Build plan` (or the scope checkboxes, no spec); `[x]` tasks are already built, don't redo them. Say where you pick up: "This feature is 4/10 done, resuming at *data integration*." Set the feature's status to `in-progress` (At a glance table and heading); advance the governing spec's `**Status**:` line `Proposed` → `In Progress` per Artifact ownership (read it again first; not `Proposed` → flag, don't clobber; `Assumed` stays `Assumed`). No scope → just build the requested task.

**Gather remaining inline answers** (the Step 2 spec gap answer, UI asset and design direction questions, an ambiguous business rule) before you start writing code; they need the engineer.

**The build is a write step done inline on the main thread**, with the Step 2.5 map in hand. A very large or multi file build is sequenced sensibly, not handed to a subagent to write.

Tracks:

- **UI** → follow `ui-guide.md` inline (component or screen → stack/styling/dark mode detection → asset resolution → tokens → font → the phases → accessibility); the main thread keeps design and asset questions responsive.
- **Logical** → inline per `logical-guide.md` (ground in the spec → data layer → core logic → interface → integration → cleanup → correctness pass). A very large single build stays inline, in ordered chunks, ticking `## Build plan` tasks as each lands and its typecheck passes (the scope and spec hold the state).
- **Logical: big rollout of an already decided pattern** (e.g. "swap inline inputs across 17 files") → still inline, in this order:
  1. **Primitive first**: build the shared thing (helper/module/schema) and confirm it typechecks before touching call sites.
  2. **Apply site by site**, applying `<primitive>` per the pattern the spec fixes, preserving exact behavior; tick each as it lands.
  3. **Gate once at the end**: package wide typecheck/lint and `/check verify` after all sites are migrated, not after each. Remove the superseded code only on this green sweep (all sites migrated and typecheck/lint passing): sites not yet migrated still reference it.
  4. **Stopping partway**: keep the old code, leave the feature `in-progress`, report migrated versus pending sites (which files landed, which remain), and say that running `/develop` again resumes the pending sites (it detects and skips migrated ones). The old code comes out on the run where the last site lands green.
- **Both** → track order follows the build approach. Default (and for an end to end / tracer bullet slice): logical interface first so the UI binds to something real, then UI. Facade (UI shell first): UI on placeholder data first, wire the logical layer after.

**Edit surgically.** Change the lines the task needs and leave the rest of a file as it was; rewriting a file whole when the result is the same hides the change in the diff. A pre existing bug or smell outside the task goes into the report as a follow up, not into this build, unless the feature cannot work without the fix.

**Spec wrong partway through → update the spec before the code.** If building correctly means deviating from the spec (the decided data model can't hold, an acceptance criterion contradicts the API surface), stop before coding the deviation, route to `/architect` to update or supersede the spec (paste ready `/architect <feature>: <what the spec got wrong>`), and resume once the spec reflects reality; the spec and the code stay in lockstep.

**Remove superseded code.** A build that replaces an existing pattern or implementation includes the deletion, verified by a search for callers and a clean typecheck/build/lint with the old code gone; old and new side by side = not done. Single site → delete the moment the new code is in and typecheck is green; multi site rollout → per rollout points 3 and 4 above. Detail: `logical-guide.md` Phase 6.

**Follow the spec's verify protocol.** If the spec specifies how to verify (common with no test runner, e.g. "`<pkgmgr> -F <pkg> typecheck` must pass after every sub task", or "diff API responses before/after"), run exactly that after each sub task or batch; a sub task is done when it passes. Don't assume a test suite exists.

### Step 4: Update the scope and report

- **Only mark what actually landed.** Confirm first: files written, code present and typechecking; a data layer task → migration applied and schema confirmed live, not merely generated (detail: `logical-guide.md` Phase 2). Interrupted or half done sub task → leave the task unchecked, keep the feature `in-progress`, report exactly what's incomplete and why. A task is ticked on verified work only.
- **Tick atomic tasks in the spec, milestones in the scope** (only in the Step 0 scope file): each completed `## Build plan` task in the spec; a milestone sub box when its spec tasks are done; the `Build it` box when all milestones are done; fill the pointer line (`code in <path>`). No spec → tick the feature's scope checkbox(es) directly. Read each file again right before ticking (Artifact ownership). **Closing gate: report what you ticked in each file** (scope boxes plus spec tasks/status), or say no scope row matched.
- **`done` is the engineer's call, never yours to gate.** Tick what you built. Then, once it landed and self checked (typecheck/build green; UI rendered if you could; migration applied and schema live), offer: mark it `done` now, or take the suggested next step first (below). No `Verify it`/`Test it` box (a foundation or decision plus scaffold feature, or a `Prototype` build) → `done` is the natural next move; later boxes → note them as the suggested, skippable next steps. Set `done` when the engineer says so, and record any skipped step as skipped. `Assumed` governing spec → flag it ("built on an unratified decision, `/architect` to ratify when you can") and let the engineer decide.
- **Mirror `done` onto the governing spec.** When the engineer marks the feature `done`, advance the `**Status**:` line `In Progress` → `Accepted`, surgically per Artifact ownership (read it again first; not `In Progress`, e.g. `Accepted`/`Superseded`/`Assumed` → flag, don't clobber). Whichever skill sets `done` mirrors this; if the engineer runs verify/test after `/develop`, that skill does it instead.
- **Emit verify steps, then ask where they go (every run; the file is written only on Save).** Derive concrete steps from the ACs, each tied to its `AC-N` (e.g. "visit `/signup` → sign up → expect redirect to `/auth/verify-email` → AC-1"), plus one step per row of the spec's Value sourcing table that exercises each value's source at the edge that breaks if it is wrong (vary the input, timezone, locale, currency, or tenant and check the output), so a mis sourced value is caught even if the gate missed it. Panel (`AskUserQuestion` on Claude Code):
  - **question**: "Save these verify steps to the feature's `verify.md`, or just show them in this summary?"
  - **header**: "Save verify steps?"
  - **options**:
    1. `Save to verify.md`: "Recommended for data, auth, or higher risk features: a durable checklist `/check verify` can run and `/test` can later lock." → write/append the steps to `verify.md` (below).
    2. `Just show in summary`: "Keep them inline in this report only; don't write a file." → include them in the report and stop.

  The tool appends "Other" as a free text option automatically. On **Save**, write/append `verify.md` beside the spec. Single file spec → promote it to a directory, `docs/specs/NNNN-feature.md` → `docs/specs/NNNN-feature/{index.md, rationale.md, verify.md}` (split the decision record sections Context/Options considered/Rationale/References into `rationale.md`, keep the build spec in `index.md`, never double the name), and repoint the scope feature's `spec` link to the new `…/index.md` path. Directory spec → drop `verify.md` in. Existing `verify.md` → append, don't clobber. Format (so `/check verify` can consume it and `/test` can lock the durable steps):

  ```markdown
  # Verify: <feature> · spec NNNN · updated <date>
  _Steps derived from spec NNNN acceptance criteria. `/check verify` runs these; `/test` locks the durable ones._
  ## UI / manual
  - [ ] <action> → <expected>        → AC-N
  ## Commands
  - [ ] `<command>` → <expected>     → AC-N
  ## Acceptance-criteria coverage
  - AC-1 … covered by step … · AC-2 … · …
  ```
- Relay the track's report (the template in `ui/implementation.md` and/or `logical-guide.md`).
- **Suggest the next step from the scope, as an offer the engineer can take or skip**, e.g. "Suggested next: `/check verify <feature>`, or mark it done and move to the next thing, your call." The suggestion is this feature's **first unticked box**; all boxes ticked → point to the next feature; no `Verify it`/`Test it` box → nothing to suggest, just move on. Suggest only a stage whose box is on the feature, and present none as required.
  - **Spec `Assumed`** → suggest ratification first: `/architect <feature>: ratify the assumed <decision>` (it can catch a wrong assumption before you build further on it), still the engineer's call.
  - **No scope at all** (a one off `/develop`) → no boxes to read, so infer the tail from the effective tier (feature tier tag, else project `**Workflow:**` default, else the risk of the change): stop after the build for a throwaway change, else point to `/check verify`, and to `/test` and a fresh model `/check review` as the risk rises.
  - `/sync` at merge promotes new area conventions into `AGENTS.md`.

  Advise `/clear` before the next feature (state lives in files; long sessions cost more even when cached), and `/compact` mid build if this feature runs long.

`/develop` builds; it points to `/check verify`, `/test`, `/sync`, and `/architect` rather than running them for you; you decide.
