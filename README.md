# Sightport agent plugins

Plugins that bring [Sightport](https://sightport.dev) into your coding agent: see which instruction files (CLAUDE.md, AGENTS.md, rules, skills, imports) each agent loads, and why a rule never reached one.

## Claude Code

```text
/plugin marketplace add sightport/agent-plugins
/plugin install sightport@sightport
```

You get:

- **`/sightport:why <rule text>`**: checks whether that rule is sent to Claude Code and the other agents in your repo (at session start, on demand, or not at all) and suggests a fix when one never gets it.
- **The Sightport MCP server**, with three read-only tools Claude can call itself:
  - `context`: every agent's instruction files for the folder, with the reason for each, and the lint findings.
  - `why`: does this text reach each agent, and if not, why.
  - `session`: what the current session actually loaded, compared with Sightport's prediction.

The server runs `npx -y @sightport/cli@latest mcp`, so it always uses the latest published CLI. It needs Node.js 22 or later. It reads files on your machine and makes no network calls of its own (npx may fetch the package).

Sightport shows what each agent is sent, not whether the model follows it.

## Without the plugin

```sh
claude mcp add sightport -- npx -y @sightport/cli mcp
```

Any MCP client that starts stdio servers can run `npx -y @sightport/cli mcp`. More in the [docs](https://sightport.dev/docs).

## Licence

The plugin files in this repository are MIT licensed. The Sightport CLI they run is free to use under its own licence, on [npm](https://www.npmjs.com/package/@sightport/cli).
