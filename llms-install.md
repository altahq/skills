# Installing the Alta MCP server

Alta's MCP server is a hosted remote server. There is nothing to clone, build or run locally.

- URL: `https://api.altahq.com/mcp`
- Transport: Streamable HTTP
- Authentication: OAuth 2.0. The user signs in to their Alta account in the browser. No API key or environment variable is needed.
- Requirement: an Alta account.

## Steps

1. Add this entry to the MCP settings file (`cline_mcp_settings.json` in Cline), keeping any servers already listed:

```json
{
  "mcpServers": {
    "alta": {
      "type": "streamableHttp",
      "url": "https://api.altahq.com/mcp"
    }
  }
}
```

2. Save the file. The server shows that it needs authentication. In Cline, the user clicks **Authenticate** on the `alta` server, which opens the Alta sign-in in the browser. Ask the user to sign in and approve access.
3. When the sign-in completes, the server's tools appear under `alta`. Ask the user to confirm the server shows as connected.

## Troubleshooting

- If the server stays disconnected, click **Authenticate** again or restart the `alta` server.
- If sign-in fails, check that the user has an active Alta account at https://app.altahq.com.
