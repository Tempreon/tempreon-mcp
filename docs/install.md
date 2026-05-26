# Install

Tempreon is a hosted MCP server — there is no local process to manage. You connect with a single URL and authorize via OAuth in your browser.

## The endpoint

```
https://api.tempreon.com/functions/v1/tempreon-mcp/mcp
```

The `/mcp` suffix is required. Omitting it is the most common setup mistake.

## Minimal configuration

For MCP clients that use a JSON config file (such as Claude Code, or some Cursor flows):

```json
{
  "mcpServers": {
    "tempreon": {
      "url": "https://api.tempreon.com/functions/v1/tempreon-mcp/mcp"
    }
  }
}
```

For clients that use a UI-driven custom-connector flow (Claude Desktop, ChatGPT, Claude.ai web), paste the URL into the connector setup dialog.

## OAuth on first connection

On first connection, your client opens a browser window with the Tempreon consent screen. You log in, review the permissions, and approve. Your client stores the access token and reconnects automatically in future sessions.

You can revoke any connection at any time from the **Bridges** section of your Tempreon dashboard.

## Per-client setup guides

This file is a quick reference. For the canonical, up-to-date setup walkthroughs, see the live documentation:

- [Connect any MCP client (universal guide)](https://tempreon.com/support/docs/bridges/connect-any-client)
- [Claude Desktop](https://tempreon.com/support/docs/bridges/claude-desktop)
- [Claude Code](https://tempreon.com/support/docs/bridges/claude-code)
- [Codex](https://tempreon.com/support/docs/bridges/codex)
- [ChatGPT](https://tempreon.com/support/docs/bridges/chatgpt)
- [Cursor](https://tempreon.com/support/docs/bridges/cursor)

## Troubleshooting

For connection issues, see [tempreon.com/support/docs/bridges/troubleshooting](https://tempreon.com/support/docs/bridges/troubleshooting).
