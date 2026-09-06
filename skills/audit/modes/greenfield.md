# Audit Mode: greenfield setup (Phase 1)

Trigger: greenfield, including the workflow setup case (a stack spec exists but no root AGENTS.md), or Phase 0 → `New project`. A manifest and scaffold source may exist; that is the scaffold, not an existing codebase, so the standards questions still run.

Order: read the real scaffold first (manifest, config, installed tools), since every question is tailored to it; the Tool skills sweep (`modes/tool-skills.md`) runs alongside the questions as that file describes; write last.

## Ask coding patterns and tooling

Decision panels, up to 4 per round, as many rounds as it takes. Every panel has exactly one `(recommended)` option and ends with a free text custom slot (Claude Code's picker adds "Other" itself; a plain text fallback lists it last). This is the one place conventions and tooling get set, so the split between asking and inferring is fixed:

- Inferred from the scaffold, never asked: language, runtime, framework, and package manager (the manifest), and the stack (the architecture spec). A tool already installed (linter, formatter, test runner, CI config) is listed first as the recommended option, not asked as an open choice.
- Asked: every item in the two lists below that the scaffold leaves open, phrased for the actual language and framework. Skip a question the stack settles (no type strictness for an untyped language, no CI question for a throwaway prototype); add a stack specific convention worth pinning.

`/audit` records the choices and installs nothing; installing (packages, config, `pre-commit` hooks, CI) is the `/develop tooling` sub task that follows.

Architecture & code conventions:
- Architecture style: present all four preset options without reading their files into context yet: Clean Architecture (`patterns/clean-architecture.md`), Functional (`patterns/functional.md`), Domain Driven Design (`patterns/domain-driven.md`), and SOLID OOP (`patterns/solid-oop.md`). Only the chosen preset file is read, at write time.
- Type strictness (typed languages only): `strict` (no `any`, exhaustive types) · `gradual` (strict for new code) · `loose`.
- Module & folder structure: `folder-by-feature` (colocate by feature) · `by-layer` (controllers/services/repos) · match what the scaffold already set.
- Additional code standards (multi select): documented public APIs · a consistent error handling pattern · validate env vars at startup · named exports only (no default exports) · consistent naming conventions · accessibility baseline on UI (WCAG AA) · conventional commit messages.

Tooling (asked here, installed by `/develop tooling`):
- Linting & formatting (adaptive): the standard linter + formatter for this stack (suggested; list an already installed one first) · a specific alternative · minimal for now.
- Checks before commit: lint + format + typecheck on every commit (suggested) · format only · none.
- Testing gate (captured as the convention, the runner is set up by `/test`): unit + integration with a framework (suggested) · typecheck + manual `/check verify` only · tests first (TDD).
- Continuous integration: a basic CI check on push (lint, typecheck, test) (suggested) · not yet · already configured.
- Git integration (recorded as the `## Git` block in AGENTS.md): let the workflow branch per feature, commit as milestones land, and drive PRs (`on`, suggested for solo/most) · manage git yourself (`off`). If `on`, also capture `branch prefix` (default `feat/`) and `commit` granularity (`per-milestone` (suggested) · `end-of-build` · `manual`). Push and PRs always confirm regardless. On `on`, if the project is not yet a git repo (`git rev-parse` fails), run `git init` now and offer an initial commit of the scaffold and docs, so the repo exists from the moment integration is enabled. On `off`, the engineer owns git: no init.

## Write

Carry into the write step: the chosen preset as the absolute path of its `patterns/*.md` file (read it only now), or the engineer's exact "Other" text; every other selection (type strictness, folder structure, code standards, lint and format, checks before commit, testing gate, CI) as the additional standards; the git choice as the `## Git` block (`integration`, `branch prefix`, `commit`); the workspace list if monorepo; and the sweep's installed skills, MCP servers, and declined tools for `## Agent skills`. Read `agent-prompt.md` plus the preset and write root `AGENTS.md` + its `CLAUDE.md` pointer (and the per workspace docs) per its Greenfield section. Capture the tooling choices clearly (a short `## Tooling` note or explicit Rules lines) so `/develop tooling` installs exactly what was chosen.
