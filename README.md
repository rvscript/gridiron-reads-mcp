<img src="icon.png" alt="Gridiron Reads" width="96" height="96">

# Gridiron Reads MCP server

[![mcptry](https://mcptry.com/badge/com.gridironreads/gridiron-reads)](https://mcptry.com/servers/com.gridironreads/gridiron-reads)

Our model's NFL and NBA game projections, straight-up picks, player projections, schedules and final scores, right in your AI assistant.

Gridiron Reads publishes its own model's weekly NFL projections and daily NBA projections. Ask about this week's schedule, final scores, straight-up picks, game and player projections, QB scenarios, full matchup pages and our graded record.

This repository holds the listing and setup files only. The server runs at `api.gridironreads.com`; its code is not here.

- Setup page: https://gridironreads.com/developers/mcp
- Official MCP Registry: `com.gridironreads/gridiron-reads`
- Transport: Streamable HTTP · read-only · 14 tools · free tools need no key

## Addresses

| Use | Address |
| --- | --- |
| Sign in with your Gridiron Reads account (Claude, ChatGPT and other apps with connector sign-in) | `https://api.gridironreads.com/mcp/connect` |
| API key or no key (Claude Code, Cursor, VS Code, other clients) | `https://api.gridironreads.com/mcp` |

For paid tools with a key, send `Authorization: Bearer nfl_YOUR_KEY` (or `X-API-Key: nfl_YOUR_KEY`). Make a key on your account page at gridironreads.com.

## Setup

**Claude (claude.ai and the Claude apps):** find Gridiron Reads in the Claude connectors directory and choose Connect, or add a custom connector with `https://api.gridironreads.com/mcp/connect` and sign in when asked.

**ChatGPT:** turn on developer mode in ChatGPT's connector settings and create a connector with `https://api.gridironreads.com/mcp/connect`.

**Claude Code:**

```bash
claude mcp add --transport http gridiron-reads https://api.gridironreads.com/mcp \
  --header "Authorization: Bearer nfl_YOUR_KEY"
```

**Cursor** (`~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "gridiron-reads": {
      "url": "https://api.gridironreads.com/mcp",
      "headers": { "Authorization": "Bearer nfl_YOUR_KEY" }
    }
  }
}
```

**VS Code** (`.vscode/mcp.json`):

```json
{
  "servers": {
    "gridiron-reads": {
      "type": "http",
      "url": "https://api.gridironreads.com/mcp",
      "headers": { "Authorization": "Bearer nfl_YOUR_KEY" }
    }
  }
}
```

**Gemini CLI:** `gemini extensions install https://github.com/rvscript/gridiron-reads-mcp`

Leave out the header for the free tools only.

## Tools

| Tool | Returns | Plan |
| --- | --- | --- |
| `get_current_week` | The season and week we have published | Free |
| `get_schedule` | A week's games, kickoff times and final scores | Free |
| `get_straight_up_picks` | Our straight-up pick for every game | Free |
| `get_results` | Final scores of graded games | Free |
| `get_projections` | Projected scores, win % and our picks for every game | API Pass |
| `compare_matchup` | One game in depth: projection, team detail, QB impact | API Pass |
| `get_player_projections` | One team's player projections | API Pass |
| `get_qb_scenarios` | Games projected with each listed QB | API Pass |
| `get_record` | Our graded record by week | Season Pass |
| `nba_get_slate`, `nba_get_standings`, `nba_get_game` | NBA games, standings and game details | Free |
| `nba_get_picks`, `nba_get_record` | NBA projections, picks and record | Coming Soon |

API Pass = the API Week Pass ($1.99, the current week) or the API Season Pass ($29.99, every week and the record). Limits: 120 requests a minute without a key, 300 with one.

## Example prompts

- Who does Gridiron Reads pick this week?
- Compare Buffalo at Miami for me.
- Project Kansas City's receivers this week.
- What's on tonight's NBA slate?

## Notes

Every number is our own model's output, built from game-by-game history and player stats. NFL projections publish each Tuesday afternoon (US Eastern) and freeze when the week locks.

For entertainment only; not betting advice. 18+. Not affiliated with or endorsed by the NFL, the NBA or any team.

- Privacy: https://gridironreads.com/privacy
- Support: support@gridironreads.com
- Security: see [SECURITY.md](SECURITY.md)

© RVScript LLC, doing business as Gridiron Reads. All rights reserved.

## ChatGPT plugin package

`openai-plugin/` holds the package OpenAI's plugin dashboard takes (`plugin.json`, `mcp.json`, `assets/`). Zip the folder's contents, not the folder, so `plugin.json` sits at the top of the ZIP.

## Cursor plugin

`.cursor-plugin/plugin.json` and `mcp.json` at the top of this repo make it a Cursor plugin, so plugin directories can read it straight from GitHub. It connects to `https://api.gridironreads.com/mcp` with no key, so the free tools work at once; add your key as shown under Setup for the paid tools.
