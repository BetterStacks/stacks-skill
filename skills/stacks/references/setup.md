# Connect Stacks

The skill uses the Stacks connector (a remote MCP server with sign-in):

**URL:** `https://app.betterstacks.com/api/mcp`

- **Claude (web, desktop, mobile):** Settings → Connectors → Add custom connector → paste the URL → Connect, then sign in to Stacks.
- **ChatGPT** (paid plans, web): Plugins → **+** → Add custom MCP server → name it Stacks, paste the URL, choose OAuth and sign in to Stacks. Then turn Stacks on from the **+** menu in a chat.
- **Claude Code:** `claude mcp add --transport http stacks https://app.betterstacks.com/api/mcp`, then run `/mcp` and sign in. (The Stacks plugin does this for you.)
- **Codex:** add to `~/.codex/config.toml`:
  ```toml
  [mcp_servers.stacks]
  url = "https://app.betterstacks.com/api/mcp"
  ```
  then `codex mcp login stacks`.
- **Cursor and other MCP clients:** add a remote (HTTP) MCP server with the URL above.

No Stacks account yet? Sign up free at https://app.betterstacks.com, and install the browser extension to save as you browse.
