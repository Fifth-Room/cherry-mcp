# Cherry eSIM MCP: install for Cline and other agents

Cherry eSIM is a remote MCP server. There is nothing to clone, build or install, and no API key.

Add this to the Cline MCP settings (`cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "cherry": {
      "url": "https://esim.cherryroam.com.ph/mcp",
      "type": "streamableHttp"
    }
  }
}
```

Tools: `search_destinations`, `search_plans`, `get_destination`, `list_promotions`, `get_install_guide`, `check_device`, `get_faq`, `get_store_policies`. All read-only. The server places no orders and takes no payment.

Check it works: ask "Which Cherry eSIM plan should I get for 7 days in Japan with about 10GB?"
