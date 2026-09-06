# Build Approach: Journey

Deliver one complete user journey, fully, before starting the next: the experience and the funnel are the product, so one path finished to a real, polished standard retires the risk of a shallow, half polished experience across the board. Production grade, one path deep at a time; each shipped phase is a fully finished experience.

## Slicing rules
- Each phase is one complete user journey: every step of that path, all its states (edge, empty, error, confirmation), and the polish a real user would expect. A phase is done when the whole path works end to end, not just its happy path.
- Real and complete in phase 1: every step and state of the primary journey.
- Deferred entirely: all other journeys, as whole later phases, not thinned versions sprinkled in early. The next phase starts only when the current journey is genuinely complete.
- A slice is "one whole experience finished", not "one layer connected" or "one screen wired". Depth first per journey, not breadth first thin.
- Order: foundations → the primary journey built completely → the next journey built completely → and so on, journeys ordered by user and business value (usually the core recurring action first).

## Worked example: async standup app
1. Foundations: stack + scaffold, the data model the first journey needs, design system.
2. **Phase 1 (the daily submit journey, complete):** land / get reminded → open today's standup → fill it on the active template → submit → confirmation → edit before cutoff → see it in the feed. All states: already submitted, missed yesterday, empty template, network error. Fully polished before anything else.
3. Phase 2 (the team setup journey, complete): create a team → invite members → accept invite → set the template → manage roles, all steps and states.
4. Phase 3 (the review and insights journey, complete): browse history → filter by person/date → view trends → export.

Contrast: Tracer Bullet builds a thin version of the whole loop first and thickens it; Journey finishes the entire submission journey (edges and polish included) before the team setup journey exists at all.
