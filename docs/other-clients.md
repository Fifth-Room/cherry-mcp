# Cherry eSIM in other MCP apps

Cherry eSIM is a remote server over Streamable HTTP. No account and no API key.

- URL: `https://esim.cherryroam.com.ph/mcp`
- Transport: Streamable HTTP (stateless, JSON responses)

## VS Code

Use the VS Code button in the [README](../README.md), or add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "cherry": {
      "type": "http",
      "url": "https://esim.cherryroam.com.ph/mcp"
    }
  }
}
```

## Cline

In `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "cherry": {
      "type": "streamableHttp",
      "url": "https://esim.cherryroam.com.ph/mcp"
    }
  }
}
```

More in [llms-install.md](../llms-install.md).

## Apps that only speak stdio

Bridge with `mcp-remote`:

```json
{
  "mcpServers": {
    "cherry": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://esim.cherryroam.com.ph/mcp"]
    }
  }
}
```

## Check the server by hand

```bash
curl -s https://esim.cherryroam.com.ph/mcp \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

The answer lists these tools: `search_destinations`, `search_plans`, `get_destination`, `list_promotions`, `get_install_guide`, `check_device`, `get_faq`, `get_store_policies`.
