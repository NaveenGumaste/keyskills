<p align="center">
  <a href="https://keyskills.ngxlabs.tech/">
    <img src="assets/banner.png" alt="Keyskills Banner" width="100%" />
  </a>
</p>

# Keyskills

Portable [Agent Skills](https://agentskills.io/) for coding agents: SEO, design, Git, cleanup, DevOps, testing, security, and TypeScript scaffolding.

🌐 **Website:** [keyskills.ngxlabs.tech](https://keyskills.ngxlabs.tech/)

[![Website](https://img.shields.io/badge/website-keyskills.ngxlabs.tech-blue)](https://keyskills.ngxlabs.tech/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![skills.sh](https://skills.sh/b/NaveenGumaste/keyskills)](https://skills.sh/NaveenGumaste/keyskills)

<a href="https://www.producthunt.com/products/keyskills-skills-for-ai-agents?embed=true&amp;utm_source=badge-featured&amp;utm_medium=badge&amp;utm_campaign=badge-keyskills-skills-for-ai-agents-2" target="_blank" rel="noopener noreferrer"><img alt="KeySkills - Skills for AI Agents - Portable skills for AI agents | Product Hunt" width="250" height="54" src="https://api.producthunt.com/widgets/embed-image/v1/featured.svg?post_id=1247730&amp;theme=light&amp;t=1789277433760"></a>

## Install

```bash
npx skills add NaveenGumaste/keyskills
```

Same command works with `bunx`, `pnpm dlx`, and `yarn dlx`.

The CLI lists eight skills and asks which ones to install, which agents to target, and project vs global. Picking a skill installs that suite.

### Non-interactive

```bash
npx skills add NaveenGumaste/keyskills --list
npx skills add NaveenGumaste/keyskills --skill seo-setup -y
npx skills add NaveenGumaste/keyskills --skill scaffold-skill -y
npx skills add NaveenGumaste/keyskills --skill seo-setup --skill design-skill -a claude-code -a cursor -y
npx skills add NaveenGumaste/keyskills --all -y
```

## Skills

| Install name | When to pick it |
| --- | --- |
| [`seo-setup`](skills/seo-setup/SKILL.md) | Metadata, sitemap, robots, JSON-LD, OG, AEO/AI-search, `llms.txt`. Additive; lists changes first. |
| [`design-skill`](skills/design-skill/SKILL.md) | Frontend UI that should not look like default AI slop. Landing pages, portfolios, redesigns. |
| [`git-skill`](skills/git-skill/SKILL.md) | Commits, branches, ignores, PR hygiene. Lint+build then atomic commits+push; PR from/to, assignee, labels. |
| [`codebase-cleanup`](skills/codebase-cleanup/SKILL.md) | Dead code, unused deps, lint. Asks delete / archive / keep; default keep. |
| [`devops-skill`](skills/devops-skill/SKILL.md) | CI/CD, Docker, env, deploy, Terraform, monitoring. Inspects the repo first; adds only what that architecture needs. |
| [`test-skill`](skills/test-skill/SKILL.md) | Detect the framework, fetch its current testing docs, add the matching harness, write behavior tests, and run them. |
| [`scaffold-skill`](skills/scaffold-skill/SKILL.md) | Plan and scaffold a TypeScript web app, API, or monorepo with an environment schema, health checks, and a local verification command. |
| [`security-audit`](skills/security-audit/SKILL.md) | Deep security audit or pen-test: reconnaissance, coverage-led hunting, independently verified findings, machine-readable report. Vendored from Cloudflare. |

After install, ask the agent in plain language (`add SEO`, `commit and push`, `clean this repo`, `add DevOps`, `test this`, `scaffold a Hono API with SQLite`). Name the skill if it does not pick it up.

`scaffold-skill` covers supported Next.js and TanStack web apps, Hono APIs, and split workspaces. Name the framework, database, and auth choices you want. The skill shows any defaults in its plan before creating files.

`design-skill` is derived from [taste-skill](https://github.com/Leonxlnx/taste-skill).

`security-audit` is [Cloudflare's security-audit-skill](https://github.com/cloudflare/security-audit-skill) (MIT), vendored unmodified. Keep it in sync with upstream instead of restructuring it.

## Contributing

Fork, branch off `main` (`feat/`, `fix/`, `docs/`), and open a PR against `main`. Keep one concern per PR. Match conventional commits (`feat:`, `fix:`, `docs:`).

A skill lives at `skills/<name>/SKILL.md`. `name` in the YAML frontmatter must match the folder. `description` must say what it does and when to use it. Follow the [Agent Skills spec](https://agentskills.io/specification) and the shape of the existing files (inspect first, conservative defaults).

## Checking

This repo is skill documents, not an app. There is no test suite. Before a PR:

```bash
npx skills add . --list
```

That must show all eight skills. Then install the changed skill from the working tree and run it once on a throwaway project:

```bash
npx skills add . --skill <name> -a <your-agent> -y
```

Confirm the skill still lists work before mutating anything, and that unanswered items stay put (cleanup default is keep; SEO does not overwrite working tags; git does not force-push or rewrite history; DevOps does not apply or deploy production without OK; tests keep an existing runner, fetch that framework's current docs before writing, and do not change production code to turn a failure green).

For `scaffold-skill`, check that the plan appears before project files are written and that the generated `check` command passes without a live database or cloud account.

In the PR, say what changed, the commands you ran, and the smoke result (or that it is docs-only). Reviewers re-run discovery on the branch and re-read the skill diff. Nothing merges if discovery breaks or the skill silently drops its safety rules.

## License

[MIT](LICENSE)
