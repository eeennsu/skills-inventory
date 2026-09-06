# Audit Mode: gap-fill (Phase 4: root AGENTS.md already exists)

Trigger: no area argument, codebase exists, and root AGENTS.md already exists (including right after a legacy `CLAUDE.md` migration). Audit the whole codebase against what's written and fill the holes.

Pre-flight additionally: note root `AGENTS.md`'s path and every nested `AGENTS.md` path (excluding `node_modules` and `.git`).

Scan the whole codebase against the existing docs (a large repo through the read only scout, which returns a compact map) and work per the Gap-fill section of `agent-prompt.md`, with the root path and the nested paths as inputs.

After the scan, handle proposals before applying:
- Nested docs you created for clearly undocumented areas → already written; list them in the relay.
- `ROOT_GAPS` and `PROPOSED_ADDITIONS` to existing files → ask (`Add them now` / `Show me the diff` / `Skip for now`) exactly as in the area scan; apply with `Edit` (verbatim, no paraphrase) on `Add them now`.
- `CONTRADICTIONS` (docs the code disproves) → surface to the engineer, since these touch possibly curated lines. Relay each as "`<doc>` says *X*, but the code/spec shows *Y*" and let them decide (correct it, or update the code).
