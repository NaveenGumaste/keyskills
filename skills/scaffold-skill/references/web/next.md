# Next.js

## When to load

Use for a selected Next.js frontend.

## Layout

Use `app/` or `src/app/` in the root app or under `apps/web/`. Keep the starter's `next.config.*`, framework types, and workspace manifest. Supply a root layout, home page, and `error.tsx` boundary.

## Dependencies

`next`, `react`, `react-dom`, `typescript`, `@types/node`, `@types/react`, and `@types/react-dom` in the web app or the existing workspace catalog.

## Commands

For the official CLI path, verify [create-next-app flags](https://nextjs.org/docs/app/api-reference/cli/create-next-app). For example, an empty App Router starter with Bun and Biome can use the following command where the selected version supports these flags. Replace the version and project name and run it from the empty target's parent.

```bash
npx -y create-next-app@<version> example-app --ts --app --src-dir --empty --biome --no-tailwind --no-react-compiler --no-cache-components --use-bun --skip-install --disable-git --no-agent-feedback --yes
```

For hand-written apps, use the installed Next version's App Router conventions. Add dev, build, and local start scripts. If route types need generation before `tsc --noEmit`, use the version's supported type generation command.

When Bun is the requested Next runtime, use `bun --bun next dev`, `bun --bun next build`, and `bun --bun next start` where supported and verify the local process. Choosing Bun as the package manager alone can still run Next's Node shebang. [Bun and Next.js guide](https://bun.com/guides/ecosystem/nextjs)

## Wire-up

Use [the self route recipe](../api/self.md) when the backend is `self`. In a split workspace, read the API origin via a public variable only when browser code calls the API. Keep server keys and credentials in server-only modules. Avoid remote font fetching during build. In a page that needs a session, await the framework's request boundary, such as `headers()`, before instantiating the auth service. JavaScript evaluates the receiver of a method call before its arguments, so awaiting headers inside an eagerly initialized auth call can still run the service during prerender. Remove demo navigation only when its dependent imports and pages are accounted for.

If the starter uses Varlock's Next integration, keep its generated schema and codegen. For required values supplied only at server boot, such as `DATABASE_URL` and `BETTER_AUTH_SECRET`, use the installed integration's `@dynamic=boot` support where appropriate. Confirm that the clean build defers those values and that `start` still rejects missing config. Also check `next typegen` separately if your `typecheck` depends on it. [Varlock Next.js integration](https://varlock.dev/integrations/nextjs/)

## Done when

The web app typechecks and builds, `/` renders locally, and the error boundary is registered. For `self`, verify the scaffolded routes through Next's real HTTP entry point.
