# Drizzle with Postgres

## When to load

Use for a selected Postgres database with Drizzle on Bun or Node.

## Layout

Put the client, schema, and Drizzle Kit config in the single app or in `packages/db/` when shared. Keep schema and migration paths relative to the directory from which the migration scripts run.

## Dependencies

`drizzle-orm`, `drizzle-kit` as a dev dependency, and one [supported Postgres driver](https://orm.drizzle.team/docs/get-started-postgresql). Prefer the existing generated driver if it supports the target runtime. For handwritten setups, `pg` with `@types/pg` is usable from Node and Bun or use `postgres` with its own types.

## Commands

From the database package, expose `drizzle-kit generate` and `drizzle-kit migrate`. Generate migration files from the actual schema. Design config loading so `generate` can work with a local fixture URL or without DB credentials where the installed version permits it. Accept a real connection only for explicit migrations and app runtime.

## Wire-up

Document `DATABASE_URL` with a local placeholder. Validate it server-side. Create and reuse the driver or pool only at runtime. Configure a short connection and query timeout for readiness. If Better Auth is used, register its generated schema alongside the app schema and pass the same schema to the adapter.

## Done when

The migration files match the schema, local verification does not need a Postgres process, and an authorized database can be migrated with the documented command. A missing local database yields the documented readiness failure.
