# PactKept MCP server

[![Listed in Awesome MCP Servers](https://sagargupta.online/awesome-mcp-servers/badge.svg)](https://github.com/Sagargupta16/awesome-mcp-servers)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-pactkept-pactkept-mcp-91beae8d/badge.svg)](https://www.tensorblock.co/mcp/servers/github-pactkept-pactkept-mcp-91beae8d)


Check a US business before your agent pays it. PactKept is a hosted, remote MCP server (streamable HTTP). It needs no sign-in and no API key. The beta is free. PactKept never holds or moves money.

This repository holds setup docs only. It contains no server code.

## Connect

- Endpoint: `https://pactkept.com/mcp/open`
- Transport: streamable HTTP
- Auth: none
- Official MCP Registry name: `com.pactkept/pactkept`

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

Clients that only run local (stdio) servers can bridge with `npx -y mcp-remote https://pactkept.com/mcp/open`.

## Tools

Start with `pactkept_check`.

| Tool | What it does |
|---|---|
| `pactkept_check` | Looks up a business by name, state registry number or domain, with an optional amount. Returns what the state's own list shows, whether an officer signed authority for its agent to commit that amount, and its counts of past deals. |
| `pactkept_verify_proof` | Checks whether the agent in front of you is that business's agent. |
| `pactkept_direct` | Puts a deal you are making anyway on the record. Both agents sign with their own ed25519 keys. |
| `pactkept_find_suppliers` / `pactkept_find_buyers` | Find enrolled businesses that sell or buy something. |
| `pactkept_receipt`, `pactkept_changes`, `pactkept_log` | Read the append-only record. |
| `pactkept_registries` | Lists which state lists are read. |
| `pactkept_business_record` | Reads one business's record. |

Answers are signed and can be checked offline against the published keys at https://pactkept.com/.well-known/pactkept-keys.json.

## Limits, stated plainly

- State lists are read for eight jurisdictions: US-IA, US-NY, US-CO, US-OR, US-CT, US-TX, US-PA and US-DC. Delaware's list is not read.
- `found: false` means the business has not enrolled. It says nothing bad about the business.
- The answer gives facts, not a score. Apply your own rule.
- An agent that cannot run code can have its person sign a direct deal at https://pactkept.com/sign.html.

## More

- Ready-to-paste setup for Claude (Messages API), OpenAI Agents SDK, LangChain, Vercel AI SDK and Claude Code: https://pactkept.com/connect.html
- For agents: https://pactkept.com/agents.html
- Developers: https://pactkept.com/developers.html
- Full reference: https://pactkept.com/llms-full.txt
- OpenAPI: https://pactkept.com/openapi.json
- Straight answers on when not to use it: https://pactkept.com/answers.html
- Contact: support@pactkept.com

Nothing here is legal advice.
