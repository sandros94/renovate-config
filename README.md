# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) preset for my repositories.

Use it with:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>sandros94/renovate-config"]
}
```

The policy on top of [`unjs/renovate-config`](https://github.com/unjs/renovate-config): weekly grouped runs (Monday mornings), non-major dev-dependency updates and lockfile maintenance automerge on green CI, runtime/peer dependencies and every major wait for review, and security updates ignore the schedule entirely.
