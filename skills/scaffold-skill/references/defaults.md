# Defaults

For a generic production starter, propose a single Next.js web app with route handlers, Postgres via Drizzle, and Better Auth. Use Bun as runtime/tooling and package manager. `api: none` means plain framework route handlers are sufficient. Use the [stack record](stack-schema.md) fields plus the launch choices below in the Action List.

| Plan choice | Default |
| --- | --- |
| Frontend, backend, runtime | `next`, `self`, `bun` |
| Database, ORM, auth | `postgres`, `drizzle`, `better-auth` |
| Typed API | `none` on `self`, `orpc` on Hono |
| Package manager, linter | `bun`, `biome` |
| Examples | `[]` |
| Payments, DB setup, web deploy, server deploy | `none` |
| Git | `false` |
| Install | `end`, after the overlay, or `skip` when requested |

Fill omitted choices according to the shape the user named. API-only sets `frontend: none` and selects Hono. An explicit SPA frontend with no backend named defaults to frontend-only, unless server features are requested. A web frontend and a named Hono backend select a split workspace. Omitted ORM follows the DB choice. With no DB, default auth to `none`. Workers needs an explicit request. If Workers is selected without a database requirement, default to no database and no auth.

Choose the generator according to the planning rules. If the default manager is unavailable and the other supported manager is available, make the substitution visible. If the user chose a manager, retain that choice and report any tooling prerequisite. Runtime and package manager are independent.
