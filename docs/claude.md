# Cherry eSIM in Claude

The server URL is `https://esim.cherryroam.com.ph/mcp`. No account and no API key.

## Claude on the web and in the desktop app

1. Open Settings, then Connectors.
2. Choose Add custom connector.
3. Name it Cherry eSIM and paste `https://esim.cherryroam.com.ph/mcp`.
4. Save. In a new chat, turn the connector on from the tools menu.

Then try: "Which Cherry eSIM plan should I get for 7 days in Japan with about 10GB?"

On Team and Enterprise plans an owner adds the connector once for the whole workspace.

## Claude Code

Plugin with the server and two skills:

```bash
/plugin marketplace add Fifth-Room/cherry-mcp#release
```

```bash
/plugin install cherry@cherry
```

Server only:

```bash
claude mcp add --transport http cherry https://esim.cherryroam.com.ph/mcp
```

Check it with `claude mcp list`. Inside Claude Code, `/mcp` shows the tools.

## Writes

Every tool is read-only. Nothing is ordered, charged or changed.
