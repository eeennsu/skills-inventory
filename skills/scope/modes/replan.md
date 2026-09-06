# Scope Mode: replan

## Replan (the living rhythm, run after a feature or phase ships)

Reconciles the scope with reality in place and queues the next slice; coarse and surgical (reconcile cells, append rows, no rewrite, no new file).

1. Read the whole scope again (single file, or `index.md` + epics; the workspace's in a monorepo) and the code and specs for what just shipped. Open with a short where things stand readout: git branch and ahead/behind the remote, feature counts by status, and each `in-progress` feature's resume point, so a bare `/scope` doubles as "where was I, what is safe to pick up".
2. Reconcile what shipped: mark completed features `done` from code or spec evidence, not by stamping; tick nothing unconfirmed; leave rows `/develop` and `/sync` already advanced. A feature whose governing spec is `Assumed` keeps its `assumed decision (spec NNNN)` note, is listed in the readout and the report as "built, awaiting ratification (spec NNNN)" pointing to `/architect <feature>`, and takes its status from what actually shipped (the note does not block `done`).
3. Enroll needs surfaced during the build: read shipped features' spec `## Consequences` and `## Follow-up` sections; a follow-up (e.g. "add rate limiting") with no scope row yet becomes a new `planned` row with intent, tier, and `Needs spec?`.
4. Reorder: sequence `Order` again and adjust `Phasing` for work not yet built, foundations first; work dropped from scope becomes `dropped`. Code or specs with no scope row are drift: enroll them (finished as `existing`/`done`, unfinished as `in-progress`) and note them as "drift enrolled". If the risk profile has clearly shifted (payments or auth added), recommend the `**Workflow:**` default again via the Workflow tier panel in `modes/plan.md`; otherwise leave it.
5. Queue the next slice: the lowest `Order` `planned` rows, each `Needs spec: yes` (`/architect` next) or `no` (`/develop`).
6. Report via the completion block (mode: replan): marked done, enrolled from spec follow-up items, reordered or dropped, next step.
