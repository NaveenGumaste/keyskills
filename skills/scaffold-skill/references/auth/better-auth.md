# Better Auth

## When to load

Use when Better Auth and a supported Drizzle database were selected.

## Layout

Keep server auth configuration near the backend or in `packages/auth/`. Put any web client in the web app. Keep schema and migrations in the selected database package.

## Dependencies

Use `better-auth` and the [Drizzle adapter](https://better-auth.com/docs/adapters/drizzle) expected by the installed version, such as `@better-auth/drizzle-adapter` where distributed separately. Preserve a working generated import and matching peer dependencies.

## Commands

Read the [framework integration and schema setup](https://better-auth.com/docs/installation) for the installed version. Generate the Better Auth table definitions for the selected adapter, then run Drizzle's migration generation. Keep schema generation independent of a live database. If auth becomes a lazy factory, update any generated `auth:generate` command that expects a named auth export. Give it a CLI-only config if the selected CLI requires one. Document local migration separately from auth scaffolding.

## Wire-up

Use `BETTER_AUTH_SECRET`, `BETTER_AUTH_URL`, and explicit trusted origins where needed. Keep the secret server-side with no committed default. Use local test values where appropriate. Mount the handler at the configured path (commonly `/api/auth/*`) with the methods the integration requires. For split origins, align the client's base URL, CORS credentials, cookie settings, and trusted origins. Supply the real Drizzle schema to the auth adapter. Prefer a minimal enabled login flow when requested, and keep sample users and external providers out of the baseline.

## Done when

Schema generation works, the actual route responds to a representative request, and invalid config fails without exposing secrets. Verify a session round trip when a disposable migrated database is available. Report which auth checks ran.
