---
name: scaffold-skill
description: Plan and scaffold a TypeScript web app, API, or monorepo with Next.js, TanStack, Hono, Drizzle, or Better Auth. Use for new project, create app, bootstrap, fullstack scaffold, or production starter requests, and for extending an existing scaffold or Better-T-Stack project.
metadata:
  author: Naveen Gumaste
  x: https://x.com/Z0D404
  github: https://github.com/NaveenGumaste
---

# Scaffold

Start with [scaffold-plan](scaffold-plan/SKILL.md). This file routes the work. The plan resolves the target, stack, generator, and verification before any project writes.

| Request | Order after planning |
| --- | --- |
| New app via `bts-json` | [Apps](scaffold-apps/SKILL.md) → [Core](scaffold-core/SKILL.md) → [Production baseline](scaffold-prod/SKILL.md) |
| New app via `official-cli` or `hand-write` | [Core](scaffold-core/SKILL.md) → [Apps](scaffold-apps/SKILL.md) → [Production baseline](scaffold-prod/SKILL.md) |
| Add a supported capability to an existing scaffold | [Add](scaffold-add/SKILL.md) |
| Bring an existing app up to the baseline | [Production baseline](scaffold-prod/SKILL.md) for the requested gaps |

Show the Action List and stop at the plan boundary until the user confirms the resolved stack. If the user has already approved that exact plan, proceed. Present the concrete file changes before each implementation phase. Pause again only when a change requires new authorization or a material stack decision.

Run the selected package manager once after all planned writes, then run the baseline checks. A no-install request ends with the exact commands and clearly marked unrun checks.

Keep application scaffolding local. Git publication, deployment, CI, Docker, Terraform, SEO, and visual redesign belong to other workflows. Route those requests only when the user asks for them.

Creator: Naveen Gumaste · [X](https://x.com/Z0D404) · [GitHub](https://github.com/NaveenGumaste)
