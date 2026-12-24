# StackOnboard

StackOnboard helps a coding agent choose an outside service and test against it before anyone signs up. It searches a free
catalog of developer services, such as email, auth, databases and AI models. For each one it says what is free, whether a
card is needed, and where the docs are, with the page each fact came from. Some also have a mock of their API.

It needs no account and no key.

## Try it

> Use StackOnboard to find a free email API that needs no card, and start a mock for it.

## Install

The MCP server is `https://stackonboard.com/mcp` (Streamable HTTP, no sign-in).

- **Claude Code:** `claude mcp add --transport http stackonboard https://stackonboard.com/mcp`
- **Codex:** `codex mcp add stackonboard --url https://stackonboard.com/mcp`
- **Gemini CLI:** `gemini extensions install https://github.com/ReftechSoftware/stackonboard-plugin`
- **Cursor and others:** add the server from [mcp.json](mcp.json) to your MCP settings.

## Tools

| Tool | What it does |
|---|---|
| `find_providers` | Searches services by need, free offer, card requirement, and mock |
| `get_provider` | Shows one service's free offer, card requirement, docs, and sources |
| `list_categories` | Lists the kinds of service in the catalog |
| `start_mock` | Gives a mock address and a test key for a service that has a mock |
| `open_ticket` | Reports a wrong fact, a broken mock, or a missing service |

## Good to know

- **Mocks are unofficial.** We wrote them from the providers' public docs. The providers did not make or approve them.
  They never call the real service, and they refuse real keys.
- **Data:** the server receives what the agent sends to a tool, such as a search or a ticket. What code creates in a mock
  is deleted an hour after its last request. See [privacy](https://stackonboard.com/privacy).
- **Help:** https://stackonboard.com/help or stackonboard.dev@gmail.com
