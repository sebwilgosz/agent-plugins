# Engineer of Wealth plugins

Agent plugins for Claude Code by [Sebastian Wilgosz](https://sebwilgosz.com).

```
/plugin marketplace add sebwilgosz/agent-plugins
/plugin install <plugin>@sebwilgosz
```

| Plugin | What it does | Price | Get it |
|---|---|---|---|
| `executor` | Spec in, a stack of reviewed PRs out. It builds each PR, reviews it, verifies every finding and fixes the confirmed bugs. Works best with gh stack. | Free (MIT) | [sebwilgosz.com/products/executor](https://sebwilgosz.com/products/executor) |

Updates: `/plugin marketplace update sebwilgosz`.

## Moving from @engineer-of-wealth

This marketplace was renamed from `engineer-of-wealth` to `sebwilgosz`. Installs now read `<plugin>@sebwilgosz`.

To move over:

```
claude plugin marketplace remove engineer-of-wealth
claude plugin marketplace add sebwilgosz/agent-plugins
claude plugin install executor@sebwilgosz
```

Then change the key in `~/.claude/settings.json` (`enabledPlugins`) from `executor@engineer-of-wealth` to `executor@sebwilgosz`.

To stay on the old name, frozen at the last release under it (no updates), pin the tag:

```
/plugin marketplace add sebwilgosz/agent-plugins#engineer-of-wealth-final
```

Existing `@engineer-of-wealth` installs keep working from their cached copy. Checked in a scratch config (Claude Code, 2026-12-06): with the marketplace added under the old name and executor installed, I pointed the source at a checkout carrying the new name and ran `claude plugin marketplace update engineer-of-wealth`. The update succeeded, the marketplace stayed registered as `engineer-of-wealth`, and `executor@engineer-of-wealth` (0.15.0) stayed installed and enabled. The test used a local folder source, not the GitHub one. It did not cover remove then add.
