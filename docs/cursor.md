# Cherry eSIM in Cursor

The server URL is `https://esim.cherryroam.com.ph/mcp`. No account and no API key.

## One click

Use the Cursor button at the top of the [README](../README.md). Cursor shows the server and asks you to confirm.

## By hand

Add this to `.cursor/mcp.json` in your project, or to `~/.cursor/mcp.json` for every project:

```json
{
  "mcpServers": {
    "cherry": {
      "url": "https://esim.cherryroam.com.ph/mcp"
    }
  }
}
```

Open Cursor Settings, then MCP, and check that cherry shows 8 tools.

## Writes

Every tool is read-only. Nothing is ordered, charged or changed.
