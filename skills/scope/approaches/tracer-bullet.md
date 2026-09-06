# Build Approach: Tracer Bullet

Prove the whole pipe works before building any part of it fully: one real, working path through every layer (auth, DB, API, UI, deploy) retires the risk that the layers do not connect. Production grade, minimal: everything built is real and shippable, just narrow.

## Slicing rules
- Slice 1 is the thinnest real thread through the core user loop that touches every layer and works. It is the walking skeleton; no separate throwaway skeleton is planned, they merge.
- Real from slice 1: authentication, the database and its migration, the core write and read path, a usable UI for exactly that path. Nothing is faked or stubbed; breadth is cut, structure is kept.
- Every later slice thickens one segment of the running thread, still end to end. A slice is not a whole capability built; it is one more strand added to a thread that already runs. No layer is built out across all features before the loop runs once.
- Deferred, as later strands: breadth such as invitations, editable templates, reminders, history, search, admin, insights.
- Order: foundations (stack, data model, design system) → the one core loop slice (= skeleton) → thicken one segment at a time, each shipped end to end. Most slices lean on the foundation specs, so few need their own.

## Worked example: async standup app
1. Foundations: stack + scaffold, core data model (orgs, teams, memberships, templates, entries), design system.
2. **Slice 1 (core loop, = skeleton):** sign in (real auth) → create a team → submit today's standup on a default template → see it in the team feed. Real DB, real auth, real UI. No invites, no custom templates, no reminders, no history yet.
3. Slice 2: invite teammates to a team.
4. Slice 3: editable custom templates.
5. Slice 4: reminders / scheduling.
6. Slice 5: standup history and per person view.
7. Slice 6: insights.

Contrast: Journey finishes the whole submission experience before touching teams; Tracer Bullet runs a thin version of the entire loop first, then thickens every segment.
