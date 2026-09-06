# Build Approach: Skateboard

Ship the smallest complete product a real person would actually use, then grow it: a usable whole in real hands fast retires the risk of building something nobody wants. Each release is a better version of the same usable product (skateboard → bike → car), never a half built chassis. Production grade, minimal but genuinely usable and shippable at every release.

## Slicing rules
- Release 1 is the thinnest usable whole: the least that a real user would choose to use and you would actually ship, delivering real value start to finish even if tiny.
- Real in release 1: only what one real use needs to be usefully complete.
- Deferred: anything the product is genuinely useful without, structure included (teams, roles, multi tenant niceties) when it is not day one essential. Structure is cut, not just breadth, to reach usable sooner.
- Every later release grows the usable surface (a capability that makes the same product more useful) and leaves a shippable product at every step. A slice is measured by "is the product more useful now", not "is another layer connected".
- Order: foundations → smallest usable product → grow it release by release, ordered by what makes it more useful next.

## Worked example: async standup app
1. Foundations: stack + scaffold, the minimal data model the first usable version needs, design system.
2. **Release 1 (smallest usable whole):** a person signs in and posts their daily standup to one shared board, and sees everyone's posts for today. No separate teams, no roles, no templates editor, no reminders. A tiny standup tool a small group could actually use tomorrow.
3. Release 2: teams, so more than one group can use it.
4. Release 3: custom questions / templates.
5. Release 4: reminders and scheduling.
6. Release 5: history and insights.

Contrast: Tracer Bullet keeps the full real structure (teams, memberships) to prove it connects; Skateboard cuts structure to reach "usable now" and adds teams only when one shared board stops being enough.
