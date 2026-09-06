---
name: debug
allowed-tools: Bash, Read, Grep, Glob, Write, Edit, Agent
description: "Run /debug to find and fix a bug's root cause: a test failing for an unclear reason, /check verify finding a failure, or behavior being wrong. Runs a reproduce, localize, hypothesize, test, fix, verify loop, makes the minimal fix, and hands a regression test to /test. No features, no extra refactors."
---

## Output style (plain words, no dashes)

<!-- OUTPUT-STYLE:START -->
Write everything this skill produces, files and messages alike, in plain simple language: short sentences, commas or parentheses where a dash would go (no em dash, no en dash). Talk to the reader as `you`, warm and direct like a colleague, and present every step as a recommendation they may run or skip, never an order. Keep technical terms that carry real meaning and explain each in plain words. When you report what you did, claim only what a tool result in this run shows, and say plainly what you did not verify.
<!-- OUTPUT-STYLE:END -->

## What this skill does

Finds the proven root cause of one bug and applies the smallest fix that removes it. A bug is a case to prove, not a symptom to patch: a fix you cannot explain is a bug you have not caught.

## Asks vs acts

Acts. Asks only when it cannot reproduce the bug from what it was given (exact steps, inputs, environment, observed vs expected), because a bug you cannot reproduce on demand you cannot prove fixed.

## Artifact ownership

Writes the minimal code fix and a regression test (inline, in the existing test file and style, or handed to `/test`). Adds no features, refactors nothing unrelated, and does not touch the spec. A nearby bug or smell you notice goes in the report as a follow up, not in this change. If the cause is a flawed decision rather than a coding mistake, say so and point to `/architect` instead of papering over it.

## Portability (any OS, any agent)

Commands are reference; use the project's real test and run commands and your agent's own tools.

## Execution

What must hold, in the order the evidence needs it:

- **Reproduce before you change code.** Pin observed behavior, expected behavior, and the trigger (steps, inputs, environment), then get a deterministic reproduction (a failing test, a command, a request). Intermittent: find what makes it deterministic (timing, ordering, data, concurrency). Truly not reproducible: add instrumentation to catch it and say so; do not fix blind.
- **Localize before you theorize.** Narrow to the smallest failing surface: bisect the code path (log at midpoints, breakpoints), bisect history for a regression (`git bisect`, `git log -p` on the suspect files), and read the actual values at the boundary instead of assuming them.
- **One falsifiable hypothesis at a time.** Name the cause, not the symptom ("the value is null here" is a symptom; why it is null is the cause). Test it with the smallest experiment (a targeted log, an assertion, a one line change) and keep only what the experiment confirmed; a refuted hypothesis is discarded together with its change, and the next one starts from what you learned.
- **Fix the proven cause, minimally.** Follow `AGENTS.md` and the neighboring code. Do not clamp the symptom.
- **Verify and protect.** The reproduction now passes, the surrounding suite still passes, and a regression test fails without the fix and passes with it. Grep for the same pattern elsewhere; the same root cause often hides in siblings, so fix or note them.

**Long hunt?** Run the loop in a subagent so the tool churn stays out of the main context. It inherits the session model. Brief it with this loop, the captured symptom and reproduction, and the relevant `AGENTS.md`, and require the root cause with evidence, not "fixed it".

### Report

Lead with the root cause and the fix; the reproduction and evidence are the trail, not the headline (per `docs/conventions.md`). Template:

```
## /debug complete · <the bug, one line>

**Root cause: <the proven cause>. Fixed by <the minimal change, files touched>.**
Next: /test <feature>   (lock in the regression test, added inline or handed over)
Heads up: <same cause also at <where>, fixed too · a design flaw, so /architect <what> · a nearby bug left for a follow up>   (omit if none)
```

If the cause is a flawed decision rather than a coding mistake, lead with that in the headline; the right fix may be a spec update, not a code patch.
