---
name: scaffold-prod
description: Add and verify the local production baseline for a scaffolded TypeScript app. Use after app generation or when the user asks to bring an existing supported starter up to the baseline.
metadata:
  author: Naveen Gumaste
  x: https://x.com/Z0D404
  github: https://github.com/NaveenGumaste
---

# Scaffold Production Baseline

Read [the production baseline](../references/prod-baseline.md). Inspect existing scripts, tests, env schema, startup paths, and endpoint contracts. List the gaps and paths before writing. For an existing app, scope work to the authorized gaps and preserve working tools and public contracts.

Wire the baseline through real application entry points. A shared test helper should exercise the same health or validation logic used by the app. Where build tools import server modules, keep connection creation and runtime env validation at the startup or request boundary appropriate to the framework. Use a lazy data client when a build or liveness probe can load the module before credentials or a working database are available.

If a capability was added to an existing project, limit the overlay to that capability. Keep the rest of the app's linter, test runner, scripts, and framework configuration. When the user asked for no install, report the exact install and verification commands and end there.

## Verify

1. Install once from the root with the selected manager. Check that the expected lockfile is the only one generated. Run the root `check` and `build` scripts. For workspace scripts, verify that each app actually ran.
2. With local fixtures, boot the affected app entry points. Check the home page if present, liveness independent of the database, and readiness when configured. Use a short connection timeout to check dependency failure without hanging. Check the healthy database path only if an authorized local test database is available. For authenticated and typed API routes, confirm their handler is reachable and test a representative response or safe error.
3. Stop any processes you started and record the commands, observed results, and remaining prerequisites. For runtime checks needing real services, identify the exact unverified path. A passing `check` is separate evidence from a successful build or runtime probe.

Creator: Naveen Gumaste · [X](https://x.com/Z0D404) · [GitHub](https://github.com/NaveenGumaste)
