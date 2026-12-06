# TanStack Start

## When to load

Use for a selected TanStack Start frontend with SSR.

## Layout

In the web app keep `vite.config.ts`, `src/router.tsx`, `src/routes/__root.tsx`, and `src/routes/index.tsx`. Let the framework plugin generate its route tree. Follow the chosen version's starter layout if it differs.

## Dependencies

`@tanstack/react-start`, `@tanstack/react-router`, `react`, `react-dom`, `vite`, `typescript`, `@vitejs/plugin-react`, and matching React type packages. Include the server build adapter required by the selected framework version and local target.

## Commands

Use the [official setup guide](https://tanstack.com/start/latest/docs/framework/react/build-from-scratch) for plugin order, router factory, generated types, and server output. Configure a Vite dev and production build script. Run a framework-supported route-generation command or the build step before a cold typecheck if generated route types are otherwise absent. Avoid replacing generated route trees with hand-maintained ones.

## Wire-up

Add a route-level error component. For `self`, use TanStack Start's server routes from [the self route recipe](../api/self.md). Keep browser bundles independent of server-only imports. In a split setup, verify that the browser and any SSR requests use their respective documented API origins.

## Done when

The route tree resolves from a clean checkout, the web app typechecks and builds, and `/` renders locally. For `self`, probe the selected server routes through the framework's HTTP server.
