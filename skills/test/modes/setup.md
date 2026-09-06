# Test Mode: setup (first run only, when `NO_PREFS`)

Read only when `test-preferences.json` is absent. Order: detection and questions here, then SKILL.md *Install check*, then *Save preferences* here, then continue at SKILL.md *Pointers*.

## Stack detection

With file tools:
- Package manager by lockfile: `pnpm-lock.yaml` → pnpm, `yarn.lock` → yarn, `bun.lockb` → bun, `package-lock.json` → npm.
- Language and framework: `package.json` for `next`/`vite`/`nuxt`/`svelte`/`react`; `pyproject.toml` (pytest/unittest) → Python; `go.mod` → Go; `Cargo.toml` → Rust.
- Installed test tools: `vitest`/`jest`/`@playwright/test`/`cypress`/`@testing-library/*` in `package.json`. A different runner already in use (`bun test`, `node:test`, `ava`, `deno test`, etc.): detect and use it instead of installing a new one.

## Questions

Route on what detection found. In a monorepo, route per resolved package root: a package with no tests by design gates on typecheck/`/check verify` even if a sibling has a full suite.

| Situation | Do |
|---|---|
| No test tool installed, and the nearest `AGENTS.md` or governing spec states a no test runner convention (e.g. "no test runner, typecheck + `/check verify` is the gate") | Respect it, no framework pushed: save the gate shape, run the project's typecheck/lint as the gate, report "This project gates on typecheck + `/check verify`, not a test suite. Ran the typecheck gate; use `/check verify` to confirm behavior." Stop. |
| No test tool installed, nothing stated | Ask Q0. `Set up a test framework` → Q1 (install with confirmation). `No test runner, typecheck + /check verify` or `Just typecheck for now` → gate shape, run typecheck, defer behavior to `/check verify`; nothing installed. |
| A test tool is installed, or Q0 chose a framework | Q1. Then Q2 only if `E2E_RELEVANT = yes`. Then Q3 only for JS/TS with a **component** or **page/flow** file in scope and React/Vue/Svelte detected. |

**Q0**: "This has no test setup. How do you want to gate changes here?" with the three options above; no default toward installing.

**Q1: Framework for unit/integration.** Filter by detected language. List an already installed tool first with `(already installed)` appended and treat it as recommended. The `(recommended)` tags below mark today's common default per language, not a mandate: prefer whatever the project or team already uses; the picker's Other slot takes any choice.

| Language | Options (max 4) |
|---|---|
| JS / TS | Vitest (recommended), Jest, [+ already installed first] |
| Python | pytest (recommended), unittest |
| Go | `testing` + testify (recommended), `testing` stdlib only |
| Rust | `cargo test` (built in), no question needed, skip |

Unlisted language: ask with whatever tools you detect; the picker's automatic Other covers free text, so add no own Other option.

```
Ask: "Which framework for unit & integration tests?"  (header: "Framework")
- options: [filtered list]
```

**Q2: E2E tool**

```
Ask: "Pages/flows changed. Add end-to-end tests too?"  (header: "E2E")
- "Playwright (recommended)": "Real-browser flow tests for the changed pages"
- "Cypress": "Real-browser flow tests with the Cypress runner"
- "No E2E (unit/component only)": "Skip browser tests; cover pages at the component level"
```

**Q3: Component testing addon**

```
Ask: "Add component testing support?"  (header: "Components")
- "Yes, Testing Library (recommended)": "Installs @testing-library/<framework> + user-event for render+interact tests"
- "No, logic tests only": "Plain module/function tests, no DOM rendering"
```

## Save preferences

Write `test-preferences.json` at the project root. Two shapes; which one depends on the Q0 outcome.

**Framework shape** (a runner is set up):

```json
{
  "tool": "<unit framework>",
  "gate": null,
  "additionalTools": ["@testing-library/react"],
  "e2eTool": "<playwright|cypress|none>",
  "testDir": "<conventional dir for the tool>",
  "filePattern": "<*.test.ts>",
  "packageManager": "<npm|pnpm|yarn|bun>"
}
```

**Gate shape** (the project gates without a runner, by convention or by the engineer's Q0 answer). `tool` is `null` and `gate` names the gate. Write both keys: `/test` reads `tool` to decide whether to write a suite, and `/check review` reads `gate` to tell a deliberate no runner project apart from one that simply never set tests up. A file with neither key is malformed.

```json
{
  "tool": null,
  "gate": "typecheck+verify",
  "packageManager": "<npm|pnpm|yarn|bun>"
}
```

Conventional directories and patterns:

| Tool | `testDir` | `filePattern` |
|---|---|---|
| Vitest | beside the source | `*.test.ts` / `*.test.tsx` |
| Jest | beside the source, or `__tests__/` | `*.test.ts` |
| Playwright | `e2e/` | `*.spec.ts` |
| Cypress | `cypress/e2e/` | `*.cy.ts` |
| pytest | `tests/` mirroring source | `test_*.py` |
| Go testing | same package as source | `*_test.go` |
| Rust | `#[cfg(test)]` in file / `tests/` | n/a |

Then tell the engineer:
> "Preferences saved to `test-preferences.json`. Future `/test` runs load these and skip straight to writing."
