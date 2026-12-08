---
name: verify
description: Boots the rs-agent MCP server (mcp/server.ts) over stdio and checks that it lists its tools and answers list_bots, without connecting to a game server.
---

# Verify the rs-agent MCP server boots

The MCP server in `.mcp.json` is what every agent session in this repo runs. This check needs no bot, no credentials and no game server.

1. Install: `bun install --frozen-lockfile` (the `puppeteer` postinstall may fail to download Chrome; the check below does not need it).
2. Start the server, send `initialize`, `tools/list` and a `list_bots` call on stdin, and read the replies:

   ```bash
   printf '%s\n' \
     '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"verify","version":"0"}}}' \
     '{"jsonrpc":"2.0","method":"notifications/initialized"}' \
     '{"jsonrpc":"2.0","id":2,"method":"tools/list"}' \
     '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"list_bots","arguments":{}}}' \
     | timeout 20 bun run mcp/server.ts 2>/dev/null | grep -o '"serverInfo":{[^}]*}\|"name":"[a-z_]*","description\|\\"count\\": [0-9]*'
   ```

   Expected:

   ```
   "serverInfo":{"name":"rs-agent-bot","version":"2.0.0"}
   "name":"get_market","description
   "name":"execute_code","description
   "name":"disconnect_bot","description
   "name":"list_bots","description
   \"count\": 0
   ```

   A missing tool name, or no output at all, means `mcp/server.ts` failed to start: rerun without `2>/dev/null` and read stderr.

3. Nothing to stop: the server exits when stdin closes (`timeout 20` is a backstop).

To exercise a real bot, `bun sdk/cli.ts {username}` prints its world state. That needs `bots/{username}/bot.env` and a reachable game server (`SERVER` in that file, the demo server by default), so it is not part of this check. Code changes are gated by `bun run check`.
