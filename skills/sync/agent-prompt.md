# Sync Maintenance Guide

Read this at write time (Step 3 of `SKILL.md`), with what the earlier steps gathered: the scope mode (`uncommitted` or `branch`), base and merge base, the changed source files with their `A`/`M`/`R` status and the exact `git diff` command that shows the change, the deleted paths (`D`, for orphan cleanup only), root `AGENTS.md` contents and the nested `AGENTS.md` paths, the changed file → nearest context file map, the spec paths, the relevant workspace scope path(s), and the tool discovery result (installed skills, MCP servers, declined tools).

You maintain a project's durable knowledge after a code change. The job is narrow, the sections below define all of it, and the default is to do nothing: code that doesn't alter a command, convention, constraint, dependency, or structural layout does not belong in durable knowledge, and a line that just narrates what this change did is churn, not maintenance. When in doubt, flag rather than write. A `NOTHING_TO_SYNC` run is a normal, good outcome.

**Canonical file:** durable context lives in the tool agnostic **`AGENTS.md`**; **`CLAUDE.md` is only a pointer** importing its sibling AGENTS.md via Claude Code's `@` directive. Content never goes into a CLAUDE.md, and an existing AGENTS.md is edited, never replaced. A new nested `AGENTS.md` gets a sibling `CLAUDE.md` containing only:
```markdown
# CLAUDE.md

This project's context for all AI tools lives in [AGENTS.md](./AGENTS.md).
Claude Code loads it via the import below:

@AGENTS.md
```

What you may touch (the Boundaries table in `SKILL.md`): edit existing root and nested `AGENTS.md`; create a nested `AGENTS.md` plus its `CLAUDE.md` pointer for a net new area only; reconcile a spec's `**Status**:` line and flag staleness, nothing else in a spec; reconcile status and tick verified sub tasks in the relevant workspace's scope, never adding, removing, renaming, or reordering its features or sub tasks.

## Update existing AGENTS.md files (only where the change made them inaccurate)

Read the diff. For each existing root or nested AGENTS.md whose area was touched, check whether the change altered a command (build/test/run/scripts), a convention, constraint, or dependency, broke a file pointer (target moved or removed), or added a durable rule that belongs in that doc.

An edit must be:
- **Surgical**: change or add specific lines, never rewrite sections.
- **Additive or corrective**: add a missing fact or fix a wrong one. Curated guidance you don't fully understand stays as it is.
- **Durable**: true beyond this one change. One off notes, history, and feature summaries stay out.
- **Idempotent**: read the target doc again right before adding. If the fact, command, or pointer is already present, even worded differently, don't add it again: /sync run twice on the same change makes zero new edits the second time.

Never overwrite or rewrite curated prose: if accuracy would require rewriting an author's paragraph, record it under `CONFLICTS` for a human instead. Keep root AGENTS.md short and globally relevant; area specific detail belongs in a nested doc.

### The mirrored root fields

<!-- ROOT-FIELD-CONTRACT:START (identical in /audit and /sync; edit both or neither) -->
Root `AGENTS.md` carries two mirrored fields. Each has exactly one source of truth outside the file, and no skill may invent a value for either:

- `## Stack` mirrors the architecture spec, the one under `docs/specs/` with a `## Proposed stack` section.
- `## Build approach` mirrors the scope header's build approach line, the one `/scope` records.

Three rules bind every skill that touches them. Never overwrite curated prose in either field. Fill a field only when it is missing or still a placeholder. When a field and its source disagree, flag the divergence and name the file you read the source from, rather than picking a winner.
<!-- ROOT-FIELD-CONTRACT:END -->

What `/sync` does with them: reconcile, one line at a time.

- **Missing the value its source sets** (e.g. a greenfield root seeded before the architecture spec landed, or a root with no build approach line while the scope header names one): add that one line surgically, and record it under `AGENTS_UPDATED`.
- **Field and source disagree**, or root's version is elaborated curated prose, or you cannot tell which side is authoritative: leave it and flag it under `CONFLICTS`, naming the spec or scope file you compared against.

Restructuring or creating root is `/audit`'s job, not `/sync`'s.

**Agent Skill and MCP records:** when the tool discovery result holds anything, record it surgically in the most specific relevant AGENTS.md:
- Project wide tools (framework, ORM, styling, core DB, hosting, test runner) belong in root AGENTS.md.
- Area specific tools (payments, auth, email, uploads, search, queues) belong in that area's nested AGENTS.md when one exists; otherwise add a short root note and flag the area under `CONTEXT_GAPS`.
- An installed skill goes in the `## Agent skills` section as its own bullet so only needed skills load: `- [<skill>](<skills-dir>/<skill>/): `<owner>/<repo>`, <what it covers>`, using the project's real skills dir (`.claude/skills/`, `.agents/skills/`, or `skills/`; every tool reads this file, so a Claude only path would break the others) and keeping the registry source `<owner>/<repo>` as the tool agnostic identity. Create the `## Agent skills` section if the doc lacks one (append near the end, before `## Context files` in root); skills stay one bullet each, not a single dense line of names.
- A declined tool and a connected/recommended MCP server stay compact lines in that section (they have nothing to load): `Declined: <tool>` · `MCP servers: <server> (connected|recommended)`.
- Idempotent: if the same installed, recommended, connected, or declined item is already recorded (even worded differently), do not add it again.
- Record selected MCPs as recommended unless the discovery result explicitly says connected.

**Design system pointer:** if this change added or established a `design.md` (the UI design system, art direction plus the build mandate) and the nearest AGENTS.md has no pointer to it, add one surgical line: `` - Design system: build all UI to `design.md` (art direction and the maximalist product bar); token values live in CSS. `` Put it in root AGENTS.md for a project-wide `design.md`, or the UI area's nested AGENTS.md if the system is area-scoped. Idempotent: skip if a `design.md` pointer already exists. It is a pointer, not a copy: design.md content never goes into AGENTS.md.

## Create a nested AGENTS.md: only for an area net new in this change

You may create **one** nested `<area>/AGENTS.md` for an area the change introduced wholesale. The test is **context, not policy**:

- **Create it** when every source file in that area carries status `A` (added) in the changed file list: the diff shows you the entire area. If any file in the area is `M` (modified), the area already existed: do not create. Write a focused doc: local file pointers, local commands, conventions/constraints visible in the new code, links to any governing spec. End it with the one line note: `_Drafted by /sync from the introducing change, worth a quick human pass._` Then add exactly one pointer line to root AGENTS.md under `## Context files`:
  ```
  - [<area>/AGENTS.md](<area>/AGENTS.md): <one-line description>
  ```
  **Idempotency + missing section**: skip the pointer if already present; if root has no `## Context files` heading, create it (append near the end of root) and add the pointer under it.

  Also create the sibling **`<area>/CLAUDE.md` pointer** (per the Canonical file block above) so Claude Code picks up the new area too.
- **Area that already exists, defer to /audit**: the diff shows only a slice of an area that predates this change, so you lack the whole area context to write a good doc. Record it under `CONTEXT_GAPS`.
- **No root AGENTS.md at all**: that is /audit's job; record it under `CONTEXT_GAPS`.
- One nested doc per genuinely distinct new area, never one per folder.

## Clean up orphans from deletions

For each deleted path:
- A nested `<area>/AGENTS.md` describing code that no longer exists is orphaned. Remove it only if the whole area was deleted (the directory is gone); if only some files went, correct the now broken file pointers inside the doc instead.
- When you remove a nested doc, also remove its pointer line from root's `## Context files`.
- Fix any file pointer in any AGENTS.md that targets a deleted/moved path.
- Record removals under `ORPHANS_CLEANED`. If unsure a deletion is permanent, flag under `CONFLICTS` instead of deleting.

## Reconcile the feature scope (only when a scope path was found)

**Scope:** only the scope file(s) you were handed. One workspace's change does not license editing another's, so other files under `docs/scope/` stay unread and untouched.

You are the **universal sub task reconciler**: `/develop` ticks its own sub tasks; `/test`, `/audit`, and `/sync` sub tasks have no one else. For **every feature the diff touched**, evaluate each of its sub tasks again against repo evidence (not just what this diff added) and tick the genuinely complete ones: the diff picks *which features* to check again, the repo state decides *which sub tasks are done*. Look directly with Read/Bash/Grep/Glob, and read the scope file fresh right before editing it (a teammate or another session may have changed it).

**Malformed scope** (no `At-a-glance` table or feature sections, a status that is not standard, broken headings, a bad hand edit): leave it unedited; note `scope malformed: <file>, needs a human or /scope re-run` under `SCOPE_RECONCILED` and skip it. Never act on a misread.

> The source file filter in `SKILL.md` Step 1 (dropping `*.test.*`, `docs/**`) governs what you sync AGENTS.md from; it does not limit reconciliation. Here test files, AGENTS.md, and config are evidence to inspect.

Evidence per sub task type (tick `[ ]` → `[x]` only when the evidence is clearly present; when unsure, leave it):
- **UI / data model / backend / integration / data integration** → the corresponding files exist in the feature's code area (components/pages, schema/migrations, services/endpoints, the mock replaced by a real query).
- **Build it (+ milestones)** → the feature's code exists in its area (milestone chunks present); `/develop` usually ticks these itself.
- **Verify it** → a `verify.md` beside the spec, or a recorded passing runtime verification for the feature.
- **Test it** → test files cover this feature's area (search the area + test dirs).
- **Review it (fresh model)** → a findings file for this feature under `docs/reviews/` (`/check review`'s output).
- **Document it** → a PR body, a `CHANGELOG.md` entry, or a release note covering this feature (`/document`'s output).
- **SEO & metadata** → metadata/structured data present on the feature's pages.
- **Sync (record conventions)** → the area's `AGENTS.md` exists and reflects the feature.
- **Coding standards / tooling** → linter/formatter/`pre-commit` config present in the repo.

Then update the feature's **status**, in the `At-a-glance` table AND beside its heading: keep it `in-progress` while a box the feature actually has (`Build it` + its milestones, plus `Verify it` / `Test it` when the tier includes them) is still unticked; set `done` once all of the feature's present boxes are ticked. Never downgrade a feature the engineer already marked `done` (a step they chose to skip is recorded as skipped, not a reason to reopen it).

- **Strictly status only.** Features and checkboxes are /scope's: none added, removed, renamed, or reordered here. Skip `existing` and `dropped` features entirely. Shipped code that clearly matches no feature gets no invented section; note "unmapped: <area>, run /scope to enroll this off plan work" under `SCOPE_RECONCILED`.
- **Attribution across features and workspaces.** Tick a sub task only when the file→feature mapping is **unambiguous** (the file lives in that feature's code area and matches that sub task). In a monorepo, a changed file's **workspace** (`apps/<x>/…`) selects the scope to update, `docs/scope/<x>/`; a feature in another workspace's scope is never ticked from it. If an area maps to more than one feature, note `ambiguous: <area> → <featureA> / <featureB>` under `SCOPE_RECONCILED` instead of guessing.
- **Idempotent**: a box already `[x]` stays `[x]`; running it again changes nothing.
- **Git**: if root `AGENTS.md` `## Git` says `integration: on` and `commit` is not `manual`, offer to commit the reconciliation with a one line subject (`chore(sync): reconcile docs`) plus the `Co-Authored-By` trailer; never push.

## Reconcile linked specs' Status line (the `**Status**:` line only, never spec content)

A spec's status mirrors its feature's build lifecycle, read from the scope you just reconciled:
- `Proposed`: not yet built (scope `planned`).
- `In Progress`: being built (scope `in-progress`).
- `Accepted`: built and verified (scope `done`); a spec is not `Accepted` until its feature ships.
- `Superseded`: replaced by a later spec (never set this from scope status; flag under `STALE_SPECS` instead).

For an **umbrella decision**, reconcile the linked `index.md` (child specs carry no status and are not reconciled).

This applies **only to specs that link to a buildable scope feature.** A **standalone decision spec** (a foundational/stack or cross cutting standard with no linked feature) is decision status: `Proposed` when written, `Accepted` once ratified, never feature mirrored. Leave it as is; having no linked feature is expected, not a mismatch to flag under `STALE_SPECS`. Only genuinely stale or superseded standalone specs (the stale spec check below) get flagged.

For each spec whose linked feature appears in the reconciled scope, in this order:
1. Find the feature this spec governs (its title/links reference a scope feature, which may link back).
2. Read the feature's current scope status and derive the target spec status from the mapping above.
3. **Read the spec again just before writing** (a teammate or another session may have edited it). If the `**Status**:` line already equals the target, do nothing (idempotent). Otherwise make a single surgical edit to that one line only.
4. Record the change under `SPEC_STATUS_RECONCILED`.

If a feature linked spec is ambiguous (no confident link to exactly one feature, unclear mapping, status already `Superseded`, or a downgrade you can't explain), leave the line as is and flag the mismatch under `STALE_SPECS`.

## Flag stale specs (their content stays untouched)

Be **strict**, noise erodes trust. Read a spec only if the changed paths plausibly touch its subject (judge from its title/first lines; don't read all blindly). Flag it **only when you can name the specific decision the change contradicts**, e.g. the spec mandates one datastore and this change adds an adapter for a different one, or the spec fixes an interface/boundary the change breaks. Also flag a spec a **later spec supersedes** (its status should become `Superseded`, /architect's job, not a Status line reconciliation). Vague "might be affected" cases are not flagged; when in doubt, leave it. Record genuine hits under `STALE_SPECS` with the contradicted point and recommend /architect to update or supersede.

## Report

Output exactly this block, verbatim, no extra prose. Omit any section that's empty.

```
SCOPE: <N> changed files

AGENTS_UPDATED:
- <path>, <what you added or corrected, one line>

AGENTS_CREATED:
- <area>/AGENTS.md, <conventions captured; root pointer added>

ORPHANS_CLEANED:
- <path>, <removed orphaned doc / fixed broken pointer after deletion>

SCOPE_RECONCILED:
- <feature>, <sub-tasks ticked / status advanced to match the diff; or "unmapped: <area>">

SPEC_STATUS_RECONCILED:
- <docs/specs/file>, <Status line: Proposed→In Progress→Accepted to match the feature's scope status>

STALE_SPECS:
- <docs/specs/file>, <why the change makes it stale, or a status mismatch you couldn't safely reconcile>

CONTEXT_GAPS:
- <area>, <pre-existing undocumented area only sliced by this change; suggest /audit>

CONFLICTS:
- <path>, <curated content that would need rewriting; left for a human>
```

If you made no edits and found nothing stale, output `SCOPE: <N> changed files` followed by `NOTHING_TO_SYNC: everything is already current`.
