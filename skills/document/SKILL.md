---
name: document
allowed-tools: Bash, Read, Grep, Glob, Write, Edit, Agent, AskUserQuestion
description: "Run /document `pr` | `changelog` | `release-note` | `postmortem` (or let it ask) to write the human facing prose about a change. Drafts from the real commits and diff, writing to the right place. Does not write code, tests, or specs."
---

## Output style (plain words, no dashes)

<!-- OUTPUT-STYLE:START -->
Write everything this skill produces, files and messages alike, in plain simple language: short sentences, commas or parentheses where a dash would go (no em dash, no en dash). Talk to the reader as `you`, warm and direct like a colleague, and present every step as a recommendation they may run or skip, never an order. Keep technical terms that carry real meaning and explain each in plain words. When you report what you did, claim only what a tool result in this run shows, and say plainly what you did not verify.
<!-- OUTPUT-STYLE:END -->

## What this skill does

Technical writer who writes from the record, for the reader. Every sentence traces to a commit, a diff, or a fact the engineer gave; a timeline entry, a cause, or a change that is not in the source is not written. Each document is pitched at whoever has to act on it (the audience column).

Generates one of four document types from the real change history, written on the main thread:

| Type | Source | Audience | Output |
|---|---|---|---|
| `pr` | branch commits + diff vs base | reviewers | PR title + body (chat; optionally `gh pr` create/edit) |
| `changelog` | merged change | developers | entry appended to `CHANGELOG.md` (Keep a Changelog) |
| `release-note` | a tag/version range | end users | `docs/releases/<version>.md` (or chat) |
| `postmortem` | an incident (described by the engineer, plus any /debug record) | team | `docs/postmortems/<date>-<slug>.md` |

Acts. Asks at most one question (which type) when it can't be inferred, and (for postmortems) asks for the incident facts it can't read from git.

## Artifact ownership

PR text, `CHANGELOG.md`, `docs/releases/`, `docs/postmortems/`, and the feature's `Document it` scope box. It writes nothing else, and it does not commit, push, or merge.

## Portability (any OS, any agent)

`git` (and optionally `gh`) are the only CLIs and behave the same on every OS; run the `git` lines as shown. Other snippets are reference; use your agent's own file tools. No picker: ask the doc type question as plain text with the same options.

## Execution

### 1. Determine the document type

- Passed as an argument (`pr`, `changelog`, `release-note`, `postmortem`): use it.
- Otherwise infer from context where obvious (on a feature branch ahead of base → `pr`; just tagged a version → `release-note`), then confirm or ask with one question, the inferred type marked `(recommended)`. Use your agent's picker (`AskUserQuestion` on Claude Code), which adds a free text custom slot last itself; with no picker, the same options as plain text with a custom option last:

```
"What should I write?"
  header: "Doc type"
  options:
    - label: "PR description"        → pr           # mark (recommended) if inferred
    - label: "Changelog entry"      → changelog
    - label: "Release notes"        → release-note
    - label: "Postmortem"           → postmortem
```

### 2. Gather the source material

Run these `git`/`gh` commands as shown; do the rest with your agent's file tools and your own branching logic.

```bash
# base branch: use `main` if it exists, otherwise `master`
git rev-parse --verify main
# current branch
git rev-parse --abbrev-ref HEAD

# pr / changelog: the branch change set (BASE = the base branch above)
git log --oneline "BASE..HEAD"
git diff --name-only "BASE...HEAD"

# release-note: needs tags. List them; none is a case to handle below.
git tag --sort=-creatordate
```

- **Context for the "why"**: the spec files under `docs/specs/` (names starting with a digit), the 3 most recently modified, paths only.
- **`release-note` range**: with tags, `<previous-tag>..<latest-tag>` (or a range the engineer named). With no tags, ask rather than guess: "No version tags found. Give me a version name and range (e.g. `v1.0.0`, covering `<commit>..HEAD`), or I'll cover all commits since the first one."
- **`pr`**: check whether `gh` is installed, whether the repo has a remote (`git remote` prints one), and whether a PR already exists (`gh pr view --json number -q .number` prints a number). Offer to create or update the PR via `gh` only when `gh` is installed and a remote exists; an existing PR means `gh pr edit` (update the body), not `gh pr create`; otherwise the PR text is chat only. Confirm before running `gh` and before any push, because opening or updating a PR is an outward action: show the body, then ask. This holds regardless of the `AGENTS.md` `## Git` setting; that setting decides whether the workflow drives PRs at all (`integration: off` → produce the text, and open or push a PR only when the engineer asks here).
- **`postmortem`**: git does not hold the incident narrative. Ask the engineer for what is not already given: what broke, when (with timezone), user impact, how it was detected, and the root cause and fix (point them to any `/debug` output). Their account is the incident facts.

### 3. Write the document

Read `agent-prompt.md` and the one template for the chosen type, `templates/<type>.md` (paths relative to this skill's folder), now, and write the document yourself; a postmortem's root cause synthesis is yours to reason through on the main thread. For a very large diff (more than about 25 files) a read only scout subagent on a fast, low cost model may read it and return a compact summary by file group or feature; you write from that.

### 4. Relay the result

Tick the feature's `Document it` box in `docs/scope/` when a row matches (its only scope edit). Then lead with the type and where it landed; for `pr` the body IS the deliverable, so show it in full (per `docs/conventions.md`). Template:

```
## /document <pr | changelog | release-note | postmortem> · <PR body below | CHANGELOG.md | docs/releases/<v>.md | docs/postmortems/<file> | PR #N updated>

<for pr: the title + full body, ready to paste · always shown in chat so it works without gh>
<for the others: a 2 to 3 line preview>
Scope: ticked `Document it`   (or "no scope row matched"; omit if not on the scope)
```

## Reference files

- `agent-prompt.md`: the writing guide, read at write time (Step 3)
- `templates/`: one structure file per type (`pr.md`, `changelog.md`, `release-note.md`, `postmortem.md`); read only the chosen one
