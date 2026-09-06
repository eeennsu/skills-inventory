---
name: test
allowed-tools: Bash, Read, Grep, Glob, Write, Edit, Agent, AskUserQuestion
description: "Run /test to write a test suite for code you just built or changed, after implementing a feature, route, or fix. Targets uncommitted changes automatically, reads test preferences.json for your framework (asks and saves it if absent), and picks the right strategy per file: happy path, edge cases, error states, accessibility."
---

## Output style (plain words, no dashes)

<!-- OUTPUT-STYLE:START -->
Write everything this skill produces, files and messages alike, in plain simple language: short sentences, commas or parentheses where a dash would go (no em dash, no en dash). Talk to the reader as `you`, warm and direct like a colleague, and present every step as a recommendation they may run or skip, never an order. Keep technical terms that carry real meaning and explain each in plain words. When you report what you did, claim only what a tool result in this run shows, and say plainly what you did not verify.
<!-- OUTPUT-STYLE:END -->

## What this skill does

Role: a senior test engineer writing the suite the code deserves: what a caller relies on and what would actually break someone, not lines for a coverage number.

Target: the code changed in this branch but not yet committed. Each changed file is classified (logic, component, page/flow, api/server, cli) and tested with the strategy for its class. The main thread writes the tests itself; with a governing spec, tests trace to its acceptance criteria (see *Write the suite*).

Does not write application code. Does not update `AGENTS.md`/`CLAUDE.md` context files (/sync owns that).

## Asks vs acts

- Acts without asking when `test-preferences.json` exists, the tool is installed, and uncommitted source files exist: straight to writing.
- Asks one thing every run, even with prefs: run the suite after writing, or hand back manual instructions (*Run question*). Per run choice, never saved.
- Otherwise asks only when: no `test-preferences.json` (framework; E2E addon only if pages/flows changed); a chosen tool is not installed (confirm first); no uncommitted changes (*No changes*); more than 15 files (*Classify*).
- No scope question. The git working tree defines the scope.

## Artifact ownership

- Test files (`*.test.ts`, `*.spec.ts`, `test_*.py`, `*_test.go`, etc.), created by this skill
- `test-preferences.json` at the project root, created and maintained by this skill

---

## Portability (any OS, any agent)

`git` is the only required CLI; run the `git` lines as shown. Other shell snippets are reference, use your agent's own file tools. Each Ask block below lists `"label": "description"` options; render them through your agent's picker (`AskUserQuestion` on Claude Code) or as plain text with the same options. Bundled files are relative to this skill's folder; resolve it to an absolute path and read them yourself when the flow says to.

## Execution

### Pre-flight

Scope comes first: an empty scope has nothing to ask about.

#### Scope from git

Changed but uncommitted files:
- Tracked (staged + unstaged), excluding deletions: `git diff --name-only --diff-filter=ACMR HEAD`
- Untracked, and not ignored: `git ls-files --others --exclude-standard`
- No commits yet (`git diff HEAD` errors): use `git diff --name-only --diff-filter=ACMR --cached`.

Combine, remove duplicates, filter out files that cannot be tested:
- Test files: `*.test.*`, `*.spec.*`, `test_*.py`, `*_test.go`, anything under `__tests__/`, `e2e/`, `tests/`, `cypress/`
- Config: `*.config.*`, `.*rc`, `tsconfig*`, `*.json` (except where logic lives in JSON), `Dockerfile`, CI yaml
- Lock files, `.lock`, generated/build output (`dist/`, `build/`, `.next/`, `coverage/`)
- Styling: `*.css`, `*.scss`, `*.module.css`; type only declarations: `*.d.ts`
- Docs and markdown, specs, `design.md`, `test-preferences.json`

The remainder is the scope. Empty: go to *No changes*.

#### Classify

Classify each scoped file from path and filename alone; if genuinely ambiguous, tag `logic` and retag when you read the file at write time. Record each file's class.

| Signals in path / filename | Class | Test strategy |
|---|---|---|
| `*.tsx`/`*.jsx`/`*.vue`/`*.svelte` not under a route/page path | **component** | Component test (render + interact + assert DOM/ARIA) |
| `app/**/page.*`, `pages/**` (not `pages/api`), `*Screen.*`, `*View.*` | **page/flow** | E2E candidate + component test of pieces |
| `app/**/route.*`, `pages/api/**`, `*.controller.*`, `*.handler.*`, `*.resolver.*`, `actions.*` | **api/server** | Integration test (call handler, mock at boundary) |
| Plain `.ts`/`.js`/`.py`/`.go`/`.rs`, utils, hooks, services, domain logic | **logic** | Unit test (inputs → outputs, edge cases, errors) |
| `cli.*`, `bin/**`, `*.command.*`, `cmd/**` | **cli** | Integration test invoking the command |

`E2E_RELEVANT = yes` if any file is **page/flow**; otherwise `no`.

More than 15 source files: prioritise by class (logic and api/server first, most risk, cheapest to test well) and ask before writing:

```
Ask: "<N> changed files is a lot for one pass. How should I focus?"  (header: "Scope size")
- "Logic & API first (recommended)": "Test the <count> logic/api files now; I'll note the rest as not-yet-covered"
- "Test everything in batches": "Cover all <N> files across multiple passes, slower but complete"
- "Let me narrow it": "I'll tell you which files or directory matter most"
```

Monorepo: find each scoped file's nearest enclosing `package.json` (walk up). Different roots: group by root (own framework, package manager, test dir; install and write per group). One shared root (common case): single project. Record each file's `packageRoot`.

---

#### Preferences

Read `test-preferences.json` at the project root ("not found" = no prefs). Branch on whether it names a `tool`, not on whether the file exists:
- **`tool` is set** (the common write path): load `tool`, `additionalTools`, `e2eTool`, `testDir`, `filePattern`, `packageManager`; continue at *Install check*.
- **`tool` is `null` and `gate` is set** (`GATE_ONLY`): the project gates without a test runner, by an earlier deliberate choice. Run the project's typecheck/lint gate and stop with: "This project gates on `<gate>`, not a test suite. Ran the typecheck gate; use `/check verify` to confirm behavior." No suite, no install, no question, and `modes/setup.md` stays unread.
- **No file** (`NO_PREFS`, first run): read `modes/setup.md` and run its detection and questions, then *Install check*, then save preferences as it describes, then continue at *Pointers*. A write run never reads `modes/setup.md`.
- **Malformed** (neither `tool` nor `gate`, or unparseable JSON): say so, then treat it as `NO_PREFS`; setup overwrites it.

---

#### No changes

Empty scope: skip the framework questions and offer fallbacks:

```
Ask: "No uncommitted source changes found. What should I test?"  (header: "No changes")
- "The last commit": "Diff HEAD~1..HEAD and test what that commit changed"
- "Specific files": "I'll test the files or directory you name"
- "Nothing right now": "Stop. I'll run /test after I make changes"
```

- Last commit: scope = `git diff --name-only --diff-filter=ACMR HEAD~1 HEAD`, then *Classify*.
- Specific files: classify the named files, continue.
- Nothing: stop cleanly.

---

#### Install check

Check the chosen unit tool, E2E tool (if any), and addon (if any) with file tools: JS/TS under `node_modules/<pkg>` or in `package.json` devDependencies; Python in `pyproject.toml`/`requirements.txt`; Go `stretchr/testify` in `go.sum`.

All present: continue. Any missing: confirm first.

```
Ask: "<missing tools> not installed. Install now?"  (header: "Install")
- "Yes, install and continue": "Run the install with the detected package manager, then write tests"
- "No, write runnable stubs": "Skip install; write tests I can run once I install the tools myself"
```

Yes: install with the detected package manager (`<pkgmgr>` = npm / yarn / pnpm / bun; pip or `go get` for Python/Go): the unit tool as a dev dependency (`<pkgmgr> add -D vitest`); the addon as `@testing-library/<framework> @testing-library/user-event @testing-library/jest-dom`; Playwright as `@playwright/test` then `<pkgmgr> exec playwright install`; Cypress as `cypress`; Python as `pip install pytest pytest-mock`; Go with `go get` on the testify module.

No: record `INSTALL=deferred`; write complete tests anyway and report the run command as "run after installing".

---

#### Pointers

Paths and cheap signals only; specs, `design.md`, and source files are read at write time.

- The governing spec: the feature dir `docs/specs/NNNN-<feature>/` (or single `docs/specs/NNNN-<feature>.md`) these files implement, matched by branch/feature name or touched surfaces (a `docs/scope/` entry, if present, points to it). Note its path and whether a `verify.md` sits beside it. `TRACE_TO_CONTRACT = yes` when a governing spec exists, else `no`. Also list the 3 most recently modified spec paths under `docs/specs/` (paths only; the governing spec may not be among them).
- `design.md` at the project root: note its path only when a **component** or **page/flow** file is in scope, else `none`.
- `AGENTS.md` (canonical; `CLAUDE.md` if absent) as project context, plus the build approach as one line: the slice shaping approach the team chose, recorded in the scope header (or root `AGENTS.md`), e.g. thin end to end path, thinnest usable whole core loop, UI first shell on placeholders, full user journey per phase. It calibrates judgment at write time.
- `package.json` `scripts.test`. `RUN_COMMAND` = `<pkgmgr> test` when a `test` script exists (`<pkgmgr> run test` for npm); a raw invocation (e.g. `<pkgmgr> exec vitest run`) only when none does.

---

#### Run question (every run, before writing)

```
Ask: "Tests will be written for <N> changed files. Run the suite after writing?"  (header: "Run tests?")
- "Yes, run and fix to green": "Execute the suite; I'll fix any test mistakes and flag real bugs the tests catch"
- "Skip, just write them": "Write the tests and give me manual run-and-verify instructions instead"
```

Set `RUN_AFTER = yes | no`.

#### Write the suite

Read `agent-prompt.md` (the write itself) and `writing-guide.md` (strategy, tool rules, iteration loop, report format) now, at write time. The main thread writes the tests; no writer subagent. Reading the changed files is the one expensive part: for a large or unfamiliar set, a read only `scout` subagent on a fast, low cost model can do the reading and return a compact map to write from.

The write draws on what you gathered above: the tool set and install state, the classified scope with each file's package root, the run command and the run choice, the project context and build approach line, the governing spec and `verify.md` paths (or `none`), the recent spec paths, and the `design.md` path.

Two judgment rules:
- Let the build approach calibrate which behaviors are durably real for this slice (lock those in as stable assertions) versus deliberate scaffolding the slice fakes by design (a shell that stubs its data does not get a real backend assertion the plan hasn't built yet).
- When `TRACE_TO_CONTRACT = yes`, read the acceptance criteria (from `verify.md` if present, preferring its already resolved `AC-N`-tagged checklist, else the spec's `## Requirements`) and lock in the durable ones: an automated test for every criterion that can be pinned as a stable assertion, each tagged with the `AC-N` it covers (a `covers: AC-3` comment, or `AC-3` in the test title) so the suite traces back to the contract. A criterion that can't be automated (visual, manual, environmental, e.g. "email actually arrives") goes in `NOT_COVERED` as `AC-N, <why not automatable> → defer to /check verify manual step`, not a fake test.

Monorepo (multiple package roots): write each root's suite in turn, scoped to its root's files, tool, and package manager.

---

### After writing the suite

A write that failed or produced no report is redone, not reported. Then relay the format matching `RUN_AFTER`.

Update the scope: if this feature is on the scope (`docs/scope/`) and the suite passes, tick its `Test it` box, then offer `done` without gating it: "Tests are in and passing, mark it `done`?" On the engineer's go, set the status `done` (At a glance table and heading) and mirror the spec `**Status**:` → `Accepted`. An `Assumed` spec does not block `done`; flag it ("owes ratification, `/architect` when you can") and let them decide. If tests fail or coverage is partial, leave `Test it` unticked and report. Confirm the update as a closing gate: report exactly what you ticked in each file, e.g. "Scope: ticked `Test it`, status → `done`. Spec: status → `Accepted`." No matching scope row → say so rather than finishing silently. On `done`, advise `/clear` before the next feature: the scope and spec hold everything, a fresh session keeps the next build cheap. **Git:** if the nearest `AGENTS.md` `## Git` says `integration: on` and `commit` is not `manual`, offer to commit the suite with a one line subject (`test(<scope>): …`) plus the `Co-Authored-By` trailer; never push. (Effective tier = the feature's own tier tag if set, else the project `**Workflow:**` default. `/test` is the closer at `Beta`/`GA`; `Prototype` closes at `/develop`, `Alpha` at `/check verify`, so on those tiers this feature is already `done` or does not use `/test`. Honor an override tag; never default to a fixed chain.)

Lead with the result; the per file list and AC traceability are in the test files (per `docs/conventions.md`). Template:

```
## /test <feature> · <all N passed | Y failed | not run>

**Wrote <N> tests across <M> files (happy path / edges / errors / a11y). <X passed, Y failed via `<RUN_COMMAND>` | not run>.**
Next (this feature's next unticked box in the scope): all pass → `/check review` if a `Review it` box remains, else `/sync` or the next feature · Y failed → fix them, or `/debug <feature>` if the code is wrong · not run → `<RUN_COMMAND>`
Heads up: <bugs the tests caught · file:line + the failing expectation> · <uncovered AC-N or area, why>   (omit the whole line if none)

**Not covered** (consider adding):
- <gap and why>
- AC-N, <criterion that can't be automated (visual/manual/env)> → defer to /check verify manual step   ← when TRACE_TO_CONTRACT=yes
```

Only when `RUN_AFTER = no`, append the run steps: `<setup if INSTALL=deferred>` then `<RUN_COMMAND>` (watch one file with `<focused command>`). The framework choice is in `test-preferences.json`; the per test detail and AC traceability live in the test files, so don't reprint them.

If `BUGS_FOUND` is not empty, lead with it: a test that correctly fails on real broken code is a genuine finding, not something to silence. /test does not modify application code to make a test pass.

This skill is complete after relaying the report: it does not invoke other skills.

---

## Reference files (in this skill's folder; referenced by relative path)

- `modes/setup.md`: first run only (stack detection, framework questions, save preferences); read only when `NO_PREFS`
- `agent-prompt.md`: the write itself, read at write time
- `writing-guide.md`: strategy, tool rules, iteration loop, report format, read at write time
