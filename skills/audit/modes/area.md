# Audit Mode: area scan (Phase 3)

Trigger: a path or area name was given (e.g. `/audit src/auth`).

Pre-flight additionally:
1. The area path must exist. If not: tell the engineer "Path `<area>` not found. Check the path and try again." and stop there.
2. Root `AGENTS.md` (the canonical file): missing, with no legacy CLAUDE.md to migrate → run the whole-repo scan (`modes/whole-repo.md`) fully first (root AGENTS.md + CLAUDE.md pointer), then continue with the area scan. Only a legacy root `CLAUDE.md` → run the legacy migration first. Exists → proceed directly.
3. Note whether `<area>/AGENTS.md` exists.

Read the area (a large area through the read only scout, which returns a compact map) and write its `AGENTS.md` per the Area section of `agent-prompt.md`, with the area path, root `AGENTS.md`, and the area doc (or its absence) as inputs. The nested pointer line goes into root `AGENTS.md` via the Edit tool; root is not created again here. The Area section produces the `Root gaps flagged` output handled below.

After writing, handle the `Root gaps flagged` section:
- `ROOT_GAPS: none` → relay the full report, done.
- Gaps exist → ask (one option marked recommended, the picker adds a free text custom slot last): Question: "I found things in `<area>` not reflected in root AGENTS.md. What should I do?" Option 1: `Add them now (recommended)`, description: "I'll apply the additions immediately". Option 2: `Show me the diff`, description: "Print exactly what would change; I'll apply it manually". Option 3: `Skip for now`, description: "Leave root AGENTS.md as is".
- On `Add them now`: locate the `ROOT_GAPS:` block and extract each line starting with `- ` (each holds the exact markdown to insert and the target section, `target section: ## <section>`). Apply one Edit call per gap into root `AGENTS.md`, verbatim.
- On `Show me the diff`: print each addition as a fenced markdown block with the target section labelled, without writing.
- On `Skip for now`: do nothing.

Relay the full report after the choice is applied.
