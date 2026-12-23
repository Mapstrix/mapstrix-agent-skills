# Mapstrix for coding agents

Skills and a plugin that teach Claude Code, Codex, Cursor and other agents to build with [Mapstrix](https://mapstrix.com), the maps and navigation
platform for the UK. The plugin also connects the Mapstrix MCP server, so the agent can look up places, routes and travel times.

## Claude Code

```text
/plugin marketplace add mapstrix/mapstrix-agent-skills
/plugin install mapstrix@mapstrix
```

Then run `/mcp`, choose `mapstrix` and sign in.

## Codex

```bash
codex plugin marketplace add mapstrix/mapstrix-agent-skills
codex plugin add mapstrix@mapstrix
```

## Other agents, skills only

```bash
npx skills add mapstrix/mapstrix-agent-skills
```

## Skills

| Skill | For |
|---|---|
| `mapstrix-maps-and-apis` | Web maps, directions, travel times, geocoding and postcodes |
| `mapstrix-navigation` | The React Native, iOS and Android SDKs |
| `mapstrix-migration` | Moving an app from Mapbox |

[Documentation](https://mapstrix.com/docs/ai) · [Get a free account](https://mapstrix.com/portal/login)

Apache-2.0. Mapbox is a trademark of Mapbox, Inc. Mapstrix is not affiliated with Mapbox.
