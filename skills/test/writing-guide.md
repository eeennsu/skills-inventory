# Test Writing Guide (read at write time)

Strategy per file class, tool rules, the run and iterate loop, and the report format. Read it in full before writing.

---

## Boundaries

- /test writes tests and does not change application code. A test that correctly fails on real broken code is a finding: it stays failing, goes under `BUGS_FOUND`, and its assertion is not weakened.
- One focused test per stated behavior, sized like the neighboring test files. Scratch checks used while working are not committed as extra permanent test files.
- Existing tests: a source file that already has a test file (same base name with the test pattern, beside it or under `testDir`) gets that file extended with `Edit`, the engineer's tests intact; no second parallel test file, no overwrite. Existing tests that look wrong or contradict the current code go under `NOT_COVERED` as "existing tests may be stale" for the engineer to decide.
- Config files: you write test files. The one exception is a runner that cannot execute without a config that does not yet exist: Vitest + Testing Library with no `vitest.config.*` gets one with `environment: 'jsdom'` and a setup file importing `@testing-library/jest-dom`; Playwright with no `playwright.config.*` gets a minimal config (test dir, webServer if obvious). An existing config is respected and the tests adapt to it; a conflict goes under `NOT_COVERED`.
- Security sensitive code (signals: `auth`, `login`, `session`, `token`, `password`, `permission`, `role`, `payment`, `charge`, `webhook`, `checkout`): add cases for unauthorized/forbidden access, missing/expired/tampered credentials, and that secrets or sensitive fields are not leaked in responses or logs. A security risk you cannot cover goes under `NOT_COVERED`.
- `INSTALL=deferred`: still write complete, correct tests; they run once the engineer installs.
- Mock only at the system boundary (HTTP, DB, filesystem, clock, randomness), not what you own; assert the public interface, not internals; tests do not depend on each other's ordering.

## Reading context

Each scoped source file is the primary input. Read a spec path only if it plainly governs a file you're testing, not all three reflexively; read `design.md` only for component/page accessibility cases.

---

## Strategy per file class

| Class | What to write |
|---|---|
| **logic** | Pure unit tests. Call the function with real inputs, assert outputs. Cover edge and error cases exhaustively. Mock only true boundaries (network, fs, clock, randomness). |
| **component** | Render the component, interact via user events, assert what the user sees (rendered text, roles, disabled/expanded state) and accessibility. Never assert internal state or class names. |
| **page/flow** | If an E2E tool is set, write a real browser flow test for the primary path through the page (load → act → assert outcome) plus one failure path. Also component test any pieces that are not trivial. If the E2E tool is `none`, cover the page at the component level. |
| **api/server** | Integration test: invoke the handler/route/action with representative requests. Assert status, response shape, and error responses (bad input, unauthorized, not found). Mock the DB/external services at the boundary only. |
| **cli** | Invoke the command with arguments, assert stdout/exit code/side effects. Cover an invalid args path. |

---

## Coverage priorities (in order)

1. **Happy path**: the normal, expected use
2. **Edge cases**: empty, null/undefined, zero, boundary, max length, unicode
3. **Error states**: invalid input, dependency failure, network error, unauthorized, not found
4. **State transitions**: initial → action → expected new state (components, reducers, state machines)
5. **Accessibility** (component/page scope): keyboard reachable, ARIA present, accessible names correct

---

## Tool specific rules

### Vitest / Jest
- `describe` groups by file or function under test
- `vi.fn()` / `jest.fn()` for simple mocks; `vi.mock()` / `jest.mock()` at top of file for modules
- Timers: `vi.useFakeTimers()` in `beforeEach`, `vi.advanceTimersByTime()`, `vi.useRealTimers()` in `afterEach`
- Async errors: `await expect(fn()).rejects.toThrow('message')`
- `vi.spyOn()` when the call itself is the observable effect (e.g. an analytics event)

### Testing Library (when the additional tools include it)
- Query priority: `getByRole` → `getByLabelText` → `getByText` → `getByTestId` (last resort)
- `userEvent.setup()` before interactions, never `fireEvent`
- Async render: `await findByRole(...)`, not `waitFor(() => getByRole(...))`
- Assert what the user perceives: text, role, disabled/expanded, not `className` or React state

### Playwright (E2E)
- Each test stands on its own: setup in `test.beforeEach`, teardown in `test.afterEach`
- `page.getByRole()` / `page.getByLabel()` over CSS selectors
- Wait on assertions, never arbitrary timeouts: `await expect(locator).toBeVisible()`
- Test mobile (375px) and desktop (1280px) when the page is responsive
- Forms: fill → submit → assert success or error state

### Cypress (E2E)
- `cy.findByRole()` (with @testing library/cypress) or `cy.get()` with data attributes
- Assert with `.should(...)`; let Cypress retry, no fixed `cy.wait(ms)`
- Stub network with `cy.intercept()` at the boundary

### pytest
- `@pytest.fixture` for shared setup; `@pytest.mark.parametrize` for input variations
- `with pytest.raises(ValueError):` for error assertions
- Mock with the `mocker` fixture (pytest mock)
- Async: `@pytest.mark.asyncio`

### Go testing + testify
- Name `Test<Func>_<scenario>`; `assert.Equal(t, want, got)`; `require.NoError(t, err)` for early exit
- Table driven tests with `t.Run(tt.name, ...)`; `t.Parallel()` when no shared mutable state

### Rust (cargo test)
- Unit tests in `#[cfg(test)] mod tests`; integration tests in `tests/`
- `assert_eq!` / `assert!`; `#[should_panic(expected = "...")]`; `-> Result<(), E>` with `?` for fallible tests

---

## Accessibility cases (component / page scope, or when a design.md path was given)

- Every interactive element is reachable by Tab in logical order
- Every `button` has an accessible name (visible text or `aria-label`)
- Every `input` has an associated label (visible, `aria-label`, or `aria-labelledby`)
- Error messages link to their input via `aria-describedby`
- Modal/dialog traps focus while open and returns focus to the trigger on close
- `aria-expanded` toggles correctly on disclosure triggers
- Icon only buttons expose screen reader text
- Do not test colour contrast here (visual, defer to design review)

---

## File placement

Follow `testDir` and `filePattern` exactly, and match any existing test convention in the repo.

- **Beside the source**: `<source>.test.ts` beside `<source>.ts`
- **Dedicated dir**: mirror the source path under `testDir` (e.g. `src/auth/login.ts` → `tests/auth/login.test.ts`)
- **E2E**: under the E2E tool's directory (`e2e/`, `cypress/e2e/`), named by the flow not the source file

---

## Running and iterating (only when RUN_AFTER = yes)

Run from the package root. Test output is verbose, so use the terse reporter on the first run (`--reporter=dot` for Vitest/Jest, `--reporter=line` for Playwright, `-q` for pytest and `go test`) and rerun only the failing file(s) on each retry (`<RUN_COMMAND> path/to/failing.test.ts`).

Iterate:
1. A test fails because the test is wrong (bad import, wrong selector, incorrect expectation, missing setup): fix the test and rerun that file.
2. A test fails because the application code is wrong (it violates its own contract or the spec): the test is doing its job. Leave it failing, record it under `BUGS_FOUND`, move on.
3. Stop when the only remaining failures are in `BUGS_FOUND`, or everything is green.

Distinguish the two honestly. Summarise to counts plus the specific failing cases; raw test output stays out of the report.

`RUN_AFTER = no`: run nothing. Write the tests, then produce `MANUAL_INSTRUCTIONS` so the engineer can run and verify themselves.

---

## Report

After finishing, output the block matching `RUN_AFTER` verbatim, no extra prose around it.

**When RUN_AFTER = yes:**

```
TESTS_WRITTEN:
- <file path> (<class>): <N tests>, <one-line coverage summary> [extended existing | new]
- <file path> (<class>): <N tests>, <summary>

RUN_RESULT: <X passed, Y failed> via <RUN_COMMAND>

BUGS_FOUND:
- <file:line, the assertion that failed and what it reveals is broken in the code>   (omit the whole block if none)

NOT_COVERED:
- <scenario left out, one line each, with reason>
```

**When RUN_AFTER = no:**

```
TESTS_WRITTEN:
- <file path> (<class>): <N tests>, <one-line coverage summary> [extended existing | new]

MANUAL_INSTRUCTIONS:
- setup: <e.g. install command if INSTALL=deferred, else "none">
- run_all: <RUN_COMMAND>
- run_focused: <command to run a single file>
- expected: <what a passing run looks like, and which tests prove which behaviour>
- on_failure: <how to tell a test gap from a real bug>

NOT_COVERED:
- <scenario left out, one line each, with reason>
```
