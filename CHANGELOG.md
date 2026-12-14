# Changelog

## 0.1.0-alpha.2

- Requires `@ghuri/cli` 0.1.0-alpha.10, whose template has Smart Placement, minify and source maps. `npm create ghuri`
  reuses npx's cached copy while this package's version is unchanged, old CLI included, so `create-ghuri` is now released
  with every CLI release.

## 0.1.0-alpha.1

- "Add a GraphQL API?" prompt and `--graphql` / `--no-graphql` (default no): runs `startProject({ graphql: true })` from `@ghuri/cli`, adding `@ghuri/graphql`, `src/schema.ts` and `/graphql/`.
- `engines.node` is `>=22.12`: the projects it creates use Hono 5, which needs Node.js 22.12+.

## 0.1.0-alpha.0

- `npm create ghuri@latest [name]`: prompts (project name, database D1 / Postgres / SQLite, package manager,
  install, git) with `@clack/prompts`, then runs `@ghuri/cli`'s `startProject()` and prints next steps.
- Non-interactive flags: `--db`, `--pm`, `--install` / `--no-install`, `--git` / `--no-git`, `--yes`.
- Programmatic `createGhuri(argv, options)`.
