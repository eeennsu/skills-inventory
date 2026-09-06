# Document Writing Guide

Read this at write time (Step 3) together with the one template for the chosen type. The template fixes the structure: same sections, same order, every section filled ("None" when a section genuinely has nothing, not padding). Prose stays tight: no point made twice, no boilerplate, no marketing.

## Sources

- The diff is the source of truth. Read it (and changed files where you need detail) so every statement is backed by a real change. Commit subjects are hints, often terse or sloppy; where they and the diff disagree, the diff wins.
- A very large change: write from the scout's summary by file group or feature instead of reading every line.
- The "why": the recent spec paths from Step 2 carry the rationale when the template asks for motivation; do not speculate beyond them. `AGENTS.md` (or `CLAUDE.md` as fallback) supplies the project name and conventions, and can name the commit convention a PR title follows.
- A postmortem is built from the incident facts the engineer gave in Step 2; nothing beyond them is invented, and the template says how unknowns are marked.
- Values carried from Step 2: today's date, the gh action for `pr`, the version and range for `release-note`.

## Grounding and safety

- Describe only what the change does. A performance win, security fix, or behavior change you cannot point to in the diff is not claimed; release notes translate real changes into user benefit without overstating.
- Secrets in the diff (credentials, tokens, API keys, connection strings, private URLs) are never reproduced in a document. Refer to them generically ("rotated the API credentials") and flag that a secret appeared in the diff.
- Write to the target the template names, and edit surgically: an existing `CHANGELOG.md` gets an entry added, not a rewrite.

Then return what Step 4 expects: for `pr` the full title and body; for the others a 2 to 3 line preview and the path written.
