# ecommerce-backend Project Instructions

Vendure 3.7 (headless commerce) backend generated with `@vendure/create`. Package manager is **pnpm** (lockfile, workspace, and Dockerfile all use pnpm) — use `pnpm`, not `npm`.

## Commands

- Start everything (server + worker + dashboard): `pnpm run dev`
- Start individually: `pnpm run dev:server` / `dev:worker` / `dev:dashboard`
- Build: `pnpm run build`
- Scaffold plugins, entities, services, API extensions, job queues: `pnpm exec vendure add`
- Generate a DB migration: `pnpm exec vendure migrate`
- Production run: `pnpm run start:server` / `start:worker` (`node ./dist/index.js` / `node ./dist/index-worker.js`)

## Environment & Local DB

- `.env` is loaded via `import 'dotenv/config'` in `src/vendure-config.ts`. `.env` is **not** in `.gitignore` — never commit it.
- Dev credentials from `.env`: `superadmin` / `superadmin`.
- Local Postgres: `docker compose up postgres_db`. The compose file maps host port **6543** to 5432, so set `DB_PORT=6543` in `.env` when using it (default is `5432`).

## Architecture

- Custom backend code lives in `src/plugins` (currently empty).
- Runtime config is `src/vendure-config.ts`. Entrypoints: `src/index.ts` (runs `runMigrations()` then boots the API) and `src/index-worker.ts` (runs job queues).
- Job queues (DefaultJobQueuePlugin) are processed by the worker process; API and worker are separate processes in production.
- `synchronize: false` — any new entity or `customFields` change requires `pnpm exec vendure migrate`; migrations live in `src/migrations/` and auto-run on server boot.
- API routes: `/admin-api`, `/shop-api`; GraphiQL enabled in dev.
- Email plugin is in dev mode: test emails write to `static/email/test-emails`; email URL vars assume a storefront at `http://localhost:8080`.
- Dashboard extensions live in `src/plugins/**/dashboard/*`; generated GraphQL types land in `src/gql/` (excluded from the main tsconfig, aliased as `@/gql`).

## Vendure Conventions

- Prefer implementing custom functionality as a Vendure plugin.
- Read env vars in `vendure-config.ts` and pass into plugins via `Plugin.init()` options.
- Create job queues in `onModuleInit()` or `onApplicationBootstrap()`, then reuse the queue when adding jobs.
- Pass `RequestContext` to Vendure services and `TransactionalConnection` methods when available.

## Quality Checks

- `pnpm run build` compiles TS and builds the dashboard. There are no lint config or test suites in this repo — build is the verification step.
