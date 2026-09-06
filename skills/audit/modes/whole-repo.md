# Audit Mode: whole-repo scan (Phase 2: root + judged nested)

Trigger: pre-flight classified the repo as clearly established (real feature code, real history, no workflow setup in progress), or Phase 0 → `Existing codebase`.

Scan the codebase for its stack, commands, major areas, conventions, and gotchas; for a large repo, offload the reading to the read only scout and write from its map. Once the stack is known, run the Tool skills sweep (`modes/tool-skills.md`). Then write root plus the nested docs per the Whole-repo section of `agent-prompt.md`, with root noted as missing and the workspace list if the repo is a monorepo.
