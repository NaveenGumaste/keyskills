# Production baseline

Apply this checklist to new apps. In an existing app, target only the selected gaps. Inspect framework and generator output first so the checks exercise the code that will actually run.

| Deliverable | Expected result |
| --- | --- |
| TypeScript | `strict` and `noUncheckedIndexedAccess` in every app's effective config. Preserve generated types and declaration paths. |
| Environment | `.env.example` in each relevant app or documented root location, plus server-side validation with Zod or the starter's existing validator. Frontend builds import only public config. |
| Scripts | Root `dev`, `build`, `lint`, `typecheck`, `test`, and `check`. `check` runs lint, typecheck, and test in sequence and propagates failure. In a workspace, use existing filters or explicit app scripts. |
| Lint | Biome by default, or oxlint and oxfmt when selected. `lint` and `check` leave source files untouched. Framework type generation may write to its normal output paths. If the generator created a mutating `check`, preserve its useful formatting command under a name such as `format:write`. Keep existing app-specific tooling when applying a narrow overlay. |
| Tests | Vitest for a greenfield app, with a meaningful smoke test per app. Use existing runners for compatible overlay work. Test a public rendering boundary, HTTP handler, or env parser using fixtures without cloud credentials. |
| HTTP | For a selected backend, add `GET /health` and, when a DB is selected, `GET /ready`. Use `{ "error": { "code": "…", "message": "…" } }` for scaffold-owned HTTP errors. Preserve RPC and auth protocol responses. |
| Logging | Request IDs and structured logging. Include method, sanitized path, status, and duration. Preserve framework loggers or use structured JSON on stdout. Keep cookies, auth data, raw env values, and sensitive query parameters out of logs. |
| Headers | `X-Content-Type-Options: nosniff`. A split browser/API project uses an explicit allowed-origins env setting. Validate the origin before credentialed CORS responses. |
| Web failure UI | Add the selected framework's error boundary with a brief recovery message. Keep the initial home page small. |
| README | Record selected stack, app paths, prerequisites, exact install/dev/check/build commands, env keys, and a separate migration step when applicable. |

## Environment and service boundaries

- Parse required runtime values in the real startup path for standalone servers. For frameworks that import routes during builds, use a runtime-only entry point or request-time validation. Keep liveness available while external dependencies are down. Public build variables may use documented local defaults or fixtures.
- Use one canonical name per variable across the example file, schema, scripts, and source. Preserve generated schema/codegen when it works. Run the env codegen and typecheck in a clean env to catch validators that also run during type generation. Start tests with inline fixtures or a test-only env file. Avoid reading the user's live secrets in a test.
- `GET /health` returns `200` if the service is running and performs no database work. `GET /ready` runs a bounded lightweight query and returns `200` on success or `503` with a generic error when the DB is unavailable. Avoid leaking the connection string or propagating the driver's exception to the response.
- Inspect starter demo pages or auth session lookups for build-time I/O. Move it to request time when needed. Keep installs, lint, typecheck, tests, and builds independent of live database connections and cloud credentials. Document fixtures needed by the framework's build tooling.
- Check generated code with the same linter as hand-written code. Remove unused demo surfaces or fix violations in the retained files. Keep the checks enabled.
- Include generated schema and migration files in the project and document a separate local migration command. Run migrations only against an authorized target. `db:generate` and project verification need no production access.

## Verification targets

Check a named frontend home page, a live API response, failed readiness when a DB is unreachable, and successful readiness when a local test database is available. Verify missing required configuration produces the intended error without dumping values. Tests should fail when those behaviors regress. Cleanly stop the processes started for these probes.
