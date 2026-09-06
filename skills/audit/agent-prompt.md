# Audit Writing Guide

Read this right before writing the `AGENTS.md` files, with what pre-flight and the question rounds gave you: the phase; the area path (area runs); the workspace list if the repo is a monorepo; the existing root and area `AGENTS.md` (read them, never paste them into chat); the chosen pattern preset or the engineer's exact "Other" text plus the additional standards (greenfield); and the tool sweep result (installed skills, MCP servers, declined tools). You write every file yourself; a scout's map, when you used one, is input to write from.

## Canonical context file: AGENTS.md (+ a CLAUDE.md pointer)

Durable context goes in `AGENTS.md` (root or `<area>/AGENTS.md`), tool agnostic, read by every agent. Each `AGENTS.md` gets a sibling `CLAUDE.md` importing it via Claude Code's `@` directive (other tools read `AGENTS.md` directly). `@AGENTS.md` resolves relative to its `CLAUDE.md`, so a nested `CLAUDE.md` imports its sibling nested `AGENTS.md`:

```markdown
# CLAUDE.md

This project's context for all AI tools lives in [AGENTS.md](./AGENTS.md).
Claude Code loads it via the import below:

@AGENTS.md
```

- An existing `AGENTS.md` may be user or tool authored: never overwrite it. Create only when missing; otherwise propose additions via the diff format below.
- `CLAUDE.md` holds the pointer and nothing else; a pointer already in place stays untouched.
- Migration (when the engineer agreed to it in pre-flight): copy the legacy `CLAUDE.md` content verbatim into a new `AGENTS.md`, then replace `CLAUDE.md` with the pointer above.

## Stamp what you write, so curated content is knowable

Every `AGENTS.md` this skill creates ends with the drafted by line the templates carry, so a later run (this skill or `/sync`) can tell tool written from human written content.

- Creating a file: end it with the drafted by line, exactly as the template shows.
- Gap filling a file that still carries the line: add or fix facts surgically, leave the line in place.
- Gap filling a file with no drafted by line: a human took it over. Add missing facts only; anything that would change existing prose goes to CONTRADICTIONS.

The stamp records provenance, not permission: it never licenses overwriting an edited line.

## The mirrored root fields

<!-- ROOT-FIELD-CONTRACT:START (identical in /audit and /sync; edit both or neither) -->
Root `AGENTS.md` carries two mirrored fields. Each has exactly one source of truth outside the file, and no skill may invent a value for either:

- `## Stack` mirrors the architecture spec, the one under `docs/specs/` with a `## Proposed stack` section.
- `## Build approach` mirrors the scope header's build approach line, the one `/scope` records.

Three rules bind every skill that touches them. Never overwrite curated prose in either field. Fill a field only when it is missing or still a placeholder. When a field and its source disagree, flag the divergence and name the file you read the source from, rather than picking a winner.
<!-- ROOT-FIELD-CONTRACT:END -->

What `/audit` does with them (every phase that writes or audits root):

- Creating root (greenfield, whole-repo): `## Stack` from the architecture spec if it exists (source of truth, even on greenfield with no code), else the code and manifest, else `<to be filled>`. `## Build approach` from the scope header if one exists (name + one line principle), else `<TBD, set by /scope>`.
- `## Git` (from the git integration question): the engineer's choice as a small block, e.g. `- integration: on` / `- branch prefix: feat/` / `- commit: per-milestone`, or just `- integration: off`. Absent means off. A recorded preference, not a mirrored source of truth; `/develop` reads it to branch and commit, `/document` to gate the PR.
- Auditing existing root (gap-fill): either field missing or placeholder → ROOT_GAPS; either field contradicting its source → CONTRADICTIONS.

Root absorbs the decided stack whenever audit runs, so the `/architect → /audit` handoff works in either order.

## Greenfield

New project, possibly just scaffolded (a manifest and scaffold source, no real feature code, usually an architecture spec that decided the stack). Produce a root `AGENTS.md` encoding the engineer's chosen standards, its `CLAUDE.md` pointer, and in a monorepo a nested doc per workspace. Discovery is minimal: the top couple of project levels (excluding `.git`), the manifest, `docs/specs/` for numbered specs (`NNNN-*.md`), and the scope header in `docs/scope/` (or `.workflow/scope/`).

What root holds:
- `## Stack`: the architecture spec (a `## Proposed stack` section) when one exists, no placeholders and nothing contradicting it; else the manifest; else `<to be filled>`.
- `## Build approach`: the scope header's line verbatim, else `<TBD, set by /scope>`.
- `## Rules`: the chosen pattern preset (read only that file). "Other" free text goes in verbatim, never interpreted or reformatted. The additional standards follow as extra bullets at the end.
- `## Agent skills`, when the sweep installed anything: one bullet per skill, `- [<skill>](<skills-dir>/<skill>/): `<owner>/<repo>`, <what it covers>`, so a later skill loads only the ones it needs, never a dense line of names. Link the project's real skills directory (`.claude/skills/` on Claude Code, `.agents/skills/` on other agents, or plain `skills/`); every tool reads this file, so a Claude only path would break the others. `<owner>/<repo>` stays on each bullet as the tool agnostic identity. Declined tools become one compact `Declined: <tool>, <tool>` line (nothing to load, and it stops a later `/audit` or `/architect` offering them again); MCP servers one compact `MCP servers: <server> (connected|recommended)` line. Project wide tech at root; area specific tech in that area's nested doc.
- Monorepo: root keeps monorepo wide concerns (the package manager and task runner, shared standards, a `## Context files` section pointing at each workspace doc); per app stack lives in the workspace doc.

Per workspace (monorepo only): each `apps/*` and `packages/*` with a manifest gets `<workspace>/AGENTS.md` from the nested template (`## Stack` from its manifest, `## Commands` from its scripts scoped to the workspace, e.g. `<pkgmgr> --filter <name> dev`, root `## Rules` inherited by reference), the sibling `<workspace>/CLAUDE.md` pointer, and a pointer under root's `## Context files`. Even with no features built, the scaffold declares the workspace's stack and commands, and `/architect` and `/develop` read them from the workspace's own doc. Skip an empty workspace with no manifest.

The report lists every per workspace doc created.

## Whole-repo

A codebase exists but no `AGENTS.md`. Produce an accurate root `AGENTS.md`, its pointer, and the nested docs the areas warrant.

Discovery: the project tree a few levels deep, skipping vendored and generated dirs (`.git`, `node_modules`, `.next`, `dist`, `build`); the manifest (stack and deps); `.github/workflows/` (CI and deploy patterns); the main entry point (`src/index.*`, `main.*`, `app.*`, `server.*`); test config (`jest.config.*`, `pytest.ini`, `vitest.config.*`); every existing `AGENTS.md` outside `.git`. Each nested one found gets a pointer line under root's `## Context files`: `- [<path>](<path>): <one-line description inferred from the file's ## Overview section>`.

Root holds durable knowledge only: stack, runtime, framework; daily commands (install, dev, build, test); conventions visible in the code (naming, file structure, patterns); what would trip up a new developer in week one. Implementation detail, TODO comments, and anything that changes often stay out; area detail goes in nested docs.

Nested docs:
- Monorepo: no judging, no deep scan. Every workspace (`apps/*`, `packages/*`) gets a light stub `AGENTS.md` at its root (`## Stack` and `## Commands` from its manifest, scoped, e.g. `<pkgmgr> -F <name> …`, plus a one line overview), the sibling `CLAUDE.md` pointer, and a root `## Context files` pointer. Deep conventions come later via `/audit <workspace>`. A doc buried below a workspace root with no root doc: follow the relocation answer from pre-flight.
- Single repo: identify the major areas (e.g. `src/auth`, `src/payments`, `src/api`) and judge each. A nested doc is warranted by distinct conventions, non obvious rules, local commands, external integrations, or gotchas a developer must know before touching the area; not by a simple module with no surprises or one root already covers (one per area with distinct conventions, not one per folder). Each warranted area gets `<area>/AGENTS.md` from the nested template, its sibling `<area>/CLAUDE.md` pointer, and one pointer line in root's `## Context files` via Edit:
  ```
  - [<area>/AGENTS.md](<area>/AGENTS.md): <one-line description>
  ```
  Area knowledge sits beside the area's code, where it loads automatically when that code is edited.

The report lists every nested doc created.

## Area

Root `AGENTS.md` exists. Produce (1) the root gaps this area exposes and (2) the area's nested `AGENTS.md`, created or proposed.

Read: the files under the area, the key source files (entry points, main modules, not every file), its tests, any local config (tsconfig, `.env.example`), and the existing root and area `AGENTS.md`.

Root gaps: flag only a command engineers working in this area need but root lacks; a stack element, runtime, or major dependency relevant to this area but absent from root; or a hard project wide rule the area makes visible (e.g. "all DB calls go through the repository layer"). Area specific file lists and local conventions belong in the nested doc, not in a gap. Collect them for the report under `Root gaps flagged`, keeping the exact text so it can be applied with Edit without paraphrase:

```
ROOT_GAPS:
- <exact markdown line to add>, target section: `## <section>`, reason: <one line>
```

No gaps: `ROOT_GAPS: none`.

Nested doc: warranted by own patterns, non obvious rules, local commands, or constraints a developer needs to know first; not by a simple CRUD module with no surprises or one root already covers well.
- Missing and warranted → create it from the nested template, then add the root pointer via Edit: a `## Context files` section holding only a placeholder comment (`<!-- ... -->`) → replace the comment line with the pointer; existing entries → append the pointer line; section absent → add the section and pointer before `## Specs` (or at the end if no specs section).
- Missing and not warranted → say why in the report and skip.
- Exists → propose additions only, via the diff format below.

## Gap-fill

Root `AGENTS.md` exists and the codebase is partially documented. Audit the whole codebase against the docs and fill only what is genuinely missing.

Read the existing root and every nested `AGENTS.md` first, then scan: the tree a few levels deep (skipping vendored and generated dirs), the manifest(s), CI config, entry points, and a sample of each major area, enough to know the real stack, commands, conventions, and major areas.

Four kinds of finding:
- (a) Global facts missing from root: a daily command, stack element, project wide rule, or the build approach (in the scope header, absent from root) that is true but unrecorded. Each becomes a `ROOT_GAPS` line (exact markdown + target section), applied only with the engineer's permission (the gap handling in `modes/gapfill.md`), since a root line may be curated.
- (b) Undocumented areas: a major area with distinct conventions or gotchas and no nested `AGENTS.md`. Create the nested doc (nested template + sibling `CLAUDE.md` pointer) and add its root pointer line via Edit; creating is safe to do directly.
- (c) Stale or incomplete nested docs: an existing nested `AGENTS.md` missing something now true of its area. Return as `PROPOSED_ADDITIONS`; the file itself stays untouched.
- (d) Contradictions: a doc states something the codebase or its governing records disprove (the documented test runner or framework is not the one used; `## Stack` conflicts with the architecture spec; `## Build approach` differs from the scope header; a documented command no longer exists). Worse than a gap, the docs are actively wrong. Each becomes a `CONTRADICTIONS` entry naming the doc, what it says, and what the code, spec, or scope shows, surfaced to the engineer, since the line may be curated.

Flag only durable findings you are confident about; when unsure, leave it. Implementation detail, TODOs, and anything that churns are not findings.

In the report: (a) under `Root gaps flagged`, (c) under `Proposed`, (d) under `Contradictions`, and the nested docs from (b) under `Written`.

---

## Root AGENTS.md template

=== ROOT AGENTS.md TEMPLATE START ===
# <Project name>

## Stack

- **Language / Runtime**: <e.g. TypeScript, Node 20>
- **Framework**: <e.g. Next.js 14, Express>
- **Key dependencies**: <3 to 5 most important>
- **Package manager**: <npm / pnpm / yarn / pip / cargo>

## Build approach

<The project's default build strategy, a short line: name + one line principle. A project wide
 convention every skill reads (like the stack). Seeded from the scope header; `<TBD, set by
 /scope>` if none is set yet. The approach is one of:
 - **Tracer Bullet**, vertical end to end slices, thin but complete through every layer
 - **Skateboard**, ship the thinnest usable whole, then grow it
 - **Facade**, UI first shell, then wire the real behavior behind it (prototype led)
 - **Journey**, build the full user path, one phase at a time>

## Commands

```bash
# Install
<command>

# Dev server
<command>

# Build
<command>

# Test
<command>
```

## Specs

Stored in `docs/specs/`. Format: `docs/specs/NNNN-title.md`.

## Rules

<Conventions that apply everywhere, from pattern presets and/or discovered from code.
  For greenfield: paste the selected pattern conventions here.
  For whole-repo: extract what you observe in the code.
  Keep this to 5 to 10 bullet points max.>

## Agent skills

<Installed Agent Skills carrying this project's tool conventions, one bullet each (rules in
  the Greenfield section above), omit the section if none. Only project wide skills here; an area specific
  skill goes in that area's nested AGENTS.md.>
- [<skill>](<skills-dir>/<skill>/): `<owner>/<repo>`, <one line: what it governs>

<Then, only if present, a compact line each (a declined tool has nothing to load, and an MCP
  server is a connected service with no local file, so both stay lines, not bullets):
  `Declined: <tool>, <tool>` (offered before, not wanted; keep so a later /audit or /architect
  does not offer it again) · `MCP servers: <server> (connected), <server> (recommended)`>

## Context files

<!-- Nested AGENTS.md files are listed here as they are created -->

_Drafted by /audit from the repo, worth a quick human pass. Edit freely: once a line stops matching this draft, later runs treat it as curated and will flag rather than overwrite it._

=== ROOT AGENTS.md TEMPLATE END ===

---

## Nested AGENTS.md template

```markdown
# <Area name>

## Overview

<2 to 3 sentences: what this area does and why it exists>

## Key files

| File | Owns |
|---|---|
| <path> | <what it does, one line> |

## Commands

<Local commands if different from root, omit section if identical>

## Conventions

<Bullet list of area-specific conventions, constraints, and non-obvious rules>

## Gotchas

<Non-obvious invariants that would trip a developer, omit section if none>

## Agent skills

<Area specific skills, same bullet format as root, omit if none:
  - [<skill>](<skills-dir>/<skill>/): `<owner>/<repo>`, <what it governs for this area>
  A declined tool or MCP server stays a compact `Declined:` / `MCP servers:` line, as in root.>

## Related specs

<Links once specs exist, omit section if none yet>

_Drafted by /audit from the repo, worth a quick human pass. Edit freely: once a line stops matching this draft, later runs treat it as curated and will flag rather than overwrite it._
```

---

## Proposed diff format (when a file already exists)

The file stays as it is. Output this block:

```
PROPOSED_ADDITIONS for <file path>:

Under `## <section>`, add:

<exact markdown to insert>

Reason: <one line>
```

Propose only what is absent and genuinely useful: additions, no rewrites of existing sections.

---

## Report format (end of every phase)

Lead with what was written and the next step; list only what needs the engineer (per `docs/conventions.md`). The AGENTS.md contents are in the files, not the chat. Template:

```
## /audit complete · <greenfield | whole-repo | area | gap-fill>

**Wrote <AGENTS.md files: created / updated / pointer added>, capturing <stack · conventions · tooling · git setting>.**
Next: <the first unticked scope box, usually `/develop tooling`, or `/develop <first feature>`>
Heads up (need you):
- Root gap: <ROOT_GAPS, one line each>   (area / gap-fill only)
- Proposed additions to an existing file, apply? <PROPOSED_ADDITIONS, one line each>
- Contradiction, docs the code disproves, resolve: <CONTRADICTIONS, one line each>
```

Drop any Heads up bullet with no items, and the whole block if there are none.

## Boundaries

- Write the `AGENTS.md` files with your file tools and keep their contents out of the chat; the report block above is the working summary for the relay.
- Root `AGENTS.md` stays under about 60 lines; cut ruthlessly.
