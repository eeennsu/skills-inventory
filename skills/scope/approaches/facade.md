# Build Approach: Facade

Make it look and feel real first, on fake data, then wire the real system behind it: a clickable, believable interface gets feedback on the experience before any backend exists. Prototype grade on purpose: phase 1 is a validated shell, not production complete, and the scope says so plainly.

## Slicing rules
- Phase 1 is all the key screens, built and navigable on mock or placeholder data: the full set of screens, navigation, layout, and states. Breadth of interface first, even though nothing persists.
- Faked in phase 1, labeled as stubs: authentication, the database, persistence, every real read and write.
- Every later slice makes one more screen real, wiring the backend behind an interface that already exists and has been reviewed.
- Order: foundations that render UI (design system, component library, routing, mock fixtures) → all screens on mock data (the clickable prototype) → wire the backend per screen (auth, then the primary write, then the reads, then the rest). The prototype to production transition is its own flagged work.

## Worked example: async standup app
1. Foundations (UI only): design system, component library, routing, mock data fixtures.
2. **Phase 1 (clickable prototype):** every screen on mock data and navigable: sign in, team dashboard, submit standup form, team feed, history, settings. Looks real, persists nothing.
3. Phase 2: real authentication behind the existing sign in screen.
4. Phase 3: the real data model; the submit form persists.
5. Phase 4: the feed and history read real data.
6. Phase 5: reminders, roles, the rest.

Contrast: Tracer Bullet's first deliverable is one thin but fully real thread and Skateboard's is one small but fully real product; Facade's is broad and not real, the interface everywhere and the backend nowhere, wired in afterward.
