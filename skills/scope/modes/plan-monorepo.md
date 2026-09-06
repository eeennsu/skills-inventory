# Scope Plan Route: monorepo

Monorepo (workspaces config: `pnpm-workspace.yaml`, `turbo.json`, `nx.json`, `lerna.json`, `workspaces` in root `package.json`; or multiple manifests under `apps/*` / `packages/*`): plan per workspace, one app at a time:
- Each workspace: `docs/scope/<workspace>/` (`scope.md`, or `index.md` + epics if large). Repo wide planning (monorepo tooling, cross cutting infra such as a shared design system in `packages/ui`): `docs/scope/_root/`.
- Top level `docs/scope/index.md` maps the monorepo: one line per workspace (and `_root`) linking its scope with a status rollup (features done / total); create or update it whenever a workspace scope is added or its rollup changes.
- `/scope web <idea>` plans the `web` app; bare `/scope` on a monorepo asks which workspace(s) (or "repo wide") as a panel. Read that workspace's nested `AGENTS.md` for its stack and conventions; apps differ.
- Each feature's `Code area` points into its workspace (`apps/web/...`). Foundations are per workspace, except genuinely shared ones (monorepo tooling, a shared UI package), which live in `_root` and the apps depend on. A greenfield workspace (no code yet) follows `modes/plan-greenfield.md`, applied per workspace; an already built workspace enrolls per `modes/plan-brownfield.md`.
- A feature spanning workspaces is planned in `_root` (intent tagged by workspace) or split into coordinated per workspace features, so cross app work is visible rather than buried in one app's scope.
