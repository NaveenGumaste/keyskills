---
name: scaffold-add
description: Add a supported database, authentication, API layer, or tooling capability to an existing stack.jsonc or bts.jsonc project. Use after scaffold-plan approves an explicit delta.
metadata:
  author: Naveen Gumaste
  x: https://x.com/Z0D404
  github: https://github.com/NaveenGumaste
---

# Scaffold Add

Inspect the existing `stack.jsonc` or `bts.jsonc`, workspace scripts, and relevant implementation. If both stack files are absent, explain that the project falls outside the tracked scaffold extension workflow. Use the manifests and code to confirm what is already wired. A capability that is present and working needs no regeneration.

Validate the requested delta against [the supported matrix](../references/compat.md) and show the file-level Action List. Preserve public paths, package manager, existing data, and migrations. Adding a database can create a schema and migrations without executing them against any existing environment. Changes requiring service provisioning or destructive migration need separate authorization.

| Situation | Method |
| --- | --- |
| `bts.jsonc` and a supported BTS addon | Use [Better-T-Stack CLI integration](../references/bts-bridge.md). Dry-run the addon and inspect its projected changes before applying it. |
| Database, authentication, API, or an addon outside the installed CLI's `addInput` | Read only the relevant recipes linked in [Scaffold Apps](../scaffold-apps/SKILL.md). Implement the delta in the existing layout. |

Preserve vendor configuration. Let Better-T-Stack update its own addon metadata. When manually adding a capability, assess whether a current vendor configuration field must be updated and verify its schema before editing it. Record the verified delta in `stack.jsonc` when the project is in the supported matrix. Keep its `generator` value tied to the original scaffold when known. See [stack record](../references/stack-schema.md).

Apply [the baseline](../references/prod-baseline.md) to the new surface only. Check the affected app and existing workspace scripts, and verify the change through its normal entry point. Report any setup or migration still needed to use the capability.

Creator: Naveen Gumaste · [X](https://x.com/Z0D404) · [GitHub](https://github.com/NaveenGumaste)
