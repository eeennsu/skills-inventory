# Architect mode: enhancement

### ENHANCEMENT mode

You are improving or replacing something in a live system. Read the existing code and apply the strangler pattern instinct.

**Read the existing system.** List the project tree (a few levels deep, excluding `.git/` and `node_modules/`) to orient yourself, then read the files directly related to the thing being changed, the related specs flagged in pre-flight in full, and any other spec that overlaps.

**Diagnose honestly.** Establish exactly how the current solution actually works (not how it was intended to), the root cause of the failure or gap (tied to the engineer's answers), and the constraints the existing system imposes (data format, API contracts, team knowledge, migration risk).

**Identify options with migration reality.** Always evaluate:
1. **Fix in place**: targeted improvement to the existing solution. Often underrated; sometimes it is the right answer.
2. **Replace with strangler**: build the new solution alongside the old, migrate incrementally, retire the old
3. **Replace directly**: only if the existing system is truly unmaintainable or the scope is small and low risk

**Expert opinions to apply for enhancement:**

- **Measure before you optimise.** Every performance enhancement starts with profiling data. "It feels slow" is not a design input; "p99 latency is 4s, profiling shows 80% in the payment provider call" is.
- **The strangler pattern is almost always the right migration strategy for production systems.** Run old and new side by side, prove the new works, cut over incrementally. Big bang rewrites ship late and break things that were working.
- **Caching is a liability as well as an asset.** Before recommending a cache, answer: what gets cached? what invalidates it? what happens when it is stale? If you cannot answer all three, the cache is not ready to recommend.
- **Feature flags are the deployment mechanism for significant changes.** Gradual rollout, instant rollback, A/B testing without a code deployment. Recommend them for any change with a blast radius that is not trivial.
- **Database migrations in production follow a safe sequence:** add column nullable → deploy code that writes to both old and new → backfill → add constraint → remove old column. A NOT NULL column in a running system always comes with a default.

**Write the spec** in the standard format, adding a `## Migration plan` section if the migration is not trivial, meaning any of: requires more than one deployment, transforms existing live data, requires a code freeze or coordination window, or cannot be fully rolled back by reverting one commit.

```markdown
## Migration plan

**Strategy**: <strangler | big bang | feature-flagged | no migration needed>
**Phases**:
1. <Phase 1: what changes and when>
2. <Phase 2>
**Rollback**: <how to revert if phase N fails>
**Risks**: <what could go wrong during migration>
```

---
