# Supported stacks

| Axis | Supported values |
| --- | --- |
| Frontend | `next`, `tanstack-start`, `tanstack-router`, `none` |
| Backend | `self`, `hono`, `none` |
| Runtime | `bun`, `node`, `workers`, `none` for frontend-only |
| Database | `postgres`, `sqlite`, `none` |
| ORM | `drizzle`, `none` |
| Typed API | `orpc`, `trpc`, `none` |
| Authentication | `better-auth`, `none` |
| Package manager | `bun`, `pnpm` |
| Greenfield linter | `biome` or `oxlint` with `oxfmt` |

- Select one web frontend at most. `frontend: none` requires Hono. A separate web app and Hono API use a workspace.
- `self` requires Next.js or TanStack Start. The framework serves web pages and API in the same project. A standalone TanStack Router SPA needs either Hono or `backend: none`.
- `backend: none` sets database, ORM, API, and auth to `none`. Preserve any explicitly selected runtime supported by the frontend (such as `bun` for Next.js); use `none` when no runtime is selected.
- `workers` requires Hono and permits SQLite or no database. Target a local Worker and local D1 when selected. Cloud deployment and resource creation need their own authorization.
- Database and ORM are either both present or both `none`. The Better Auth recipe requires a supported database and Drizzle. Offer `auth: none` or a supported DB if asked for Better Auth with no database.
- tRPC is supported here when a React web frontend is selected. For an API-only project use plain Hono or oRPC.
- Explain unsupported choices and ask before substituting a stack. Native, payments, alternate auth or ORM products, and other frameworks fall outside this skill's recipes.

This matrix describes the skill's supported paths. Validate generator-specific constraints in the generator's own plan.
