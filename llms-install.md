# Installing the PactKept MCP server

PactKept is a remote MCP server. There is nothing to download, build or configure, and it needs no API key.

1. Add this server to the MCP settings file:

```json
{
  "mcpServers": {
    "pactkept": {
      "type": "streamableHttp",
      "url": "https://pactkept.com/mcp/open"
    }
  }
}
```

2. If the client supports only stdio servers, use this instead:

```json
{
  "mcpServers": {
    "pactkept": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://pactkept.com/mcp/open"]
    }
  }
}
```

3. To test, call `pactkept_check` with `legal_name` set to `Nike Inc` and `amount` set to `500`. A signed answer comes back. If `found` is false, the business has not enrolled; for the eight states the server reads (US-IA, US-NY, US-CO, US-OR, US-CT, US-TX, US-PA, US-DC), the answer still shows what the state's list says.

No environment variables or secrets are needed.
