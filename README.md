# Sebastian Wilgosz Claude Plugins

Agent plugins for Claude Code by [Sebastian Wilgosz](https://sebwilgosz.com) that assist on coding, shipping, distributing and selling products.

```
/plugin marketplace add sebwilgosz/agent-plugins
/plugin install <plugin>@sebwilgosz
```

| Plugin | What it does | Price | Get it |
|---|---|---|---|
| `executor` | Spec in, a stack of reviewed PRs out. It builds each PR, reviews it, verifies every finding and fixes the confirmed bugs. Works best with gh stack. [Read the story](https://newsletter.sebwilgosz.com/p/i-dont-code-anymore-executor-does). | Free (MIT) | [sebwilgosz.com/products/executor](https://sebwilgosz.com/products/executor) |
| `ceo` | Company direction: strategy, year, quarter and month plans and reviews, priorities and a decision log. It proposes, you decide, it records. [Read the story](https://newsletter.sebwilgosz.com/p/plan-your-year-like-a-pro). | Paid | [sebwilgosz.com/products/ceo-leverbot](https://sebwilgosz.com/products/ceo-leverbot) |

Paid plugins install from private repositories. Install with the GitHub account that was given access after purchase (`gh auth status` shows which account is logged in). For automatic updates, set `GITHUB_TOKEN` or `GH_TOKEN` in your environment; without it the plugin stays on the version you installed.

Updates: `/plugin marketplace update sebwilgosz`.

## Moving from @engineer-of-wealth

This marketplace was renamed from `engineer-of-wealth` to `sebwilgosz`. Installs now read `<plugin>@sebwilgosz`.

To move over:

```
/plugin marketplace remove engineer-of-wealth
/plugin marketplace add sebwilgosz/agent-plugins
/plugin install executor@sebwilgosz
```

If `~/.claude/settings.json` still lists `executor@engineer-of-wealth` under `enabledPlugins`, delete that entry; the install above adds `executor@sebwilgosz`.

To keep the old marketplace name instead, remove it first if you already have it, then add the pinned tag:

```
/plugin marketplace remove engineer-of-wealth
/plugin marketplace add sebwilgosz/agent-plugins#engineer-of-wealth-final
```

The tag freezes the catalog only. Executor itself is still installed from its own repository's latest release.

Existing `@engineer-of-wealth` installs keep working: tested on 2026-12-06, `claude plugin marketplace update engineer-of-wealth` keeps the old name and executor stays installed and enabled. Not tested: a GitHub source, remove then add, or that its commands load in a session.
