# TanStack Router

## When to load

Use for a client-rendered TanStack Router app, with either Hono or no backend.

## Layout

Use Vite's `index.html`, `vite.config.ts`, a React entry in `src/main.tsx`, and file routes `src/routes/__root.tsx` and `src/routes/index.tsx`. Route generation owns `src/routeTree.gen.ts`.

## Dependencies

`@tanstack/react-router`, `react`, `react-dom`, `vite`, `@vitejs/plugin-react`, `@tanstack/router-plugin`, `typescript`, and corresponding React type packages. Use `@tanstack/router-cli` only if the project needs explicit route generation outside Vite.

## Commands

Follow the [Vite integration docs](https://tanstack.com/router/latest/docs/framework/react/installation/with-vite). Set `dev` and `build` to the Vite entry points. Ensure a clean checkout can typecheck by tracking the generated route tree according to the project convention or generating it before `tsc`.

## Wire-up

Render `RouterProvider` with the generated route tree and add a route error component. For Hono, document `VITE_API_URL` when used and pair it with the API's allowed origin. Anything in `VITE_` env is public.

## Done when

The app typechecks and builds, direct loading of `/` on the local server renders the home page, and a requested browser/API call reaches the real Hono handler.
