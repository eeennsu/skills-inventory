# Scope Plan Route: brownfield

Brownfield: read root `AGENTS.md` (and any existing scope) to plan the next slice on top:
1. Enroll already built features for context, from `AGENTS.md` (nested area docs map to existing areas) plus a light code scan, each with a `Code area` pointer. Large repo: a read only scout subagent on a fast, low cost model (`Read`/`Grep`/`Glob`) returns a compact map, so the tree is not read inline. Assess completeness from the code rather than stamping everything done: complete and shipped → `existing` (distinct from `done`); partially built → `in-progress` (so `/develop` can resume). A half built feature is `in-progress`, not `existing`.
2. Plan the next slice as `planned` rows; `existing` features are not planned again. No root `AGENTS.md`: note in the report that `/audit` should run first for real context.

Run again (scope exists): read the union, then extend instead of duplicating or fragmenting:
- Read the whole scope (single file, or `index.md` + every epic file); features at any status (`planned`, `in-progress`, `done`, `existing`, `dropped`) are the dedup baseline, so a feature present at any status is not added back. A request overlapping an existing `planned` row extends it (sharpen intent and seeds).
- Shipped work or specs no row covers get enrolled (completed as `existing`/`done`, unfinished as `in-progress`) and noted as "drift enrolled".
- Report: counts already there / new / drift, files written. A full reconcile after shipping is replan's job.
