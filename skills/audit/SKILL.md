---
name: audit
allowed-tools: Bash, Read, Grep, Glob, Write, Edit, Agent, AskUserQuestion
description: "Run /audit on a greenfield project, an existing codebase with missing docs, or one area (/audit src/auth) to bootstrap the project's AI context, the AGENTS.md files every later skill reads. Writes tool agnostic AGENTS.md plus thin CLAUDE.md pointers, adding only what is missing; never overwrites curated content."
---

## Output style (plain words, no dashes)

<!-- OUTPUT-STYLE:START -->
Write everything this skill produces, files and messages alike, in plain simple language: short sentences, commas or parentheses where a dash would go (no em dash, no en dash). Talk to the reader as `you`, warm and direct like a colleague, and present every step as a recommendation they may run or skip, never an order. Keep technical terms that carry real meaning and explain each in plain words. When you report what you did, claim only what a tool result in this run shows, and say plainly what you did not verify.
<!-- OUTPUT-STYLE:END -->

## What this skill does

The context bootstrapper: writes the `AGENTS.md` files every later skill and AI tool reads.

- Greenfield (no code yet): ask for coding standards, seed root `AGENTS.md` from the answers plus the build approach (name and one line principle) from the scope header if `/scope` set one. Runs after the project is scaffolded with its chosen stack (`/scope` → `/architect` decides the stack → scaffold → `/audit`); earlier is premature.
- Brownfield, undocumented (code, no `AGENTS.md`): scan the whole project, write root `AGENTS.md` and nested `<area>/AGENTS.md` files, judging what is global (root) vs area specific (nested).
- Brownfield, partially documented: check existing root and nested docs against the whole codebase; add only what is missing (new global facts, nested docs for undocumented areas); curated content stays as written.

Does not create specs (/architect owns those), maintain files after changes (/sync owns that), or write the feature scope (/scope owns `docs/scope/`).

## Context file convention (AGENTS.md is canonical)

Durable context lives in the tool agnostic `AGENTS.md` (root and nested); every agent (Codex, Cursor, Claude Code, and others) reads it. `CLAUDE.md` is only a one line pointer whose entire body imports the sibling `AGENTS.md` via Claude Code's `@` import (exact pointer body in `agent-prompt.md`); content is never duplicated across the two.

- Write knowledge into `AGENTS.md`. Create it when missing. An existing `AGENTS.md` may be user or tool authored, so it is never overwritten: gap fill it, with permission.
- Migrate legacy content: a `CLAUDE.md` with content but no `AGENTS.md` → ask permission, move its content into a new `AGENTS.md`, replace `CLAUDE.md` with the pointer. Curated content is never silently discarded.
- Root stays short and global; nested `AGENTS.md` only for meaningful areas with real conventions.

## Scope

An area path argument (e.g. `auth`, `src/payments`) triggers Phase 3. With no argument, the pre-flight signals below route to Phase 0 (ambiguous: ask new vs existing), Phase 1 (greenfield: ask standards, seed root), Phase 2 (established, no root AGENTS.md: whole-repo scan), or Phase 4 (root AGENTS.md exists: gap-fill). A legacy `CLAUDE.md` with content but no `AGENTS.md` is migrated, then treated as Phase 4.

## Acts vs asks

Phase 1 asks coding standards questions via MCQ before creating root AGENTS.md. Phase 2 acts immediately, no questions; it writes root and the nested docs it judges warranted. Phases 3 and 4 act to explore but ask permission before modifying an existing root AGENTS.md or migrating a legacy CLAUDE.md; Phase 4 reports nested doc creation for undocumented areas first, then applies on confirmation.

## Artifact ownership

The `AGENTS.md` files hold the content: create root if missing (Phase 1, 2) and `<area>/AGENTS.md` if missing and warranted, by judgment (Phase 2, 3, 4); when one exists, gap fill or propose additions with permission. The `CLAUDE.md` files are pointers only (root and area), created if missing; a legacy one with content is migrated into `AGENTS.md` with permission. When creating a nested `AGENTS.md`, add exactly one pointer line to root `AGENTS.md` under `## Context files`: `- [<area>/AGENTS.md](<area>/AGENTS.md) (<one-line description>)`. One per area with distinct conventions, not one per subfolder.

## Portability (any OS, any agent)

`git` is the only required CLI; other shell snippets are reference, use your agent's file tools to list, count, and check existence. Bundled files (`modes/*.md`, `agent-prompt.md`, `patterns/*.md`) live in this skill's folder; resolve it to an absolute path. No option picker? Ask each multiple choice question as plain text with the same options.

## Execution

The main thread writes every `AGENTS.md` itself. Two read only subagents, both on a fast, low cost model: a scout for a large scan, and a researcher for the Agent Skill and MCP sweep (`modes/tool-skills.md`). The scout it returns a compact map (stack, commands, major areas, conventions, gotchas) the main thread writes from. A small scaffold or single area needs no scout. Read `agent-prompt.md` (the writing guide and templates) plus, in Phase 1, the chosen pattern preset right before writing, not during pre-flight.

### Pre-flight (main thread, before anything else)

Gather several signals; a file count alone misleads (a scaffold inflates it, an unfamiliar language zeroes it):

- Context files: root `AGENTS.md` present → `ROOT_EXISTS`; a `CLAUDE.md` with content only → `ROOT_LEGACY`; neither → `ROOT_MISSING`.
- Source count across common ecosystems (`.ts/.tsx/.js/.jsx/.py/.go/.rs/.java/.rb/.swift/.kt/.php/.cs/.dart/.ex/.exs/.scala/.c/.cpp/.h/.lua/.clj`), excluding vendored or generated dirs (`node_modules`, `.git`, `dist`, `build`) and config files (`*.config.*`).
- Established signals: `git log --oneline` for history depth; a real manifest (`package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `composer.json`, `*.csproj`, `pubspec.yaml`, `mix.exs`, `Gemfile`).
- Monorepo: workspace markers (`pnpm-workspace.yaml`, `turbo.json`, a `"workspaces"` field in `package.json`) or `apps/*/package.json` / `packages/*/package.json` near the root.
- Workflow setup (`WORKFLOW_SETUP`): root `AGENTS.md` missing while the workflow has already decided the stack, meaning an architecture spec under `docs/specs/` (a `## Proposed stack` section) and/or a "Stack and architecture" (or similar foundational scaffold) feature in `docs/scope/`. This is the intended greenfield order (`/scope` → `/architect` decides the stack → `/develop` scaffolds it → `/audit`): the manifest and source that now exist are the scaffold, not an existing codebase.

Pick the phase, checking conditions in this order. The workflow setup signal outranks the raw code count, because a fresh scaffold has a manifest and source files yet is still greenfield, and reading it as brownfield would skip the standards questions. Truly brownfield means real feature code, real history, and no workflow setup in progress. Anything ambiguous goes to Phase 0; a maybe greenfield project is never defaulted to brownfield.

| Condition | Phase |
|---|---|
| Area path given as argument | Phase 3 |
| `ROOT_EXISTS` (or `ROOT_LEGACY` after migration) | Phase 4 |
| `ROOT_MISSING` and `WORKFLOW_SETUP` | Phase 1, even though a manifest and scaffold source exist: ask the coding standards, seed root from the spec's stack |
| `ROOT_MISSING`, no `WORKFLOW_SETUP`, no source files and no manifest | Phase 1 |
| `ROOT_MISSING`, no `WORKFLOW_SETUP`, real feature code (source ≥ 10 or a manifest, ≥ 2 commits, clearly not just scaffold) | Phase 2, any language |
| `ROOT_MISSING`, no `WORKFLOW_SETUP`, code that looks like untouched scaffold, or ≤ 1 commit, or you can't tell | Phase 0, ask |

Monorepo: root plus a light stub per workspace, deepened on demand. Each workspace (`apps/*`, `packages/*`) is a first class area whose primary doc lives at the workspace root (`packages/api/AGENTS.md`), never deeper. A whole-repo run writes the repo root `AGENTS.md` (monorepo wide tooling, shared conventions) plus a stub per workspace from its manifest, no code scan, with root pointers; the full conventions, gotchas, and key files scan happens on `/audit packages/api` (Phase 3) or the first build there. A spot inside a workspace that warrants its own doc (`packages/ui/src/mdx/`) gets one in addition to the workspace root doc, linked from it. A doc buried in a workspace with no workspace root doc: ask "`packages/ui` has a context file at `src/mdx/` but none at its root. Move it up to `packages/ui/AGENTS.md`, or keep it as a nested doc under a new `packages/ui/AGENTS.md`?" On move, relocate it to the workspace root. On keep, create the workspace root `AGENTS.md` and keep the deep one, linked from root. Carry the workspace list into the write step.

Legacy migration (any phase): on `ROOT_LEGACY`, before proceeding ask permission: "I found a `CLAUDE.md` with project context but no `AGENTS.md`. I'll move its content into a new `AGENTS.md` (so all tools read it) and replace `CLAUDE.md` with a pointer. Proceed?" On yes: copy the content verbatim into `AGENTS.md`, then replace `CLAUDE.md` with the pointer; `AGENTS.md` now exists, so continue as Phase 4 (gap-fill). On no: leave both untouched and continue without migrating. Same for any nested `<area>/CLAUDE.md`.

### Route to the selected phase

Phase 0 (ambiguous) is handled inline below. For Phases 1 to 4, read only the matching mode file, then follow it:

- Phase 1 (greenfield setup) → `modes/greenfield.md`
- Phase 2 (whole-repo scan) → `modes/whole-repo.md`
- Phase 3 (area scan) → `modes/area.md`
- Phase 4 (gap-fill) → `modes/gapfill.md`

The greenfield and whole-repo modes additionally read `modes/tool-skills.md` for the Agent Skills / MCP sweep; area and gap-fill runs skip it.

### Phase 0: Classify (only when pre-flight is ambiguous)

Ask once via your agent's interactive option picker (`AskUserQuestion` on Claude Code), or plain text with the same options. Mark one option `(recommended)` by whichever signal is stronger (a scaffold like tree with a manifest but little history leans New; real feature code and deep history leans Existing); the picker adds a free text custom slot last:
- question: "I can't tell if this is a new project or an existing codebase (<state why: e.g. 'a manifest exists but I see no source in a language I recognise', or 'files look like untouched scaffolding'>). Which is it?"
- header: "Project state"
- options: 1. `New project`, "I'll ask for your coding standards and seed the context." → Phase 1 (read the manifest/scaffold for the stack; still ask standards). 2. `Existing codebase`, "I'll scan what's here and document it." → Phase 2.

### After all phases

If no `AGENTS.md` was written when it should have been (the file is missing or empty), report the failure and do it again rather than relaying a success it didn't produce. Otherwise relay the report: what was discovered (2 to 4 bullets), what was written (file paths), what was proposed or skipped (if existing files were found).

## Reference files

- `agent-prompt.md`: the writing guide, per phase, with the `AGENTS.md` templates and the report format; read at write time.
- `patterns/*.md`: the four coding style presets Phase 1 offers.
