# Framework API routes

## When to load

Use for a Next.js or TanStack Start app with `backend: self`.

## Layout

- **Next.js**. Place `route.ts` under each `app/health/`, `app/ready/`, or API segment, respecting `src/app/` when in use.
- **TanStack Start**. Add file routes under `src/routes/` for the same paths and let the framework regenerate the route tree.

## Dependencies

Use the selected framework's HTTP primitives. Add the chosen auth or RPC package only when the plan calls for it.

## Commands

For Next.js, use [Route Handlers](https://nextjs.org/docs/app/getting-started/route-handlers) and export the selected HTTP methods. For TanStack Start, use [server routes](https://tanstack.com/start/latest/docs/framework/react/guide/server-routes). Use the web app's dev and build commands.

## Wire-up

Separate pure response logic from route registration when that makes it testable. Keep readiness and auth request-time and use the database driver's supported server runtime. Expose `/health` and optional `/ready` at the actual requested paths. Mount Better Auth at its configured base path and pass the framework `Request` to the selected RPC adapter with the same prefix clients use. Use framework headers or shared server code for `nosniff`.

## Done when

The app builds without live credentials or database I/O. A local HTTP probe reaches liveness and any selected readiness, auth, and RPC routes.
