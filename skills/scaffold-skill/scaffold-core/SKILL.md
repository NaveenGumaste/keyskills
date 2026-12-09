---
name: scaffold-core
description: Set up or complete the root TypeScript workspace and record the selected stack. Use after scaffold planning for a new project, after generation when Better-T-Stack owns the project tree.
metadata:
  author: Naveen Gumaste
  x: https://x.com/Z0D404
  github: https://github.com/NaveenGumaste
---

# Scaffold Core

Use the confirmed plan and [stack record](../references/stack-schema.md). Show the paths you will create or update before writing them. Inspect the target again if it has changed since planning.

- `bts-json` generated the project. Preserve `bts.jsonc`, generated workspace layout, scripts, and manifests. Record the actual stack and fill only root-level gaps. Preserve task runners already generated and verify every workspace dependency resolves with the selected manager.
- `hand-write` or `official-cli` uses the planned root. Create `package.json` with a valid package name, `private: true`, and `packageManager` set to the selected installed version. Use a root app for a single app unless the plan names a workspace. For a split app, use `apps/*` and `packages/*`, declared in the Bun root manifest or in `pnpm-workspace.yaml`. Shared config can live in `packages/config` and be extended by the app configs. An official generator that requires an empty directory runs in an empty staging location, using the confirmed package name.

Create or patch TypeScript config with `strict` and `noUncheckedIndexedAccess`. Preserve framework-generated settings for module resolution, JSX, route types, and build output. In a workspace, have each app typecheck from its own directory so generated and app-local types resolve correctly.

Write `stack.jsonc`. Merge missing ignore entries for env files, dependencies, and actual build or test output. Keep example env files trackable. Include a short README matching the planned app layout. Leave application source and dependency installation to later phases.

Creator: Naveen Gumaste · [X](https://x.com/Z0D404) · [GitHub](https://github.com/NaveenGumaste)
