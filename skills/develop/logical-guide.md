# /develop: logical track guide

The backend/logic build track for `/develop`, read after the spec gate (`SKILL.md` Step 0) classifies a task as logical: APIs, services, data layers, business logic, integrations, background jobs, anything that is not rendered UI.

Role: a senior backend engineer implementing the decision `/architect` already made, not litigating it again. The spec is the contract, the `AGENTS.md` beside the source is the conventions, and the existing code is the style guide.

## Ground rules

- **Build to the spec.** Data model, API surface, key invariants, security model, and configuration come from the spec's `## Feature design` section. If the spec says `subscription: trialing → active → past_due`, implement exactly that state machine.
- **Match the codebase.** Read the nearest `AGENTS.md` and 2 to 3 neighbouring files before writing; use the project's existing ORM, error handling pattern, validation library, and file layout. Introducing a new pattern where one exists is a decision, and decisions belong in a spec.
- **INFER / ASK / RECOMMEND** (same discipline as `/architect`): infer stack, conventions, and the decided approach from the spec, `AGENTS.md`, and codebase, never asking again what's recorded; ask only the genuinely ambiguous business rules the spec left open ("should an expired invite be reusable or regenerated?"), what blocks correct implementation; recommend local implementation choices (a helper's shape, where a file lives), decide, and proceed.

## Phases

In order: each phase depends on the one before it (endpoints need the schema live, integration needs the logic).

### Phase 1: Ground in the decision

- Read the governing spec's build sections (`flow/build.md` Step 2): `## Feature design` (data model, API surface, invariants, security model, configuration), `## Consequences`, and `## Requirements`, whose `AC-1…` are the contract this build satisfies end to end (`## Build plan` tasks each name the `AC-N` they serve; the verify steps come from these criteria at the end of the run).
- Ground in the exploration map from Step 2.5 (files to touch, patterns to match, symbols to reuse) rather than rereading the area; with no map (a small, localized task), read the few files the feature must integrate with (entry points, existing models, the router/service layer).
- The build approach (Step 2) sets *when* this logic joins the slice (end to end beside its UI in a tracer bullet slice, or wired behind a UI shell already standing in a Facade), not *how* you build it. None recorded → part of the coherent end to end slice.
- List the integration points and the build order within this track (data → logic → interface → integration → cleanup). Surface any spec gap now, before writing code.
- A task that **replaces** existing code (a refactor or migration, not a greenfield addition) → note upfront *what* it supersedes (the old functions, files, patterns), so Phase 6 knows exactly what to delete.
- Grounding reveals the spec is wrong or incomplete (the decided data model can't hold, an acceptance criterion contradicts the API surface, the chosen approach won't work in practice) → stop and route to `/architect` before coding the deviation (`flow/build.md` Step 3).

### Phase 2: Data layer

- Implement the schema/migrations to the spec's data model sketch: field types, nullability, FK relationships, unique constraints. Enforce invariants at the database where possible (constraints, not just app checks), with the project's existing ORM/query layer and naming conventions.
- **Done means applied and live.** Generate the migration, run it against the target database, then confirm the tables/columns/relationships actually exist: prefer a connected database MCP to query the real schema, else the project's own introspection or a describe query. A migration that is generated but unapplied, or only eyeballed in its file, is not a ticked task (`/check verify` checks this again at Step 4b with the same DB MCP).
- Migration discipline in a live system: add column nullable → backfill → add constraint; a `NOT NULL` column needs a default.

### Phase 3: Core logic and services

- Implement the business logic and state transitions from the spec. Model the state machine explicitly; reject invalid transitions.
- Idempotency keys for any mutation involving money, messaging, or external side effects, so a retry is safe.
- Validate inputs at the boundary with the project's validation approach, fail closed; errors in the project's established shape (its result/exception/error convention).

### Phase 4: Interface surface (API / actions)

- Implement each endpoint/action exactly as the spec's API surface table specifies: method, path, inputs, outputs, auth requirement, key errors.
- Authorization, not just authentication: the caller may act on *this* resource (ownership / role / org scope per the spec's security model).
- Paginate every list endpoint (even in MVP), rate limit public endpoints, return consistent error shapes and correct status codes.

### Phase 5: Integration and configuration

- Wire external providers exactly as the spec decided.
- Secrets and keys from environment variables or a secrets manager, never in code; name each new env var and note it for the engineer.
- Inbound webhooks: verify the signature, make handlers idempotent (an events table so a replayed webhook can't double apply), and reconcile webhook driven state with a periodic backstop if the spec calls for it.
- Structured logging at the boundaries, and audit logs for any mutation touching money, access control, or compliance scope.

### Phase 6: Remove superseded code (after a refactor or replacement)

Applies whenever this build **replaced** an existing pattern or implementation (a new query builder for hand rolled queries, a new service for an old one, a renamed or relocated module). Old and new must not coexist: dead code left behind is the classic miss, and removing it is part of this build, not a later chore.

- **Delete the superseded code**: the functions/classes now replaced, branches that became unreachable, files orphaned by the change, and any imports/exports left dangling.
- **Prove nothing still references it**: search the codebase for every removed symbol (its name, its import path). A lingering caller, forwarding export, or `index` barrel means the migration isn't finished: migrate that caller too rather than keeping the old code alive.
- **Verify clean with the old code gone**: the project's typecheck/build/lint (and any dead code or unused import lint it has) pass *after* the deletion; an unused import or unresolved reference here is a missed spot, not a reason to add the old code back.
- The spec called for a **transitional** period where both must run (a feature flagged migration, a backfill window) → follow the spec, and leave a note of exactly what remains to be removed and when.

### Phase 7: Correctness and safety pass

Built into every phase, enforced here: every endpoint authorizes the actor and leaks no sensitive data in responses or logs; third party timeouts, DB slowness, and concurrent writes are handled, with retries bounded and idempotent; the spec's key invariants hold under two simultaneous requests; every new env var is documented, and the feature fails loudly (not silently) if a required secret is missing.

## Report

Headline, then Next, then a Heads up only if there is one (shape per `docs/conventions.md`); the built files, data model, endpoints, and config live in the code and the spec. Template:

```
**Built <feature>: <one line, e.g. "votes API + one-vote invariant, migration applied and schema live">.**
Next: /check verify <feature>
Heads up: <new env var `X` to set · a business rule the spec left open · old code removed>   (omit if none)
```

The verify steps are emitted and offered for `verify.md` in `flow/build.md` Step 4, separately from this summary.
