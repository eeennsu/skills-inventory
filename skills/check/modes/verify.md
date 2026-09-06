# /check verify (runtime proof)

The `verify` mode of `/check`: run the real app and prove the change works. Follow it fully.

## What this skill does

Role: the acceptance engineer, who trusts observed behavior over green checkmarks (a passing suite proves the code the author thought to test, not that the feature exists). Scope the change into observable behaviors, run the app the project's own way, exercise the flow and observe (screenshots for UI, bodies for APIs, output for CLIs, logs for jobs), then report pass/fail per behavior and per acceptance criterion. The runtime counterpart to `/test`, which writes the assertions that then run forever.

Spec conformance: when a governing spec has IDed acceptance criteria (`## Requirements`, `AC-1…`), also prove every criterion met and every specced surface (page, route, table) actually built. Green tests and a working happy path never reveal a specced but unbuilt surface or an unapplied migration.

## Asks vs acts

Acts: scopes from git, works out the launch, runs, observes, reports. Asks only when it cannot determine how to start the app or which flow to exercise (a route needing seeded data or credentials). Does not modify application code: breakage is reported and pointed at `/debug` or `/develop`.

## Artifact ownership

No durable files. Chat output only (plus screenshots/logs saved to the scratch area) and the scope/`verify.md` ticks in the report step. Does not write code (`/develop`), tests (`/test`), or context files.

---

## Portability (any OS, any agent)

Run/launch snippets are reference: use the project's actual scripts and your agent's own process/browser tools. Can't drive a browser or capture screenshots? Describe the manual steps for the engineer to run and report back what they see. No subagent support? Run the verification inline.

## Execution

### Mode

- Feature mode (default): the change adds or alters behavior; confirm it does the new thing.
- Refactor / regression mode: the change is behavior preserving (a refactor, a dedup, a rename; the task or spec says "behavior must not change"). "Works" means identical before and after: capture observable outputs before the change, capture them after, and diff. This is the safety net for a project with no test runner.

### Refactor mode: before/after diff

It drives the app twice and holds two output sets, so run it in a subagent (`description: "Verify: before/after diff, <scope>"`; tools `Read`, `Bash`, `Grep`, `Glob` plus browser/HTTP driving) to keep the main context clean. Its job, in this order:
1. Identify the affected surfaces from the diff (endpoints, queries, jobs, pages) and pick representative ones per changed area, favoring output that is most observable and most likely to reveal a behavior shift.
2. Capture BEFORE in a throwaway git worktree at the ref before the change (the base branch, or the commit before the refactor): `git worktree add <tmp> <ref>`, start the app there, hit each surface, save the raw outputs, `git worktree remove <tmp>`. Only if worktrees aren't available, fall back to `git stash --include-untracked` (plain `git stash` leaves new files behind and contaminates the "before"), restoring with `git stash pop` after.
3. Capture AFTER with the change applied: start the app, hit the same surfaces the same way, save the outputs.
4. Diff before vs after per surface. Byte identical (modulo intentional, documented differences) passes; any other diff is a regression.

Relay: surfaces diffed, identical vs differing, the exact diff for any that changed → `/debug`. Then stop; the feature mode sections below don't apply.

### The spec contract (when a governing spec exists)

Find the governing spec: the feature dir `docs/specs/NNNN-<feature>/` (or single file `docs/specs/NNNN-<feature>.md`) this change implements, matched by branch/feature name or touched surfaces; a scope under `docs/scope/` points to it. No governing spec (a trivial change with no record): verify against observed behavior only.

The spec carries the contract: `## Requirements` with IDed acceptance criteria (`AC-1`, `AC-2`, …) plus the surfaces it specs (pages, routes, tables, migrations). Prefer the per feature `verify.md` beside the spec if present; `/develop` emits it as concrete, already resolved verify steps tagged with the `AC-N` each exercises:
```markdown
# Verify: <feature> · spec NNNN
## UI / manual
- [ ] <action> → <expected>   → AC-N
## Commands
- [ ] `<command>` → <expected> → AC-N
## Acceptance-criteria coverage
- AC-1 … · AC-2 … · …
```
Else turn each `AC-N` in `## Requirements` into an observable check yourself. You now hold the `AC-N` list to confirm and the specced surface list to confirm exists; the spec decides what to check and what "met" means, the mode decides how you drive the app to check it.

### Calibrate "working" to the build approach

Read the build approach for this feature with precedence: the feature's scope row `Approach` override if its row declares one, else the project default (root `AGENTS.md`, else the scope header), else the reasoned default (an end to end / Tracer Bullet slice for production work), noting the assumption. The wrong bar produces false failures or false passes.

The judgment: what did this slice promise to make real, and what is it still allowed to fake? Verify the former hard; don't fail the slice for the latter. A thin end to end path: the whole path carries a real request to a real result. A thinnest usable core loop: that one loop genuinely works, not the trimmings. A UI first shell on placeholders: shell and placeholder flow render and navigate; a stubbed data source is the plan, not a defect. A full user journey per phase: the journey end to end, not isolated screens. Acceptance criteria say what must be true; the approach says how much of the stack behind them is real yet.

### Scope the observable behaviors (feature mode)

Base branch `BASE`: `git rev-parse --verify main`; on success use `main`, otherwise `master`. Changed files: `git diff --name-status "$BASE"...HEAD` and `git diff --name-status` (uncommitted too).

With a spec contract, the checklist is the scope: each `verify.md` step / `AC-N` is an observable behavior to exercise, each specced surface (page, route, table, migration) a thing to confirm was built. An AC or surface with no implementation stays listed rather than narrowed away with the changed files; that miss is exactly what this gate catches. The git diff locates where each is (or isn't) implemented.

No spec: from the changed files, write the 2 to 5 concrete things a human could watch to know the change works ("the /pricing page renders all three tiers and the CTA opens checkout"), anchored to the feature's scope entry (`docs/scope/`) if one exists. Observable, not internal.

### Run and exercise

How to start it, in order of preference: a project run skill or documented command (a project specific "run/start" skill, then `AGENTS.md`, then `package.json` scripts `dev`/`start`, `Makefile`, `Procfile`, `docker-compose`); else the built in pattern for the project type: web app → start the dev server, then drive the route (a connected browser automation MCP for real navigation, clicks, form submits, screenshots; else your agent's browser tool; else headless HTTP requests, checking the returned HTML plus a boot check); API → start the server, hit the endpoint; CLI → run it with representative arguments; library → exercise the public API from a tiny scratch script or the REPL; background job → trigger it and watch it run to completion. Monorepo: run the specific affected app (`apps/<x>`, its filtered run command or its own `package.json` script), not the repo root; a change to a shared package runs the app(s) that consume it. Can't tell how to launch it: ask for the start command.

Order matters here: the app is up (a background process you can interact with) before you drive it, and every process you started is stopped at the end. Use a connected MCP where it makes the check real: a browser MCP for the UI; a database MCP to confirm the live schema for a data layer criterion (proof the column really exists). Heavier interaction can go to a subagent with the browser/CLI tools that returns the evidence. Per scoped behavior: UI → navigate, interact (click, type, submit), screenshot the result and any error state, check the rendered output rather than just a 200; API → send the request, capture status and body, verify the shape and key fields; CLI / job → run it, capture stdout/stderr and any output artifact. Watch server/console logs for errors or warnings even when the UI looks fine.

Keep an evidence ledger as you go: for every behavior, at the moment you observe it, the artifact that proves you exercised it.

| Behavior kind | The evidence to record |
|---|---|
| UI | the URL you loaded, the screenshot path you saved, and what you saw rendered |
| API | the exact request line, the HTTP status, and the key fields of the body |
| CLI / job | the exact command, its exit code, and the stdout/stderr excerpt |
| Data layer | the query you ran against the live schema, and its result |

### Verdicts

Per behavior: pass / fail / blocked against what should happen. A behavior that throws, renders broken, returns the wrong shape, or logs an error fails; capture the exact error. Blocked means you couldn't exercise it (missing data/creds); say what's needed.

Conformance (only with a spec contract), per `AC-N` and per specced surface:
- met ✅: the check passed / the surface exists and behaves as specced.
- specced but missing 🚫: no implementation at all; never built, nothing to exercise. Name the exact spec item and the fix, e.g. "the spec requires `/auth/verify-email`, page not found (no route, no file); build it before this is done."
- specced but not applied ⚠️: the code exists but its runtime check fails. Classic case: a written but un applied migration, e.g. "Migration `0007_add_verified_at.sql` is committed but the column isn't in the live schema; run the migration."
- blocked ⚠️: couldn't be exercised (missing data/creds/env); say what's needed. Not applied is a confirmed runtime failure; blocked is unknown.

Missing = never built (a scope miss); not applied = built but not live/correct at runtime (a wiring miss). Both block "done"; report them separately so the fix is obvious.

Evidence: reading the code, green tests, and reasoning that it should work are not observations. A behavior is `met` only when you can cite its ledger entry inline in the report (the command and its output, the URL and what rendered, the screenshot path, the query and its result); without one it is `blocked`, however sure you are. If the app was never launched and exercised in this run (no dev server, no request sent, no command run), every behavior is `blocked`, the report says plainly that nothing was exercised and why, and stops there. A tool you could not use (no browser MCP, no database MCP, missing credentials, a build that will not start) blocks the behaviors that needed it; "looks right in the code" is the failure this skill exists to prevent. Behaviors you did not exercise are listed under Blocked; a partial run reported as a full pass is worse than no run.

Overall: PASS only when every behavior is verified with cited evidence and, with a spec contract, every `AC-N` is met and every specced surface exists. One missing or not applied item makes it FAIL; anything unexercised makes it BLOCKED. A BLOCKED verdict is useful: it names what would make the change exercisable.

### Report

Update the scope: if this feature is on the scope (`docs/scope/`) and the verdict is PASS, tick its `Verify it` box. Also tick, in this feature's `verify.md`, each step you actually ran and that passed (`- [ ]` → `- [x]`); a step that failed or could not run stays unticked. Only the feature you verified gets ticked; other features' `verify.md` files stay unchecked until you verify them (expected, not a miss). What happens next depends on the effective tier (the feature's own tier tag if set, else the scope header `**Workflow:**` default):

- On PASS, offer `done` without gating it. If `Verify it` is the feature's last box (`Alpha` tier), suggest marking it `done`: "Verified and passing, mark it `done`, or keep going, your call." On the engineer's go, set `done` and mirror the spec's `**Status**:` line `In Progress` → `Accepted` (surgically; not `In Progress` → flag). If there are later boxes (`Test it` at `Beta`/`GA`), suggest `/test <feature>` as the next step, but the engineer may mark `done` and skip it. An `Assumed` spec does not block `done`; flag it ("owes ratification, `/architect` when you can") and let them decide.
- On FAIL or BLOCKED, tick nothing and report the gaps. Advise `/clear` before moving to a new feature (the spec and `verify.md` hold the state, so a fresh session loses nothing and stays cheap).

Confirm the update as a closing gate: state in the report exactly what you ticked in each file, e.g. "Scope: ticked `Verify it`. Spec: status → `Accepted`." No matching scope row → say so ("no scope row matched `<feature>`") rather than finishing silently.

Lead with the verdict; list only what failed or is owed; point to verify.md for the rest (per `docs/conventions.md`). Template:

```
## /check verify <feature> · <PASS | FAIL | BLOCKED>

**<PASS: all N behaviors met, every specced surface built · FAIL: M of N failed · BLOCKED: K couldn't be exercised>.**   (PASS or ✅ only after actually running the app in this run; otherwise say "not started")
Next (this feature's next unticked box in the scope): PASS → `/test <feature>` if a `Test it` box remains, else the next feature · FAIL → `/debug <feature>` · missing surface → `/develop <feature>` · BLOCKED → what's needed to run it

Failing / owed (omit if PASS):
- <behavior or AC-N>: <what went wrong + evidence path> → <run /debug | build it, specced but missing | apply the migration, built but not live>

Ran via <command/url>; verified <N> behaviors (evidence recorded). per AC detail in verify.md.

**For /check review**:
- <anything that worked but looked fragile: slow response, console warning, missing empty state>
```

The passing behaviors and their evidence are the record, not the summary; do not list each one. `/test` reads verify.md itself, so no "what to lock in" list here.

`/debug` for failures, `/develop` to build a surface that is missing or not applied, `/test` to make passing behaviors permanent. A FAIL conformance verdict means the feature is not done, even if every test is green.
