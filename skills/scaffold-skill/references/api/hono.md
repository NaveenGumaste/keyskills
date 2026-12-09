# Hono

## When to load

Use for the selected Hono backend, including API-only scaffolds and local Workers.

## Layout

Use `src/app.ts` for the app factory and `src/index.ts` for the runtime entry, in the root API or `apps/server/`. Pass runtime config and a readiness probe into the app where practical. This lets tests exercise `app.request()` without opening a port or importing the listener.

## Dependencies

Use `hono`. Add `@hono/node-server` for Node. Add runtime type packages that match the selected toolchain. Workers uses `wrangler` and generated binding types from its local config.

## Commands

- **Bun**. Follow [Hono on Bun](https://hono.dev/docs/getting-started/bun) for the fetch entry. Use `bun --watch` for development and the selected Bun build command for the server artifact.
- **Node**. Follow [Hono on Node](https://hono.dev/docs/getting-started/nodejs) using `serve` from `@hono/node-server`. Use `tsx` or a supported TypeScript execution path for development and compile or bundle a runnable Node artifact.
- **Workers**. Follow [Hono on Workers](https://hono.dev/docs/getting-started/cloudflare-workers) for the default fetch export. Add a minimal local Wrangler config, type generation, `wrangler dev`, and a Worker build check using `wrangler deploy --dry-run --outdir dist` with telemetry disabled. Confirm the dry-run flag against the installed CLI. Use local bindings and `.dev.vars.example` for local overrides. A local D1 database uses a binding and the local migration flag. Leave remote resource IDs and deployment to a separately authorized workflow.

## Wire-up

Use a single validated origin allowlist for browser CORS and align it with auth trusted origins. Wire request IDs, logs, headers, and health endpoints through the real app factory. Scope session and RPC context middleware to their handler paths so liveness bypasses session and database I/O. Keep adapter import paths and handler prefixes aligned with the installed RPC version and configured client URL. For Workers, pass `c.env` to validation and data access and avoid Bun or Node listener APIs.

## Done when

The API typechecks and builds for the selected runtime. An app-level test exercises liveness and, when selected, readiness behavior. The runtime entry also responds over HTTP on a local port.
