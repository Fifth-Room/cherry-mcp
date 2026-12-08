# Cherry eSIM in Codex

The server URL is `https://esim.cherryroam.com.ph/mcp`. No account and no API key.

## Add the server

```bash
codex mcp add cherry --url https://esim.cherryroam.com.ph/mcp
```

Or add it by hand to `~/.codex/config.toml`:

```toml
[mcp_servers.cherry]
url = "https://esim.cherryroam.com.ph/mcp"
```

Restart Codex, then ask: "Which Cherry eSIM plan should I get for 7 days in Japan with about 10GB?"

## Skills

The guides in [skills/](../skills) are plain `SKILL.md` files. Copy the folders you want into your Codex skills location, or point your agent at the repo and let it read them.

## Writes

Every tool is read-only. Nothing is ordered, charged or changed.
