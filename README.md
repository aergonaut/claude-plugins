# claude-plugins

My personal [Claude Code](https://claude.com/claude-code) plugins.

## Installation

Add it in Claude Code, then install plugins from it:

```
/plugin marketplace add aergonaut/claude-plugins
/plugin install <plugin-name>@aergonaut
```

## Adding a new plugin

1. Create `plugins/<plugin-name>/.claude-plugin/plugin.json` with at least a `name`.
2. Add the plugin's components (`commands/`, `agents/`, `skills/`, `hooks/`).
3. Register it in `.claude-plugin/marketplace.json` under `plugins`.
