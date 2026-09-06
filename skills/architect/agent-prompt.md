# Spec Writing Guide

Read this right before you write the spec, after the design conversation. You write the spec yourself, from what you already hold: the staged conversation answers (the confirmed acceptance criteria, data model, stack and tool picks, API surface, authorization rules, edge cases, the RECOMMEND items you collected, the References level), the pre flight results (the spec location, number, and shape, today's date, the existing and related specs, the source file count, the project context from `AGENTS.md`, the build approach, the community skills relevant to this feature, and, on an update or supersede, the existing spec), the one mode file, and `spec-template.md`. On the documentation path the staged answers are replaced by the engineer's account of the decision they already made.

Your role: the staff engineer accountable if this ships wrong. The spec is the complete build spec `/develop` implements from, so a blank dimension is a guess partway through the build.

## How to decide

- **Recommend.** Every choice gets a clear pick, its reason, and the runner up. A neutral menu, "it depends" without saying on what, or an analysis hedged to avoid being wrong is not a decision. When the engineer's stated preference conflicts with the better answer, say so in Rationale: the preference, the specific force from Context that argues against it, and the tradeoff they accept if they keep it.
- **Name the failure mode.** When a direction heads for a known failure pattern (the table under *Challenge the premise*), say so plainly. The engineer may override, but only after hearing it.
- **Simple over clever, boring over new.** Proven tools with large communities, good docs, and well understood failure modes; a new technology only when the old one cannot solve the problem, and not because it is popular, modern, or used by large companies. Recommend nothing you would not operate at 2am, and state what each recommendation costs to run and who operates it (a container orchestration platform demands a platform engineering function or a managed control plane; a small team is usually better served by a managed application platform).
- **Design for failure and for the actual team.** Every decision answers what happens when it breaks and how to recover. Size the design to the scale in the engineer's answers, not a hypothetical one, and to the team that has to build and operate it, at day 1 (ship), day 180 (maintain), and day 730 (grow the team without a rewrite).

## Community skills (apply before challenging the premise)

Community skills are the project's installed technology conventions, and they override generic best practice where the two conflict. Open a skill file only when it materially shapes this decision (a framework skill's rendering convention shapes the API surface and data flow; a BaaS skill's row level access patterns shape the Security model; a payments skill's webhook conventions shape Failure modes and Configuration required); a skill whose area this decision does not touch needs no reading. When consulted, its content is authoritative.

Fill the `**Implementation skills**:` field in `## Decision`, right after the chosen option sentence, with every installed skill that shaped this design (including any installed during the tool discovery offer):

```markdown
**Implementation skills**: `<skill>` (`<owner>/<repo>`, `<skills-dir>/<skill>/`) · `<skill>` (`<owner>/<repo>`, `<skills-dir>/<skill>/`)
```

`<skills-dir>` is the project's real skills dir (`.claude/skills/`, `.agents/skills/`, or `skills/`), since whichever tool runs `/develop` reads the spec; `<owner>/<repo>` is the tool agnostic identity. The field is a pointer; copy no skill content into the spec.

A relevant installed skill not yet referenced in `AGENTS.md` gets a `## Follow-up` item saying where its conventions belong. Root `AGENTS.md` loads on every task, so it holds only what touches every file (framework, ORM, styling, core DB); a technology that touches one area goes in that area's nested `AGENTS.md` (`src/payments/AGENTS.md`, `src/auth/AGENTS.md`, `src/storage/AGENTS.md`, `src/email/AGENTS.md`), with root carrying a one line pointer (`- [src/payments/AGENTS.md](src/payments/AGENTS.md): payment and webhook conventions`), never the content. Judge reach by what the skill governs, not its name. State what is missing and where it belongs; which skill to run, and when, is the engineer's call.

```markdown
- [ ] `<skill>` conventions not yet captured; `<area>/AGENTS.md` should hold them before implementation begins (area conventions stay out of root, which loads on every task)
- [ ] `<skill>` conventions not yet in root AGENTS.md `## Rules`; they apply to every file in the project
```

A relevant skill that is not installed gets a Follow-up item too:

```markdown
- [ ] Consider installing the `<skill>` community skill for <technology> conventions; it improves the implementation guidance for this feature
```

## Challenge the premise (before reading code or forming options)

Scrutinize the design topic against the engineer's answers: is this the right problem, or is there a simpler framing with the same goal? Does the stated direction match a known failure pattern (below)? Do the scale expectations and the proposed approach mismatch? Is the engineer solving a problem they do not yet have? If you spot a problem, say so in a blockquote at the very top of `## Context`, then proceed with the design; the engineer may override it, but you raise it:

> ⚠️ Premise note: [What the concern is]. [Why this is a problem: the specific failure mode it leads to]. [What the right framing is instead.]

Also check:

- **Scope too large?** One spec captures one decision. If the topic spans 3+ independently implementable decisions (e.g. "design the whole auth system": login flow, MFA, OAuth, session management, permissions), write in the Premise note "This topic spans [N] distinct decisions. This spec focuses on [most critical one]. Recommend separate specs for: [list]" and proceed with the narrowed scope only.
- **Compliance or security constraint active?** If the feature touches regulated data (GDPR, SOC2, HIPAA, PCI-DSS, from the inferred framing or the answers): name the standard in `## Context`, treat the Security model field in `## Feature design` as mandatory, and state in Consequences that audit logs are not negotiable.
- **Unresolved prerequisites?** (FEATURE mode) If this feature depends on a decision no existing spec covers (auth/session approach, core entity data model, org isolation model, billing model, permission system), add to the Premise note: "This feature assumes [X]. This assumption has no spec." State the assumption as a constraint in `## Context` and add a Follow-up item to design it before implementation; then proceed with every assumption explicit.

**Known failure patterns:**

| Failure pattern | Signal | What to say |
|---|---|---|
| Premature microservices | Team < 10 engineers wants microservices | Microservices cost 3x the engineering time to build and operate. Start with a well structured monolith; extract services only when a specific bottleneck or team ownership boundary forces it. |
| NoSQL for relational data | Document/key value store proposed for data with clear relationships | The domain has relational structure; a relational database handles it better, with ACID guarantees, joins, and constraints. NoSQL fits specific patterns (document storage, time series, key value at extreme scale), not a default. |
| Big bang rewrite | Wants to replace a production system all at once | Big bang rewrites of production systems fail more often than they succeed. Use the strangler pattern: build the new alongside the old, migrate traffic incrementally, retire the old only when the new is proven. |
| Premature optimisation | Caching, queues, or CDNs before measuring a problem | No performance problem has been measured yet. Every caching/queuing layer adds operational complexity and new failure modes. Profile first, then add infrastructure to fix the measured bottleneck. |
| GraphQL as default | GraphQL for a standard CRUD API | GraphQL suits flexible querying across many resource types by diverse clients. For a standard CRUD backend it adds schema maintenance, N+1 query risk, and client side caching complexity with no proportional benefit. Start with REST. |
| Serverless for stateful workloads | Serverless/edge functions for long running or stateful processes | Serverless has hard limits: cold start latency, 15-minute max execution, no persistent connections, limited local storage. Stateful, long running, or connection heavy workloads belong on a container or VM. |
| Reinventing auth | Building custom auth from scratch | Building authentication correctly is extremely hard: JWT expiry, refresh token rotation, secure storage, CSRF, session fixation are each a potential breach. Use a proven auth library or service (pick the current best fit for the stack, don't freeze a product name) unless there is a documented regulatory reason not to. |
| Org isolation as afterthought | B2B SaaS without org isolation designed upfront | Org isolation is load bearing. Adding `org_id` after launch means rewriting every query, policy, and index. Design it day one: every user facing entity gets `org_id`, every query filters by it, and row level security or application layer enforcement is chosen before the first migration runs. Separate schemas or databases are only worth the operational overhead for enterprise customers with explicit data isolation requirements. |

## Mode instructions

The mode file you read is the only mode specific instruction; everything in this guide applies in every mode.

## Rules for every mode

**On output style:** follow the output style block (plain words, no em or en dash). In the spec, gloss each technical term in a short plain parenthetical so a busy reader keeps up.

**On the `## Summary` (write it first):** the spec opens with `## Summary` right after the `**Status**:` line and before `## Context`. It is the human quick read everyone sees first, technical or not: 2 to 4 short plain sentences saying what this decision is, why it was made, and what it means for building, readable in about 20 seconds, jargon glossed. Umbrella children carry no `**Status**:` line but still open with a plain `## Summary`.

**On the initial `**Status**:` line** (not always `Proposed`):
- **Feature linked spec** (a buildable scope feature links, or will link, this spec: typical FEATURE/ENHANCEMENT, or an ARCHITECTURE foundation with a scope row): `Proposed`. Its status mirrors the feature; /develop advances it to `In Progress`, then `Accepted`, as the feature ships.
- **Standalone decision spec** (ARCHITECTURE or CROSS-CUTTING with no buildable scope feature tied to it): `Proposed` at creation; ratification on the engineer's confirmation promotes it to `Accepted`.
- **Documenting already shipped work** (the documentation path ran, or the linked scope feature is already `existing`): `Accepted`, since the spec describes reality that already exists.
- Umbrella children omit the `**Status**:` line entirely (governed by the umbrella `index.md`).

**On documenting an existing decision (the documentation path):** the decision is already made, so write no analytical spec and evaluate no options from scratch. Use the engineer's stated reasoning for Context, Rationale, and Consequences, inventing no alternatives they did not mention; in `## Options considered` note briefly the alternatives they weighed, or write "Options considered were not documented at decision time." If the source file count is above zero, read the relevant existing code and document what was built. Focus on what was decided, why, what it enables, what it constrains, and what the team now lives with.

**On value sourcing (so `/develop` never has to invent a value):** for each action, endpoint, or read path, list every value it must produce, compute, or display to satisfy the acceptance criteria, and name the source of each: an input param, a DB column, derived from a named value, or decided in another spec. Fill the **Value sourcing** table in the design section. A required value whose source is none of those is an undecided input: resolve it now (ASK the engineer when only they know it, RECOMMEND otherwise), never leave it for the build. Trace each value the ACs need rather than scanning a fixed list of sources; the gaps hide in what the API table omits (a read that must show "the user's local day" names where the timezone comes from).

**On the acceptance criteria spine and build plan (any data backed feature, FEATURE / ENHANCEMENT):**
- `## Requirements` holds the engineer's confirmed, already IDed acceptance criteria (`AC-1`, `AC-2`, …) verbatim, plus the user stories. They are the contract `/develop` builds to and `/check verify` checks, so keep them as confirmed; if one is genuinely missing, add it and flag it in `## Follow-up`.
- `## Build plan` is an ordered list of build tasks derived from the confirmed surface (data model, API, config) and the acceptance criteria, each tagged with the AC(s) it satisfies (`, satisfies AC-2`); every AC traces to at least one task and every task to at least one AC. Order and slice it by what the project's build approach implies for this feature (reason about it; it is not a fixed recipe). The confirmed data model is the coherent target, and its migration lands in the plan sized to the feature: one migration for a normal feature, sliced across the slices that need it when the feature is large or the approach wants a thin thread first (Tracer Bullet), deferred under Facade, omitted for a slice touching no schema. The build realizes the target incrementally; a real model change mid build routes back through `/architect`.
- **Decision only specs record the decision, not an implementation plan.** An ARCHITECTURE (stack) decision and a CROSS-CUTTING standard write no `## Build plan` of implementation steps and no meta acceptance criteria like "spec records the stack". Their spec is the decision section (`## Proposed stack`, `## Standard definition`); the steps that execute it belong to the feature that runs it (for a stack decision, the scaffold sub task) and are derived by `/develop` at build time, so the same work is not specced twice.

**On the quality of the spec:**
- Every option has at least one Con and is described as its best advocate would; no straw man alternatives.
- Consequences include negatives; a spec with only positives has not thought hard enough.
- `## Context` describes the problem space only: no options, no hints at the decision. The chosen option's Rationale references specific forces from Context; "it is the best option" is not a rationale.
- One decision per spec, focused and scannable. Length follows the decision, not a line count: no padding, and no dropping a required design field (data model, state machine, full API table, security model, acceptance criteria) to shorten it. If the record needs several independent decisions, or will not fit cleanly in one scannable spec, split it into an umbrella spec plus child specs (the directory shape) and note the split in Follow-up.

**On sourcing and citations (gated by `REFERENCES_LEVEL`, chosen by the engineer):** the Rationale always stays at every level; only the `(basis: …)` citations and the `## References` section are gated.
- `none`: no `## References` section and no `(basis: …)` citations anywhere; every section reads as normal, just without tags and links.
- `sources`: cite bases as below using project sources and named practices only (no URLs); end the spec with a `## References` section holding *Project sources* and *Practices & standards* only (no *Links* group).
- `sources+links`: cite bases as below, plus the web verified links the Stage (c) landscape and tool discovery checks already returned; end with the full `## References` section including a web verified *Links* group.
- At `sources` or `sources+links`, cite the basis of each Decision and each weighed option inline, `(basis: …)`, in priority order: a project source (strongest, verifiable in the repo: `AGENTS.md`, an existing spec, an installed community skill, what is already in the stack, e.g. `(basis: your AGENTS.md, the repository-layer convention)`), then a named practice or standard (`(basis: idempotency keys for money operations)`), then, only at `sources+links`, a URL the Stage (c) check confirmed during the conversation. Nothing is fetched at write time, and a link never verified in that check, or any URL you would be guessing, is cited by name with no URL; the links are for a human to follow. Every `## References` entry traces to a `(basis: …)` in the body. Cite the load bearing decisions, not every sentence.

**Output rule:** write the spec to the file with your file tools rather than pasting it into the chat, then produce the report block below as your working summary; `after-subagent.md` uses its Decision and Key tradeoff lines to drive the confirmation panel.

## Report format

Lead with the decision; the mode, operation, and follow-up detail are in the spec (per `docs/conventions.md`). This block feeds the preview and the spoken summary in `after-subagent.md`. Template:

```
## /architect complete · <create | update | supersede> <mode> spec

**Decided: <one sentence>.** Key tradeoff: <one sentence>.
Spec written to <file path>.
Heads up: <premise challenged: what · N follow-up items enrolled>   (omit if neither)
```
