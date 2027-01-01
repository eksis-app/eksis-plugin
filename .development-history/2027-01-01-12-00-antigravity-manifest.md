# Package the plugin for Google Antigravity

## Summary

The repository now installs as a native Antigravity plugin. Issue eksis-app/eksis-frontend#507.

## Changes

- `.antigravity-plugin/plugin.json`: native manifest, same version and metadata as the others, with the logo.
- `mcp_config.json`: the eksis server under `serverUrl`.
- `README.md`: install and sign-in steps.

## Decisions

- A native manifest instead of relying on the root Agent Plugins `plugin.json`: `agy` 1.5.25 loads that format only behind `enable-agent-plugins-spec`, and without the flag the plugin had no MCP server.

## Verification

- `agy plugin validate .`: passed, 1 skill and 1 MCP server. Three warnings name files that belong to Claude Code, Cursor, and Hermes, which Antigravity ignores.

## Limitations

- Not installed in a real Antigravity profile; OAuth not run end to end.
