---
name: architect
allowed-tools: Bash, Read, Grep, Glob, Write, Edit, Agent, AskUserQuestion
description: "Run /architect when choosing between approaches, designing a feature or page, picking a tech stack, or when /develop says a decision is owed, anytime a load bearing technical decision is unmade. Asks deep questions, recommends an answer, and writes a build spec to docs/specs/. Owns all spec files."
---

## Output style (plain words, no dashes)

<!-- OUTPUT-STYLE:START -->
Write everything this skill produces, files and messages alike, in plain simple language: short sentences, commas or parentheses where a dash would go (no em dash, no en dash). Talk to the reader as `you`, warm and direct like a colleague, and present every step as a recommendation they may run or skip, never an order. Keep technical terms that carry real meaning and explain each in plain words. When you report what you did, claim only what a tool result in this run shows, and say plainly what you did not verify.
<!-- OUTPUT-STYLE:END -->

## What this skill does

Runs structured discovery, weighs options, and writes or updates a build spec in `docs/specs/`. The main thread writes; it offloads only reading the codebase or fetching the web to a subagent (see *Subagents*). Four modes:

| Mode | When | Design behaviour |
|---|---|---|
| `FEATURE` | Designing a new feature from scratch, with or without existing code | First principles design, best practices, minimal code reading |
| `ARCHITECTURE` | Choosing a tech stack or foundational architecture for a new project | Comprehensive stack evaluation, industry patterns, no code to read |
| `ENHANCEMENT` | Improving, replacing, or scaling something that already exists | Read existing code + specs, focused option comparison |
| `CROSS-CUTTING` | Standardising a pattern across the whole codebase (error handling, logging, auth, naming) | Sample current state, define the standard precisely, recommend enforcement |

- **Create**: new decision → new spec with status `Proposed`
- **Update**: evolving an existing decision → edit existing spec in place
- **Supersede**: replacing a past decision → new spec + update old spec's status line
- **Ratify**: deliberating an `Assumed` spec that `/develop` recorded when the engineer chose to build before deciding → see *Ratify an assumed decision* below

Spec status behaves one of two ways, decided by whether a buildable scope feature links the spec (a `docs/scope/` row whose `spec` cell points to it):

- **Feature linked spec** (typical FEATURE/ENHANCEMENT, or an ARCHITECTURE foundation that has a scope row): status mirrors the feature lifecycle. /architect creates it as `Proposed` and owns its content but never advances the status; /develop advances it to `In Progress` when the feature goes in-progress, then `Accepted` when built and verified (scope `done`). Engineer confirmation ratifies content only; `Accepted` means shipped.
- **Standalone decision spec** (foundational/stack or cross cutting standard, no scope row links it): decision status. `Proposed` when written, `Accepted` once the engineer ratifies it on confirmation (the decision is then in force). /develop does not advance it.

A spec documenting already shipped work (the "already built" path, or a linked feature already `existing`) is born `Accepted`.

**The `Assumed` status.** `/develop` may create a spec in status `Assumed` when the engineer chooses to build before a load bearing decision is deliberated. It records the assumption the build used, not a deliberated decision. The feature can still be marked `done`; the `Assumed` spec stays flagged as owing ratification and does not block it. Only `/architect` clears the `Assumed` status, by ratifying (below). `/architect` never creates an `Assumed` spec; it only deliberates one that already exists.

Writes no code, and does not edit `AGENTS.md`/`CLAUDE.md` (/sync owns those).

## Subagents (main thread writes; subagents only read, fetch, or cross check)

The main thread runs the conversation and writes the spec; it hands neither the writing nor any fix to a subagent. Every subagent it spawns is read only:

- **Read the codebase**: a read only scout on a fast, low cost model, for the scan of existing code when the repo is large (ENHANCEMENT/CROSS-CUTTING). Claude Code: the `scout` type. Returns a compact map, never file dumps.
- **Fetch from the web**: a read only researcher on a fast, low cost model, for the current tool landscape check and the Agent Skill / MCP discovery, both during the design conversation (Stage c), when a decision needs current facts. Claude Code: the `researcher` type. Returns a compact summary, never raw pages.
- **Cross check the drafted spec**: a read only pass, on a capable model, that reads the finished spec and returns a critique, writing nothing. Its primary job is decision completeness: values an action must produce whose source the spec never names, and decisions the builder would otherwise invent. The engineer decides whether it runs, from a panel whose recommended option is set by the feature's tier, and decides on each gap it finds. See *After the spec is written*.

Web fetching happens once, when a decision needs it (the Stage (c) landscape and tool discovery checks). The links it returns go into the spec's References for a human to follow; no later AI step (the cross check, `/develop`, `/audit`) fetches them again.

## Asks vs acts

Ask targeted questions before you write the spec (and before spawning any read/fetch helper); spend the budget on substance. Sort every question:

- **INFER**: anything the prompt or codebase reveals (feature vs architecture, the stack, UI in scope, an already chosen provider). Derive, never ask.
- **ASK**: only what the engineer alone knows (requirements, preferences, business rules, compliance scope).
- **RECOMMEND**: anything expertise settles (which provider/library/pattern fits). State the pick, a one line why, and the runner up; they may override. Never a neutral menu, never a silent decision.

Recommendations align with the stack in use (on a BaaS, prefer its auth/storage over new external tools; reuse beats sprawl). Web or mobile alike: infer the platform, never assume web.

That is the intent, not the procedure: how to run the questioning lives in `internal/design-conversation.md`, which Execution below has you read before the first design question.

## Artifact ownership

Spec files in `docs/specs/`, created or updated by this skill only, plus any supporting evidence it produces (inventories, audits), which lives in the spec's `rationale.md` (directory spec) or inline (single file spec), never in the scope folder (`docs/scope/` is owned by `/scope`, not a spec).

Two independent choices, location (repo shape) and shape (decision size):

- **Location = repo shape.** Single repo → `docs/specs/`. Monorepo → `docs/specs/<workspace>/` for a workspace decision, `docs/specs/_root/` for a repo wide one (mirrors the scope). Numbering is per location (scan that dir for the next `NNNN`). Call the resolved location `$SPEC_DIR`.
- **Shape = decision size**, the same in any repo shape. Simple decision: one file `$SPEC_DIR/NNNN-title.md` (everything inline, written tight). An umbrella (related sub decisions), a heavy or foundational decision, or one that warrants a `verify.md` uses the directory shape: `$SPEC_DIR/NNNN-title/` with `index.md` as its top file plus a `rationale.md` beside it (and child specs `NNNN-<child>.md` for an umbrella). The directory carries the number and the top file is `index.md`, so the name is not doubled (`NNNN-title/NNNN-title.md`). Default to a single file.

  A directory spec always has exactly two core files (plus optional `verify.md` and child specs):
  - **`index.md`**: the build spec `/develop` reads: `## Summary`, `## Requirements`, `## Decision`, the design/spec section, `## Build plan`, `## Consequences`, `## Follow-up`, and a one line `## Rationale` pointer to `rationale.md`. For an umbrella it also opens with a `## Structure` manifest listing and linking every child spec (one line each: what it is plus which decision it supports), and holds any cross child contract.
  - **`rationale.md`**: the decision record `/develop` skips: `## Context`, `## Options considered`, `## Rationale`, the `## References` section, and any bulky evidence (inventories, audits) under its own subheading. There is no `research/` folder; all evidence lives here.
  - Child specs (umbrella only) are flat `NNNN-<child>.md` files, each complete enough to build from on its own with a short inline rationale (not its own `rationale.md`); promote a child to its own directory only when it grows heavy. Cross child contracts live in the umbrella `index.md`.
- **One narrow exception into the scope:** after the spec is confirmed, update the matching feature to the ready to build shape (exact edits in *After the spec is written*, step 3), a milestone rollup rather than the atomic task list. No matching feature: offer to enroll one (see the derive tasks step).

**Artifact base.** Specs live under `docs/` by default. If `docs/` is a published docs site (`docusaurus.config.*`, `.vitepress/`, `mkdocs.yml`, Astro Starlight, or Nextra detected), use `.workflow/` instead (`.workflow/specs/`). Follow whichever base already exists (paths here assume `docs/`).

---

## Portability (any OS, any agent)

`git` is the only required CLI; other shell snippets here are reference, so use your agent's file tools (read, search, write, create dir) and your knowledge of today's date. Bundled files (`agent-prompt.md`, `agent-modes/*.md`, `spec-template.md`, `internal/*.md`) are relative to this skill's folder. Without an options picker, ask each question round as plain text with the same options.

## Execution

### Step 0: Topic check (before pre-flight)

If no design topic was provided (`/architect` with no argument or an empty description), ask before doing anything else: "What design decision do you want to work through? Describe the feature, system, or choice you need to design in one or two sentences." The answer is the design topic.

---

### Pre-flight (main model)

Gather these (the `git` commands are literal; everything else uses your agent's file tools):

- **Freshness (teams):** `git fetch` quietly, pick the base branch (`main` if `git rev-parse --verify main` succeeds, else `master`), count commits behind with `git rev-list --count HEAD..origin/<base>`. If >0, warn "pull first" before deciding (a teammate may have added specs or changed this feature).
- **Resolve the spec location** (`$SPEC_DIR`) = the scope workspace mirrored into `docs/specs/`: single repo → `docs/specs/`; monorepo workspace → `docs/specs/<workspace>/`; repo wide → `docs/specs/_root/`. Determine `<workspace>` as the scope does (topic/path/scope row). Create the directory if missing.
- **Today's date**, for the spec's date line.
- **List existing specs in this location**: files named `NNNN-*.md` plus any `index.md` in `$SPEC_DIR`, for numbering (per location) and related decision detection.
- **Count source files** (e.g. `.ts`, `.tsx`, `.js`, `.py`, `.go`, `.rs`, `.java`), excluding `node_modules/`, `.git/`, `dist/`. Informs how much code there is to read, and whether to offload that reading to a `scout` subagent.
- **Read project context**, the source of truth for the stack and community skills: root `AGENTS.md` (fall back to `CLAUDE.md`, else note it missing), plus the nested `<area>/AGENTS.md` for this feature's area if one exists (e.g. `src/auth/AGENTS.md` for an auth feature).
- **Read the build approach for *this* feature**: the delivery strategy that orders and slices the spec's `## Build plan`. Precedence: this feature's scope row `Approach` override if declared, else the project default (root `AGENTS.md` first, else the scope header in `docs/scope/`). The four imply materially different orderings, not the same order relabeled: **Tracer Bullet** stands up a thin end to end thread through every layer first, then thickens; **Skateboard** builds the thinnest usable whole first, then grows; **Facade** leads with the UI shell on placeholder data and defers the migration (a prototype path); **Journey** completes one user path's tasks fully before the next. A project specific variant is possible. If neither records one, default to end to end Tracer Bullet slices for production work and note the assumption in the spec.
- **Locate the linked scope feature (if any):** cheaply scan `docs/scope/` filenames/headings (including per workspace subdirs) for a feature matching this topic; open only the single scope file containing it (`scope.md`, or the matching `<epic>.md` in a split). If found, read that row's intent plus any acceptance criteria seeds (they seed Stage (a)) and remember the file/row for the derive tasks and linking steps; this also settles feature linked vs standalone status. If no row matches, note the standalone decision path and don't create one now.
- **(Optional)** list installed skills dirs for availability only (`.claude/skills/`, `.agents/skills/`, `skills/`). Relevance is decided by AGENTS.md plus the feature, not name matching.

From the spec list (paths relative to `$SPEC_DIR`):
- **Next number**: highest existing + 1, zero padded to 4 digits; `0001` if none (an umbrella directory counts as one number). Collision guard (teams): list `$SPEC_DIR` again immediately before you write; if the chosen `NNNN` exists, bump to the next free number, so no existing spec is overwritten; after writing, confirm no concurrent run took the same number.
- **Filename / shape**: `kebab-case` slug from the topic, max 5 words, no articles, lowercase.
  - Simple decision → `$SPEC_DIR/NNNN-kebab-title.md`.
  - Umbrella (splits into ≥2 related sub decisions) → directory `$SPEC_DIR/NNNN-kebab-title/` with `index.md` (the umbrella decision listing its children), `rationale.md` (the reasoning + any inventories/audits), and child specs `NNNN-child.md` inside it. Decide from the topic's breadth before you write, and hold the shape in mind as you write.
- **Related specs**: two passes so this stays cheap as specs accumulate. First read only the title line of each existing spec; then read the first 20 lines (title, status, opening of Context) of just the few whose title plausibly overlaps this topic, to confirm. Flag matches.
- **Child of umbrella detection**: if the topic is a sub decision of an existing umbrella (`$SPEC_DIR/NNNN-<umbrella>/`), e.g. one that surfaced while building under it, place the new spec inside that directory as the next child (`NNNN-child.md`) and add it to the umbrella's `index.md` list, not a new top level spec. Same path when `/develop` hits a decision partway through a build. Tell the engineer where it's going.
- **Update/supersede detection**: if an existing spec clearly overlaps the topic (same domain, system, decision), or the engineer asks outright to update or supersede a named spec, then before the staged conversation present a decision panel (plain text options where the agent has no picker; the picker adds Other automatically): "I found an existing spec that may overlap: `[path]`, [title]. How should I treat this?", options: **New decision (create a new spec)** · **Update the existing spec in place** · **Supersede it (a new spec replaces it)**. Default to the "(recommended)" option by overlap strength (nearly identical → Update or Supersede; adjacent → New). On update or supersede: set the operation, read the existing spec in full, and skip the staged conversation for an in place update. On supersede, write the new spec and set the old spec's status to `Superseded by [NNNN](NNNN-title.md)`.
  - **Assumed spec found**: if the overlapping spec's `**Status**:` is `Assumed`, this is a ratify, not the panel above. Follow *Ratify an assumed decision*.

**Community skills** come from the project's `AGENTS.md`, never a hardcoded name table (names and stacks change). Project wide skills/conventions live in root `AGENTS.md`, area specific ones in the nested `<area>/AGENTS.md` (maintained by `/audit` and `/sync`). Their `## Agent skills` section lists each installed skill as a bullet with its location and a one line note on what it governs; pick out only the skills relevant to *this* feature and note each one's path, to open on demand while writing only if it materially shapes the decision. Available ≠ relevant: you may list the installed skills dirs to see what exists, but relevance comes from the feature plus `AGENTS.md`. A clearly relevant installed skill not yet referenced in `AGENTS.md` is used anyway and flagged (spec Follow-up) for the right context file: root if project wide, nested `<area>/AGENTS.md` if area specific. Whatever the context files show the project already uses (a BaaS, an ORM, a payment provider, an auth library) is what your library/provider recommendation builds on; a genuinely better option that is not installed goes in a spec Follow-up rather than being silently assumed.

**Workflow skills** (never treat as community skills): `audit`, `architect`, `scope`, `develop`, `check`, `test`, `document`, `debug`, `sync`, plus new workflow skills as they're created.

---

### Scope validation, framing, and staged design conversation

For create or supersede operations this is a gate: read `internal/design-conversation.md` in full before you ask the engineer a single design question, and follow it. It holds Scope validation (including the already built documentation path), Framing, and the staged design conversation; *Asks vs acts* above is only the intent. An in place update skips it.

### Write the spec (main thread)

After the staged conversation, you write the spec yourself; nobody is spawned to draft, research, or critique it. Resolve this skill's folder to an absolute path and read three files now (only now, so they don't sit in context through the interview): `agent-prompt.md` (the writing guide, the rules for every mode, and the report format), `spec-template.md`, and the one mode file matching the inferred mode:
- `FEATURE` → `agent-modes/feature.md`
- `ARCHITECTURE` → `agent-modes/architecture.md`
- `ENHANCEMENT` → `agent-modes/enhancement.md`
- `CROSS-CUTTING` → `agent-modes/cross-cutting.md`

The spec draws on the design conversation answers, the pre flight results (location, number, shape, date, related specs, project context, build approach, relevant community skills, and the existing spec on an update or supersede), the mode file, and the template; `agent-prompt.md` opens by naming them. From `spec-template.md` use the part between `=== SPEC TEMPLATE START ===` and `=== SPEC TEMPLATE END ===` (the section structure and field guidance); its trailing sections (`## Filename conventions`, `## Status values`, the umbrella and directory notes, `## Writing rules`) are your own guidance, and you already resolved the filename, shape, and initial `**Status**:` in pre-flight (the status rule is in `agent-prompt.md`). Do not edit `spec-template.md`.

**References:** write the `## References` section and `(basis: …)` citations at the `REFERENCES_LEVEL` chosen in Stage (c), per *On sourcing and citations* in `agent-prompt.md`; the Stage (c) checks ran once, and nothing is fetched now. Only if Stage (c) never ran (e.g. the documentation path), present the References consent panel now (recommended pick `No references, keep it clean`) and set `REFERENCES_LEVEL` to `none` or `sources` (`sources+links` is not offered, since no fetch runs at write time).

For a large ENHANCEMENT or CROSS-CUTTING codebase, offload the code reading to a `scout` subagent per *Subagents* and write from its map.

---

### After the spec is written

Once the spec file exists, read `internal/after-subagent.md` and follow it: checking the spec yourself, the cross check offer, confirmation, status ratification, scope linking, and the final spoken summary.

### Ratify an assumed decision

When the topic resolves to an existing `Assumed` spec (the engineer built first via `/develop`'s escape hatch and is now ratifying, often phrased `/architect <feature>: ratify …`), pre-flight will find that spec. Read it in full: its `## Owed decision`, `## Assumption built on`, and `## Code area` tell you what was decided provisionally and where the code lives. Then run the normal design conversation, anchored to what was actually built, and deliberate the decision properly. Two outcomes:

- **The assumption holds.** Fill in the real decision content (Context, Options considered, Decision, Rationale, the design section, Consequences) so the spec becomes a genuine deliberated record, and clear `Assumed`: set the `**Status**:` line to the feature's lifecycle state (`In Progress` if the feature is built but not yet `done`, `Accepted` if it is already verified and tested). `/develop` then closes it to `Accepted` at `done` as usual.
- **The assumption was wrong.** Write a corrected spec (`create` or `supersede`) with the real decision, mark the assumed spec `Superseded by [NNNN](…)`, and tell the engineer the build rests on a wrong assumption and should be redone against the corrected spec.

Either way, ratification is how an `Assumed` spec leaves that state: `/develop` records the assumption, `/architect` confirms or corrects it and supplies the reasoning. A ratify run ends with no spec left `Assumed`.

---

## Reference files

- `spec-template.md`: the spec section structure (read at write time)
- `agent-prompt.md`: the spec writing guide (read at write time)
- `agent-modes/*.md`: mode specific writing instructions (read only the matching mode file, at write time)
- `internal/design-conversation.md`: the design conversation (read before the first design question, on create/supersede)
- `internal/tool-discovery.md`: the Agent Skill and MCP offer (read only when the stack walk settles a new tool; it asks before it searches, and the registry fetch then runs in a `researcher` subagent)
- `internal/after-subagent.md`: the completion flow (read only after the spec is written)
- The staged design conversation is generated per feature (stages a to f), not stored; there are no canned question lists. If a topic is too vague to generate from, narrow it first (scope validation, or one clarifying question) rather than falling back to generic MCQs
