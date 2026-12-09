# Drizzle with SQLite

## When to load

Use for a selected SQLite database with Drizzle.

## Layout

Keep the schema, runtime client, migrations, and Drizzle Kit config together in the app or `packages/db/`. Store local SQLite database files and journals in an ignored path.

## Dependencies

`drizzle-orm` and `drizzle-kit` as a dev dependency. Match the [Drizzle SQLite driver](https://orm.drizzle.team/docs/get-started/sqlite-new) to the runtime. Use the generated project's supported local driver, `@libsql/client` for a portable Bun/Node local `file:` URL, `drizzle-orm/bun-sqlite` for Bun's native driver, or `drizzle-orm/d1` on Workers. Install only external packages needed by that driver.

## Commands

Expose `drizzle-kit generate` for schema-to-migration generation. Expose `drizzle-kit migrate` with driver-appropriate credentials for local file DBs. For D1, apply generated SQL through the configured [local D1 migration workflow](https://developers.cloudflare.com/d1/reference/migrations/) with the local flag and matching migration directory. Hosted setup is outside this recipe.

## Wire-up

For a file DB, document the exact env key, a relative local URL or path accepted by the driver, and which working directory resolves it. Ensure the migration and app processes open the same file. For D1, pass the typed binding to the Drizzle client per the Worker runtime. Readiness should detect an inaccessible store or missing required schema if opening an empty file would otherwise look healthy.

## Done when

A disposable local DB can be initialized and queried, schema migrations can be generated from the tracked config, and lint, typecheck, and tests can run with fixtures independent of the developer's database.
