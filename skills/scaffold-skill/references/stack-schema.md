# Stack record

Write `stack.jsonc` at the root using the supported keys below. Values represent the resolved application stack. Generator-specific sentinels and transient steps such as dry runs do not go in this file.

```jsonc
{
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

Use the values in the [supported matrix](compat.md). `generator` is `bts-json`, `official-cli`, or `hand-write`. If onboarding a project with only `bts.jsonc`, verify the effective stack and derive `bts-json` as its origin. Keep unknown project settings in their source configs. Store no credentials, machine-specific paths, or runtime secrets here. Run the appropriate check before reporting a capability as verified.
