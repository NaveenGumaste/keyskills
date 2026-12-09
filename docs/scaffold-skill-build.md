# Build spec: `scaffold-skill`

This file is the instruction set for an agent that will **author** the Keyskills suite `scaffold-skill`. Do not implement application code here. Do not invent a sixth CLI. Write portable Agent Skills that match this repo.

Audience: a coding agent implementing `skills/scaffold-skill/**`.

Outcome: a suite a user can install with `npx skills add NaveenGumaste/keyskills --skill scaffold-skill` and then say "create a production fullstack app" or "scaffold a Next + Hono + Postgres project".

Contents:

- [1. What this suite is](#1-what-this-suite-is)
- [2. Research](#2-research-read-this-before-writing-any-skillmd)
- [3. Product decisions (locked)](#3-product-decisions-locked)
- [4. Supported matrix (v1)](#4-supported-matrix-v1--single-source-of-truth)
- [5. Token-optimized split](#5-token-optimized-split-mandatory)
- [6. House style](#6-house-style-copy-from-siblings-do-not-invent-a-new-voice)
- [7. Implementation order](#7-implementation-order-for-the-authoring-agent)
- [8. `stack.jsonc`](#8-stackjsonc-minimal)
- [9. Trigger map](#9-trigger-map-router-table-to-copy)
- [10. Description copy](#10-description-copy-draft-for-the-parent-edit-for-1024-char-cap)
- [11. Success criteria](#11-success-criteria)
- [12. v2](#12-v2-out-of-scope-for-the-first-pr)

---

## 1. What this suite is

A **plan-then-write project scaffolder** for professional TypeScript apps. It is the Keyskills analogue of [Better-T-Stack](https://www.better-t-stack.dev/): the user describes a stack, the agent resolves a **full explicit config**, shows a plan, then writes a repo that typechecks, tests, and builds.

It is **not** a clone of Better-T-Stack's CLI, templates, or MCP. Better-T-Stack already ships those. This suite's job is:

1. Resolve a valid stack without dumping a 100k-token option matrix into context.
2. Generate (or drive a generator for) a workspace that is **production-shaped**, not a toy starter.
3. Stop at the app. Git, CI, Docker, SEO, and visual design already live in sibling Keyskills.

### One-line product

Better-T-Stack = combinatorial TypeScript scaffolder with **minimal templates**.
`scaffold-skill` = opinionated **production baseline** on a **narrow supported matrix**, with Better-T-Stack used as an optional generator when the chosen stack is expressible there.

---

## 2. Research (read this before writing any SKILL.md)

Sources used when this spec was written (2026-09-20). Re-fetch if the implementing agent needs current enum values; do **not** paste those pages into SKILL.md.

| Source | URL | Why it matters |
| --- | --- | --- |
| Site / philosophy | https://www.better-t-stack.dev/ | "Roll your own stack", **minimal templates, zero bloat**, latest deps |
| Full docs dump | https://www.better-t-stack.dev/llms-full.txt | ~140k chars. Proof that stuffing the matrix into one skill is a token failure |
| Agent workflows | https://www.better-t-stack.dev/docs/cli/agent-workflows.mdx | JSON-first: `create-json`, `add-json`, `schema`, MCP, `--dry-run` |
| Options | https://www.better-t-stack.dev/docs/cli/options.mdx | Enums for frontend/backend/runtime/db/orm/api/auth/addons/deploy |
| Compatibility | https://www.better-t-stack.dev/docs/cli/compatibility.mdx | The real product: invalid combos fail before files are written |
| Project structure | https://www.better-t-stack.dev/docs/project-structure.mdx | `apps/*` + `packages/*`, `bts.jsonc`, `packages/config` always |
| CLI | https://www.better-t-stack.dev/docs/cli.mdx | `create`, `add`, `create-json`, `mcp` |
| Their plugin skills | https://github.com/AmanVarshney01/create-better-t-stack/tree/main/plugin/skills | `scaffold-project` + `add-to-project` — thin wrappers around MCP |
| Agent Skills spec | https://agentskills.io/specification | Progressive disclosure: metadata → SKILL.md → references |

### 2.1 What Better-T-Stack actually is

A CLI (`create-better-t-stack`) that scaffolds an **end-to-end type-safe TypeScript monorepo**. Surfaces:

- Interactive prompts, flag mode, `--yes` defaults
- JSON: `create-json` / `add-json`
- Runtime schemas: `schema --name createInput|addonOptions|…`
- Local stdio MCP: `bts_plan_project` then `bts_create_project` (full explicit config; `install: false` for MCP timeouts)
- Web builder: https://www.better-t-stack.dev/new
- Persistence: `bts.jsonc` at repo root so `add` can detect the project later

Default-ish stack from their docs: TanStack Router + Hono + SQLite + Drizzle + Better Auth + Turborepo + Bun.

### 2.2 Their option matrix (do not copy wholesale into SKILL.md)

Keep this table only in `references/compat.md` and even then **only the v1 subset in §4**. Full BTS enums, for context:

- **frontend:** tanstack-router, react-router, tanstack-start, next, nuxt, svelte, solid, astro, native-bare, native-uniwind, native-unistyles, none
- **backend:** hono, express, fastify, elysia, convex, self, none
- **runtime:** bun, node, workers, none
- **database / orm:** sqlite|postgres|mysql|mongodb × drizzle|prisma|mongoose (with hard bans: no mongo+drizzle, no db without orm)
- **api:** trpc, orpc, none (tRPC is React/native only; Vue/Svelte/Solid/Astro → oRPC)
- **auth:** better-auth, clerk, none
- **payments:** polar, none (Polar requires Better Auth)
- **addons:** pwa, tauri, electrobun, starlight, fumadocs, biome, lefthook, husky, turborepo, nx, vite-plus, ultracite, oxlint, mcp, opentui, wxt, skills, evlog, axiom
- **dbSetup / deploy:** turso, neon, d1, docker, cloudflare, vercel, …

Compatibility highlights the implementing agent must respect even on the **narrow** matrix:

- One web frontend. Optional one native. Never two webs.
- `backend none` forces auth/db/orm/api/runtime/examples to none.
- `backend convex` owns data+API; do not also pick postgres/drizzle/trpc.
- `runtime workers` → backend must be `hono`; no mongodb; no docker db.
- `backend self` = API routes inside `apps/web` (no `apps/server`). Tauri/Electrobun incompatible with self.
- Task runners turborepo / nx / vite-plus are mutually exclusive.

### 2.3 What their own agent skills do (and the token lesson)

Their plugin skills are ~80–120 lines each. They **do not contain templates**. They say:

1. Resolve intent; do not invent extra surfaces.
2. `bts_get_schema` / `bts_get_stack_guidance`.
3. Build a **full explicit** config (`"none"` / `[]` instead of omitting).
4. **Plan** (`bts_plan_project`) — dry run, show the user.
5. **Create** (`bts_create_project`, `install: false`).
6. Report install/dev commands.

That is the correct agent pattern. The compatibility engine and file templates live in the CLI, not in markdown.

Their philosophy is also the gap: **minimal templates, zero bloat**. They do not, as first-class options, emit a production test suite, CI, health checks, error envelopes, or security headers. Addons cover biome/husky/evlog/axiom/deploy, but the generated app is a starter.

### 2.4 What Keyskills already owns (do not duplicate)

| Suite | Owns | Scaffold must |
| --- | --- | --- |
| `git-skill` | init, ignore, remote, commits, PRs | May write a **minimal** `.gitignore` so the tree is safe; do not `git init` / `gh repo create` unless the user asked and then **load git-init** |
| `devops-skill` | inspect → env → ci → docker → terraform → observe → deploy | Emit scripts a later inspect can see (`lint`, `typecheck`, `test`, `build`). Do not write GitHub Actions, Dockerfiles, Terraform, Prometheus |
| `seo-setup` | meta, sitemap, JSON-LD, llms.txt | Do not add SEO |
| `design-skill` | anti-slop UI | Scaffold uses stock shadcn/neutral chrome. Do not "design the landing page" |
| `codebase-cleanup` | dead code, deps, secrets, a11y | Out of scope for a greenfield |

Router files in this repo are the house pattern: **do not implement from the parent SKILL.md**. Inspect/plan first. Action List before mutation. Conservative defaults. Creator footer.

### 2.5 Agent Skills spec constraints (token budget)

From https://agentskills.io/specification:

1. Frontmatter `name` + `description` (~100 tokens) loaded for **every** installed skill.
2. Full `SKILL.md` loaded only when triggered. Keep each body **under 500 lines**; target **< 5k tokens**.
3. `references/` and `scripts/` load **on demand**. One level of reference from a SKILL.md; no nested reference chains.
4. `name` matches the folder. kebab-case. `description` must include **what** and **when** (trigger phrases).

This repo's parent routers are ~40–80 lines. Implementers (`devops-inspect`, `git-init`) are ~80–120 lines. Match that. Fat content goes in `references/<slice>.md`.

---

## 3. Product decisions (locked)

### 3.1 Do not reimplement Better-T-Stack

Re-encoding their combinatorial engine as markdown will rot the week the CLI ships a new enum. Two skills in their plugin already wrap the MCP. Keyskills wrapping the same MCP with no extra value is a worse clone.

### 3.2 Generator waterfall (plan names exactly one)

When writing files, prefer a maintained generator over hand-rolled `package.json`. The plan sets `generator` to one of `bts-json` | `official-cli` | `hand-write`. Never mix them in one run.

1. **`bts-json`** if the resolved stack is BTS-expressible **and** `npx` works. Always dry-run first. Always `--disable-analytics`. Always `install: false` on the BTS invocation (dependency install is a later, single step). BTS requires an **empty target directory** — do not pre-write `package.json` or `apps/`.
2. Else **`official-cli`** for a single-app tree (e.g. `create-next-app`) only when the plan is not a monorepo and BTS cannot run.
3. Else **`hand-write`** from `references/`.

If BTS ran, keep `bts.jsonc`. Always write `stack.jsonc` (fields in §8) so `scaffold-add` works even when BTS was not the generator.

**Order depends on the generator.** `bts-json` writes the tree; core must not run first. Hand-write and official-cli need a workspace root first. See §5.3.

### 3.3 Production means a baseline, not a platform

`scaffold-prod` always adds the items below. Anything heavier is a sibling suite or an explicit user ask.

**Always (v1 production baseline)**

- TypeScript `strict` + `noUncheckedIndexedAccess`
- One package manager; `packageManager` field in root `package.json`
- Workspace (`apps/*`, `packages/*`) when there is more than one app
- Env: `.env.example` + a schema that fails **runtime boot** on missing required vars (T3 env / zod / varlock — pick one per recipe, document in the reference). `lint` / `typecheck` / `test` must **not** require a live database or cloud credentials. Tests load `.env.test` or inline fixtures (`DATABASE_URL=postgres://user:pass@127.0.0.1:5432/test` is fine as a dummy string if nothing connects).
- Scripts: `dev`, `build`, `lint`, `typecheck`, `test`, and a root `check` that runs lint + typecheck + test (not `dev`, not a real server boot)
- Biome **or** oxlint+oxfmt (one linter; default Biome). No ESLint+Prettier pair on a greenfield
- Vitest with at least one passing smoke test per app
- Shared error shape for APIs (`{ error: { code, message } }`); Next/Start error boundary if there is a web app
- `GET /health` (and `/ready` if a database is selected) on any server
- Request-id + structured logs on the server (pino or the stack's logger). No Axiom/Prometheus here
- Security defaults that cost nothing: no secrets in git, `X-Content-Type-Options`, CORS allowlist from env (not `*`) when there is a separate API origin
- README: what was chosen, how to `install` / `dev` / `check`, which env vars exist

**Never in this suite**

- GitHub Actions, Docker, Terraform, Kubernetes, Helm
- Hosted DB provisioning (`neon create`, Atlas, `wrangler d1`) unless the user explicitly opted in; default `dbSetup: none` + `.env.example`
- Payments, Clerk, Polar, Convex, native/Expo, Nuxt/Svelte/Solid/Astro, Tauri, PWA (v2+)
- Example todo/AI demo apps unless the user asked. Default: empty feature surface (health + home route)
- Overwriting a non-empty directory without **Needs your OK**

### 3.4 Language / runtime

v1 is **TypeScript only**. Bun default, Node allowed. Cloudflare Workers only if the user named Workers **and** backend is Hono.

### 3.5 Default stack (when the user says "just scaffold a production app" and names nothing)

Confirm this in the Action List; do not surprise them with native/Convex/Clerk.

Default is a **single Next app** (`apps/web` or a root Next app), not a Hono split, not a native app.

```text
frontend:        next
backend:         self          # API routes inside the Next app; no apps/server
runtime:         bun
database:        postgres      # schema + drizzle files only; no hosted DB
orm:             drizzle
api:             none          # Next route handlers; orpc/trpc only if they asked
auth:            better-auth
payments:        none
addons:          biome
examples:        []
dbSetup:         none          # .env.example only
webDeploy:       none          # devops-deploy later
serverDeploy:    none
packageManager:  bun
git:             false         # git-init if they asked
install:         end           # one install after prod overlay, never during generate
generator:       bts-json      # if npx works and stack is expressible; else hand-write
```

`install: end` means: generators run with `install: false`; after `scaffold-prod` writes files, run the package manager once.

If they named a stack ("Hono + TanStack + SQLite"), honor it and fill only the unspecified fields from this default (separate API → `backend: hono`, `api: orpc` unless they said tRPC). A separate Hono app makes a monorepo (`apps/web` + `apps/server`).

---

## 4. Supported matrix (v1) — single source of truth

Put this table in **exactly one shipped file**: `skills/scaffold-skill/references/compat.md`. Other skill files point at it. Do not restate it in every `SKILL.md`. This build spec is allowed to show it once so the authoring agent can copy it.

| Axis | Allowed v1 | Default |
| --- | --- | --- |
| frontend | `next`, `tanstack-start`, `tanstack-router`, `none` | `next` |
| backend | `self`, `hono`, `none` | `self` |
| runtime | `bun`, `node`, `workers` | `bun` (workers only with `backend=hono`; notes live in `api/hono.md`, no extra file) |
| database | `postgres`, `sqlite`, `none` | `postgres` |
| orm | `drizzle`, `none` | `drizzle` if db else `none` |
| api | `none`, `orpc`, `trpc` | `none` on `self`; `orpc` on `hono` |
| auth | `better-auth`, `none` | `better-auth` if backend ≠ none |
| pm | `bun`, `pnpm` | `bun` |

Hard bans (also only in `compat.md`):

- `workers` ⇒ `backend=hono`, `database` ∈ {`sqlite`,`none`}, no docker
- `database` and `orm` both none or both set; no db without drizzle
- `trpc` only with React web (`next` / `tanstack-*`)
- `backend=none` ⇒ auth/db/orm/api/runtime none
- `backend=self` ⇒ no `apps/server`; api may still be `orpc`/`trpc` inside web
- One frontend. `frontend=none` is API-only (`backend=hono`)

Anything outside this table: say it is v2, offer the closest v1 combo, **do not freelance Nuxt/Prisma/Clerk**.

---

## 5. Token-optimized split (mandatory)

Do **not** ship one SKILL.md. A single file that contains Next + Start + Vite + Hono + Drizzle + Better Auth + production overlay will exceed the 5k-token body budget and will load recipes the current request does not need.

### 5.1 Tree

```
skills/scaffold-skill/
  SKILL.md                          # router only
  scaffold-plan/SKILL.md            # interview + compat + Action List; STOP
  scaffold-core/SKILL.md            # workspace, tsconfig, scripts, stack.jsonc
  scaffold-apps/SKILL.md            # web/server/packages via generator or references
  scaffold-prod/SKILL.md            # tests, env, health, errors, logs, security
  scaffold-add/SKILL.md             # extend an existing scaffolded/BTS repo
  references/
    compat.md                       # §4 matrix + bans
    defaults.md                     # default stack + fill rules
    stack-schema.md                 # stack.jsonc fields
    bts-bridge.md                   # create-json payload mapping, flags, telemetry off
    prod-baseline.md                # exact files/scripts the prod overlay must leave
    web/next.md
    web/tanstack-start.md
    web/tanstack-router.md
    api/hono.md
    api/self.md
    data/drizzle-postgres.md
    data/drizzle-sqlite.md
    auth/better-auth.md
```

Install name is the parent: `scaffold-skill`. Nested `SKILL.md` files install with it (same as devops/git/seo). Register them in `skill.sh` the same way.

### 5.2 Why this split (and not another)

| Skill | Loaded when | Job | Token role |
| --- | --- | --- | --- |
| Router | every "scaffold / create app" | Order + trigger map. **Zero implementation** | ~80 lines |
| plan | always first | Resolve config, validate, Action List, stop | ~120 lines |
| core | after plan; after apps when `bts-json` | Root workspace, or `stack.jsonc` only if BTS already wrote the tree | ~100 lines |
| apps | after plan (`bts-json`) or after core (hand-write) | Only the chosen surfaces; **loads 1–3 reference files** | ~100 lines + refs |
| prod | after apps and core | Production overlay; independent of which frontend | ~120 lines + `prod-baseline.md` |
| add | existing repo + "add auth/db/…" | Same as BTS `add`, against `stack.jsonc` / `bts.jsonc` | ~100 lines |

Rejected splits:

- **One skill per framework** (`scaffold-next`, `scaffold-hono`, …) — combinatorial explosion; core/prod would duplicate.
- **One giant skill + no references** — loads Drizzle recipes during a frontend-only scaffold.
- **Thin BTS wrap only** — no production baseline; duplicates their plugin.
- **Fold prod into apps** — prod rules are the differentiator and must stay one home.

`references/web/*.md` etc. are **not** skills. They are loaded by `scaffold-apps` after the plan names the stack. Do not give them frontmatter `name:` that would show up as installable skills.

### 5.3 Mandatory order (copy into the router)

```text
1. scaffold-plan     always. Stop after Action List until the user has seen the stack.

2. Generator branch (plan.generator):

   bts-json:
     a. scaffold-apps     first. Target dir must be empty. BTS writes the tree.
     b. scaffold-core     only stack.jsonc + gaps BTS omitted (do not rewrite
                          package.json / apps / packages that BTS created).
     c. scaffold-prod     overlay.

   hand-write | official-cli:
     a. scaffold-core     workspace root (package.json, tsconfig, stack.jsonc).
     b. scaffold-apps     app sources from references or create-next-app.
     c. scaffold-prod     overlay.

3. One install (`bun install` / `pnpm install`) after prod, if the plan said install:end.

4. scaffold-add      only for an existing stack.jsonc / bts.jsonc project.
                     Skip core/apps on that path.

After this suite finishes, tell the user which sibling suites apply
(git-init, devops-inspect, design-skill, seo-setup). Do not load them
unless they asked.
```

Named slices: "just add Drizzle" → plan (to confirm) then **add** only. "make this production-ready" on an existing app → plan then **prod** only. Never skip plan.

BTS into a directory that `scaffold-core` already filled will fail or overwrite. That is why `bts-json` must not run core first.

### 5.4 What each SKILL.md must contain

Follow existing files (`skills/devops-skill/SKILL.md`, `skills/git-skill/git-init/SKILL.md`).

**Every file**

```yaml
---
name: <folder-name>
description: <what it does>. Use when <trigger phrases>.
metadata:
  author: Naveen Gumaste
  x: https://x.com/Z0D404
  github: https://github.com/NaveenGumaste
---
```

Parent `description` must mention: scaffold, create app, bootstrap, new project, fullstack, monorepo, Next, Hono, TanStack, Drizzle, Better Auth, production starter. Slash-style: "Use when the user runs /scaffold-skill or says create a production app".

Footer on every SKILL.md:

```
Creator: Naveen Gumaste · [X](https://x.com/Z0D404) · [GitHub](https://github.com/NaveenGumaste)
```

**Router** (`skills/scaffold-skill/SKILL.md`)

- "This file is the router. Do not implement from here."
- Mandatory order
- Trigger table (plan / core / apps / prod / add)
- Direct relative paths
- "Git, DevOps, SEO, design, cleanup are other suites."
- Do **not** paste the compat matrix

**scaffold-plan**

- Read-only. No files, no `npx create-*`.
- Inspect cwd: empty vs existing app vs `stack.jsonc`/`bts.jsonc`.
- Load `references/compat.md` + `references/defaults.md`.
- Fill a full explicit config (every field set; use `"none"` / `[]`).
- If a named choice is invalid, explain the ban and offer the closest legal combo. Ask **once** if frontend vs API-only vs fullstack is actually ambiguous.
- Action List **in the user-visible reply**, then stop:

```
Findings:
- <cwd empty? existing stack.jsonc/bts.jsonc? node/bun present?>
Reading this as: <kind> (<frontend>/<backend>/<db>)
Stack config:
- frontend: …
- backend: …
- … (every field)
Generator: <bts-json | official-cli | hand-write>
Will trigger:
- scaffold-core — …
- scaffold-apps — …
- scaffold-prod — …
Will not trigger:
- scaffold-add — new project
Needs your OK:
- <non-empty dir / overwrite / workers / hosted db / git init>
Will not touch:
- sibling suites, secrets, cloud provisioning
```

**scaffold-core**

- Action List first.
- **`bts-json` already ran:** write `stack.jsonc` only. Add missing `.gitignore` lines (`.env`, `node_modules`, build dirs) without deleting BTS rules. Do not replace `package.json`, `apps/`, or `packages/`.
- **Empty dir / hand-write / official-cli:** write root `package.json`, `tsconfig` (strict), workspace config (`pnpm-workspace.yaml` or bun workspaces) if more than one app, `packages/config` if monorepo, `stack.jsonc`, README stub, `.gitignore` (deps, `.env`, build; keep `.env.example`).
- Do not write app source. Do not install.

**scaffold-apps**

- Read **only** the reference files for chosen frontend/backend/db/auth. Workers: the workers subsection of `api/hono.md`.
- If generator is `bts-json`: follow `references/bts-bridge.md` (dry-run → create-json → `install: false`). Target must be empty.
- If `official-cli`: run that CLI into the directory core prepared; do not also hand-write overlapping files.
- If `hand-write`: follow the reference file's file list. No extra packages.
- Shared UI for React web: `packages/ui` + shadcn **only if** the recipe says so. Do not run design-skill.

**scaffold-prod**

- Load `references/prod-baseline.md`.
- Additive. If BTS already wrote biome, do not add ESLint.
- Must leave `bun run check` (or pnpm) green on the smoke path.
- **Needs your OK:** anything that calls a paid cloud API, hosted DB create, or overwrites an existing test runner.

**scaffold-add**

- Requires `stack.jsonc` or `bts.jsonc`. If missing, say so; do not invent a stack.
- Plan the delta (e.g. add drizzle). Compatibility from `compat.md`.
- Prefer BTS `add-json` when `bts.jsonc` exists; else hand-write from the same references.
- Re-run prod overlay only for the new surface (e.g. new package gets a smoke test).

### 5.5 Reference file rules

Each `references/*.md` is a **recipe**, not a lecture.

Required sections, in order:

1. **When to load** (one line)
2. **Layout** (file tree actually written)
3. **Dependencies** (exact package names; "latest stable", do not pin yanked versions in markdown)
4. **Commands** (generator CLI or files to write)
5. **Wire-up** (env keys, imports from other packages)
6. **Done when** (commands that must pass)

No history, no marketing, no "you might also consider Prisma". One home per fact: Drizzle postgres connection string lives in `data/drizzle-postgres.md`, not also in `auth/better-auth.md` (auth reference says "requires db package; see drizzle-*").

`bts-bridge.md` must include:

```bash
npx create-better-t-stack@latest create-json --disable-analytics --input '<json>'
```

with `install: false`, `git: false`, `dryRun: true` first, `dbSetup: "none"`, `webDeploy: "none"`, `serverDeploy: "none"`, `addons` including `biome` unless the plan said oxlint. Map v1 fields to BTS enums. Document that MCP `bts_*` tools are optional; Keyskills must work with **CLI-only** agents (this repo's users are not guaranteed to have the BTS plugin).

### 5.6 Line budgets (fail the PR if exceeded)

| File | Max lines |
| --- | --- |
| Router SKILL.md | 90 |
| Each sub-skill SKILL.md | 150 |
| Each reference | 200 |
| `compat.md` | 120 |

If a recipe cannot fit, split by surface (`data/drizzle-postgres.md` vs putting SQL in `scaffold-apps`). Do not add a sixth sub-skill without updating this spec.

---

## 6. House style (copy from siblings, do not invent a new voice)

Read these before writing, and match them:

- `skills/devops-skill/SKILL.md` — router shape
- `skills/devops-skill/devops-inspect/SKILL.md` — Action List + stop
- `skills/git-skill/git-init/SKILL.md` — Needs your OK, inspect, verify, Done when
- `README.md` Contributing — `name` matches folder; description says what + when

Rules:

- Inspect first. Additive. Conservative defaults.
- Action List in the **user-visible** reply before mutating.
- "scaffold this" is not approval to overwrite, provision Neon, or `git init` public.
- Match the repo's runner (Bun: no second lockfile).
- No-op sentences out. No "remember to always be careful" padding.
- One home per fact (skill-design-principles).
- Do not mention these build notes, Better-T-Stack research, or token budgets **inside** the shipped SKILL.md files except a single sentence in `bts-bridge.md` explaining why the CLI is invoked.

---

## 7. Implementation order for the authoring agent

Do this in commits that match conventional style (`feat:`, `docs:`). One concern per PR if splitting.

### Phase A — skeleton (no recipes yet)

1. Create the tree in §5.1 with stub SKILL.md files that have valid frontmatter and `description` trigger phrases.
2. Fill `references/compat.md`, `defaults.md`, `stack-schema.md` (plan cannot ship pointing at empty files).
3. Write the **router** fully.
4. Write **scaffold-plan** fully, including the Action List, pointing at those references.
5. Wire `skill.sh`: add `scaffold_paths=...` and a `scaffold-skill|scaffold)` case plus nested names, like git/seo/devops. Update the header comment and the `Usage` list — they currently say **five** skills.
6. Update `README.md` Skills table with one row for `scaffold-skill`. Change "The CLI lists five skills" (Install section) to six.
7. Confirm `npx skills add . --list` shows **six** suite names (the original five plus this).

### Phase B — generate path

8. Write `references/bts-bridge.md`.
9. Write `scaffold-core` and `scaffold-apps` SKILL.md (still thin).
10. Write v1 recipes in this order (highest default-path first):
    1. `web/next.md` + `api/self.md`
    2. `data/drizzle-postgres.md` + `auth/better-auth.md`
    3. `api/hono.md` + `web/tanstack-router.md`
    4. `web/tanstack-start.md`
    5. `data/drizzle-sqlite.md`
11. Write `scaffold-prod` + `prod-baseline.md`.
12. Write `scaffold-add`.

### Phase C — smoke (mandatory before claiming done)

Throwaway dirs only. Never scaffold inside this skills repo.

| # | Prompt to a fresh agent with the suite installed | Pass |
| --- | --- | --- |
| 1 | "scaffold a production app" in an empty dir | Plan shown first; default stack; after OK, `bun run check` passes |
| 2 | "create a Hono API with SQLite, no frontend" | `apps/web` absent; health route; drizzle sqlite |
| 3 | "Next + Hono + Postgres + Better Auth" | monorepo; two apps; prod overlay; no GitHub Actions |
| 4 | Non-empty dir without OK | no overwrite |
| 5 | Existing `bts.jsonc` + "add biome" | `scaffold-add` only; plan first |
| 6 | "add Docker / add CI" during scaffold | refused here; points at devops-skill |
| 7 | Discovery | `npx skills add . --list` lists `scaffold-skill`; installing it copies every nested SKILL.md |

If BTS CLI is unavailable in the environment, smoke 1 and 3 must still pass via hand-write recipes. Document that in the PR.

### Phase D — do not do

- Do not add MCP server code to this repo.
- Do not vendor Better-T-Stack templates.
- Do not expand v1 to Clerk/Prisma/native "while you're here".
- Do not implement git/devops/seo/design inside this suite.
- Do not put the full BTS compatibility page into any SKILL.md.

---

## 8. `stack.jsonc` (minimal)

Written by `scaffold-core`. Required by `scaffold-add`.

```jsonc
{
  "version": "1",
  "frontend": "next",
  "backend": "self",
  "runtime": "bun",
  "database": "postgres",
  "orm": "drizzle",
  "api": "none",
  "auth": "better-auth",
  "packageManager": "bun",
  "generator": "bts-json"
}
```

`generator` is `"bts-json"`, `"official-cli"`, or `"hand-write"`. Do not invent a `$schema` URL; none is hosted yet. Keep this field list stable. If `bts.jsonc` also exists, `scaffold-add` prefers BTS `add-json` for addons BTS owns (biome, etc.) and hand-writes only what BTS will not (Vitest, `/health`, env schema) via prod.

---

## 9. Trigger map (router table to copy)

Paste this into `skills/scaffold-skill/SKILL.md`. The links are relative to **that folder**, not to `docs/`.

| Skill | Read | Trigger | Skip |
| --- | --- | --- | --- |
| [scaffold-plan](scaffold-plan/SKILL.md) | always | any new-app / scaffold / "production starter" request | — |
| [scaffold-core](scaffold-core/SKILL.md) | after plan (and after apps when generator is `bts-json`) | new project needs `stack.jsonc` / root workspace | they only want a feature on an existing stack |
| [scaffold-apps](scaffold-apps/SKILL.md) | after plan; before core when `bts-json`, after core otherwise | frontend or backend ≠ none | empty workspace (`none`/`none`) |
| [scaffold-prod](scaffold-prod/SKILL.md) | after apps (and core) | new project, or "make this production-ready" | they asked only for a feature add |
| [scaffold-add](scaffold-add/SKILL.md) | after plan | existing `stack.jsonc`/`bts.jsonc` + add auth/db/addon | greenfield |

Plan's trigger map wins if this table disagrees.

---

## 10. Description copy (draft for the parent; edit for 1024-char cap)

```yaml
description: Scaffold a production TypeScript app or monorepo (Next, TanStack Start/Router, Hono, Drizzle, Better Auth) with a strict baseline: env schema, tests, lint, health, typed errors. Plan the stack, then write files. Use when the user says scaffold, create app, bootstrap, new fullstack project, production starter, or /scaffold-skill. Not for CI/Docker/SEO/design (other Keyskills). Not a Better-T-Stack wrapper; may call that CLI as a generator.
```

Sub-skill descriptions must be distinct so agents pick the slice:

- plan: "Resolve and validate a stack config… Use when starting a scaffold or before creating a new app."
- core: "Write the workspace root… Use after scaffold-plan on a new project."
- apps: "Generate apps/web and apps/server… Use after scaffold-core."
- prod: "Add Vitest, env schema, health, lint, structured errors… Use after scaffold-apps or when making an existing starter production-ready."
- add: "Add auth, database, or API to an existing stack.jsonc/bts.jsonc project. Use when the user wants to extend a scaffolded app."

---

## 11. Success criteria

The suite is done when:

1. Parent + five children exist, each with valid frontmatter, `name` = folder, creator footer.
2. No SKILL.md exceeds its line budget. Compat lives in one reference.
3. A default scaffold produces a repo where `bun install && bun run check` succeeds without cloud credentials and without a running Postgres. `check` is lint + typecheck + test only.
4. Action List always precedes writes. Non-empty overwrite is gated.
5. No GitHub Actions / Dockerfile / SEO tags / git commit unless a sibling skill was explicitly loaded.
6. `skill.sh` and README list the suite. `npx skills add . --list` includes it.
7. An existing Better-T-Stack project can be detected (`bts.jsonc`) and `scaffold-add` / `scaffold-prod` can run without destroying `bts.jsonc`.

---

## 12. v2 (out of scope for the first PR)

Prisma, Mongo, Clerk, Polar, Convex, Expo/native, Nuxt/Svelte/Solid/Astro, Workers-first default, Playwright e2e, hosted DB auto-provision, payments, PWA/Tauri. If a user asks during v1, the plan skill offers the closest v1 stack or tells them it is unsupported — it does not improvise a second matrix.
