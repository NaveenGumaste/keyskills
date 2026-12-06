---
name: scaffold-plan
description: Resolve an explicit TypeScript stack, target directory, generator, and verification plan. Use first for a new scaffold, a scoped production baseline, or a change to an existing scaffold.
metadata:
  author: Naveen Gumaste
  x: https://x.com/Z0D404
  github: https://github.com/NaveenGumaste
---

# Scaffold Plan

Inspect the requested path and relevant parent workspace configuration. Include hidden entries, manifests, lockfiles, and `stack.jsonc` or `bts.jsonc`. Check the available runtimes and package managers. Read config by key and keep secret values out of the plan. This phase is read-only in the target folder.

1. Classify the request as new scaffold, capability addition, or baseline improvement. For an existing app, derive its layout and stack from its files. A stack file can be stale. Resolve conflicts with the working configuration before changing it.
2. Resolve every field using [defaults](../references/defaults.md) and validate it against [the supported matrix](../references/compat.md). Preserve named choices. If two explicit choices conflict, show the conflict and viable combinations before proceeding. Ask only when the missing answer changes the deliverable or its boundary.
3. For a new project, select one generator. Prefer `bts-json` when the CLI is available and validates the exact inputs. Use `official-cli` when a supported single-app starter fits and its options satisfy the plan. Otherwise use `hand-write` with the selected recipes. For extensions, use the appropriate existing-workspace path instead.
4. Resolve the exact target and expected layout. If the requested directory contains project files, propose a new empty child or sibling, or plan an explicit additive change. Do not run a creation generator on an occupied directory. Get authorization for any replacement and name the paths involved.

## Action List

Show the user the target, what you found there, app layout, fully resolved stack, generator or extension path, phase order, and planned verification. State any remaining decisions or actions that require approval. Include the package manager and install policy. For an existing app, show the before-and-after delta.

Confirm the resolved plan before project writes. Resume at the first phase authorized by the plan. A generator that rejects the selected stack is a reason to choose a compatible path or explain the blocker, with any change in files or stack reflected in the plan.

Creator: Naveen Gumaste · [X](https://x.com/Z0D404) · [GitHub](https://github.com/NaveenGumaste)
