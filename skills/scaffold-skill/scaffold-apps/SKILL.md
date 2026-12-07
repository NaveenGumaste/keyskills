---
name: scaffold-apps
description: Generate the approved TypeScript app surfaces and wire the chosen framework, API, data, and authentication packages. Use after scaffold planning and in the generator order defined by scaffold-skill.
metadata:
  author: Naveen Gumaste
  x: https://x.com/Z0D404
  github: https://github.com/NaveenGumaste
---

# Scaffold Apps

Show the selected generator, destination, and app paths before generating. Create only the selected surfaces. Read the recipe for each selected surface and check its linked official docs against the versions you choose. Pass the resolved stack runtime to the Next.js recipe for command selection even when the backend is `none`. A generator-specific runtime value does not replace the resolved stack runtime.

| Surface | Recipes |
| --- | --- |
| Web | [Next.js](../references/web/next.md), [TanStack Start](../references/web/tanstack-start.md), or [TanStack Router](../references/web/tanstack-router.md) |
| Backend | [Hono](../references/api/hono.md) or [self-hosted framework routes](../references/api/self.md) |
| Database | [Postgres](../references/data/drizzle-postgres.md) or [SQLite](../references/data/drizzle-sqlite.md) |
| Auth | [Better Auth](../references/auth/better-auth.md) |

## Generator paths

- **`bts-json`**. Read [Better-T-Stack CLI integration](../references/bts-bridge.md). Validate a dry run and inspect its resolved config before applying it. Use the generated layout, then use the recipes to verify connections and fill gaps.
- **`official-cli`**. Confirm supported flags with the official CLI. Generate into an empty target or staging directory, skipping dependency installation and Git. For staging, inspect the generated paths and merge only planned files into the workspace. Preserve the core workspace configuration and resolve manifest conflicts by key. Fill requested surfaces the starter did not supply using the selected recipes.
- **`hand-write`**. Use the selected recipes and current official setup guides. For a split app, declare workspace dependencies explicitly and keep browser entry points independent of server-only imports. Keep runnable entry points for every app. A single app can keep API, data, and auth modules inside its own source tree.

Use a minimal home page for web and the health endpoints in the baseline for APIs. When oRPC or tRPC is selected, attach one small procedure through the real framework adapter. Export a client-safe contract or router type if a separate frontend consumes it. Read [oRPC adapters](https://orpc.dev/docs/adapters) or [tRPC server adapters](https://trpc.io/docs/server/adapters) for the selected transport. Remove unused starter examples and any imports or scripts that depended on them.

Check that route files point to real handlers, each dependency belongs to the consumer that imports it, and request-time modules own server secrets. Leave package installation, checks, and the final run to the production phase.

Creator: Naveen Gumaste · [X](https://x.com/Z0D404) · [GitHub](https://github.com/NaveenGumaste)
