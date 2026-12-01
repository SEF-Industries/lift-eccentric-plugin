# Eccentric for Claude Code

<p align="center">
  <img src="./.claude-plugin/icon.png" alt="Eccentric" width="128" height="128">
</p>

This plugin connects Claude Code to an Eccentric account through Eccentric's remote MCP server
and provides skills for reviewing logged workouts, managing sessions, and building training plans.

## Install from source

Clone this repository, then load the plugin directory:

```bash
git clone https://github.com/SEF-Industries/lift-eccentric-plugin.git
claude --plugin-dir ./lift-eccentric-plugin
```

Inside Claude Code, run `/plugin` to approve the Eccentric MCP server and complete OAuth when
prompted. The included skills are available under the `eccentric` namespace:

- `/eccentric:eccentric-review-workouts`
- `/eccentric:eccentric-manage-workouts`
- `/eccentric:eccentric-build-plan`

After editing the plugin, run `/reload-plugins`.

Claude Code 2.1.128 or later can also load a packaged ZIP:

```bash
claude --plugin-dir ./eccentric-claude-plugin.zip
```

## Validate

```bash
claude plugin validate . --strict
```

## License

The standalone plugin's configuration, documentation, and bundled skills are
available under the [MIT License](./LICENSE). SEF Industries, LLC reserves all
rights in the Eccentric name and logo.
