# Better-T-Stack CLI integration

Use the [JSON CLI](https://www.better-t-stack.dev/docs/cli/agent-workflows) as a generator when it can express the approved local stack. Use the same resolved CLI version for schema discovery, dry-run, and creation.

```bash
npx -y create-better-t-stack@latest --version
npx -y create-better-t-stack@<version> schema --name createInput
npx -y create-better-t-stack@<version> schema --name addInput
```

## Create

Run from the target's parent. Pass `--json` a single serialized argument. The following is an example for a POSIX shell. Replace the version and project name with the resolved values.

```bash
npx -y create-better-t-stack@<version> create-json --json '{
  "projectName": "example-app",
  "template": "none",
  "frontend": ["next"],
  "backend": "self",
  "runtime": "none",
  "database": "postgres",
  "orm": "drizzle",
  "api": "none",
  "auth": "better-auth",
  "payments": "none",
  "addons": ["biome"],
  "examples": [],
  "dbSetup": "none",
  "webDeploy": "none",
  "serverDeploy": "none",
  "packageManager": "bun",
  "git": false,
  "install": false,
  "directoryConflict": "error",
  "disableAnalytics": true,
  "dryRun": true
}'
```

In PowerShell 7, call the Node entry point directly if the `npx.cmd` shim loses JSON quotes. Store the serialized payload in a temporary file outside the target and substitute its absolute path below. Use the same package version as the dry run.

```powershell
$shim = npm.cmd exec --yes --package=create-better-t-stack@<version> -- where.exe create-better-t-stack | Select-Object -First 1
$package = Join-Path (Split-Path (Split-Path $shim -Parent) -Parent) 'create-better-t-stack'
$manifest = Get-Content -LiteralPath (Join-Path $package 'package.json') -Raw | ConvertFrom-Json
$cli = Join-Path $package $manifest.bin.'create-better-t-stack'
$payload = Get-Content -LiteralPath '<absolute-payload-path>' -Raw
node.exe $cli create-json --json $payload
```

- Map `frontend` to a one-item array, including `["none"]` for an API-only scaffold. Map a Hono runtime directly. Map `self` or no backend to generator `runtime: none` where the schema requires it. `self` still uses the framework runtime selected in the plan. Database, ORM, API, auth, and manager map to the same schema keys.
- Keep telemetry off via `disableAnalytics: true` for JSON commands. The regular create command has a `--disable-analytics` flag. Use `BTS_TELEMETRY_DISABLED=1` for a process-scoped equivalent when needed.
- Match the planned linter. If the selected addon is absent, leave the addon list empty and wire the chosen tool in the baseline. Confirm that Bun or pnpm catalogs and workspace packages remain coherent.
- Inspect the dry-run result for the resolved path, stack, and side effects. Only run with `dryRun: false` after the user confirms the plan and the target is still empty or absent. If the CLI requires deployment or provisioning to express a local-runtime request, switch to the approved local recipe. For example, use the Hono Workers recipe when the CLI requires `serverDeploy: cloudflare`.
- Honor generation failures without switching generators over a partially written tree. Inspect first and propose a clean destination or report recovery details. Preserve `bts.jsonc` when creation succeeds.
- Some versions generate app `.env` files with local values or generated secrets. Inspect key names only. Confirm ignore rules, create sanitized example files from the schemas, and keep generated secrets out of logs and documentation. Review generated postinstall hooks and app boot scripts for code generation or automatic setup before running them.

## Add

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:2b1cfe6922d26217c53b1839bf2e9a521ac80fd9c2467887cddd85611f391ae9 -->

Use `add-json` for an addon supported by `addInput`, such as Biome, if the project has `bts.jsonc` and its existing tooling permits that change. Pass `projectDir`, the requested `addons`, the existing `packageManager`, `install: false`, `disableAnalytics: true`, and `dryRun: true`. Verify the planned files and addon settings. Before applying with `dryRun: false`, record the exact value of any existing root `package.json` `scripts.check`. The Biome dry run does not show script changes. If that script exists, verify with the pinned CLI version in a disposable copy that it is preserved, use the manual extension path to preserve it, or obtain explicit approval for its replacement before applying. After applying, reread the root manifest and verify that `scripts.check` matches the original value or the approved replacement. Restore the original value if an unapproved change occurs and verify it again. The add command handles addons and workspace packages. If the schema lacks the requested stack field, use the manual extension path.

<!-- /coderabbit-ai-generated:v1 -->
