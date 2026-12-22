# VYKA Diamonds MCP server

Search certified natural and lab-grown diamonds and check GIA or IGI reports from your AI assistant.

VYKA Diamonds is a remote [Model Context Protocol](https://modelcontextprotocol.io) server for the loose diamonds listed on [vykadiamonds.com](https://vykadiamonds.com), an online jeweller in the UAE. It returns the same stones, order and prices as the website.

- **Endpoint (streamable HTTP):** `https://vyka-diamonds-mcp.saimmehmudkhan.workers.dev/mcp`
- **Sign-in:** none
- **Access:** read-only. It cannot reserve or buy a stone.
- **Official MCP registry:** `com.vykadiamonds/vyka-diamonds`
- **Setup guide and details:** https://vykadiamonds.com/pages/vyka-diamonds-connector

## Tools

| Tool | What it does |
|---|---|
| `search_diamonds` | Finds natural or lab-grown diamonds by shape, carat, colour, clarity and price. |
| `get_diamond` | Returns one stone's details by its GIA or IGI report number or VYKA stone code. |
| `check_report` | Returns the lab's own report-check page for a GIA or IGI number. |
| `vyka_score` | Returns VYKA's 0-100 quality score for a stone, with how it was calculated. |
| `talk_to_jeweller` | Returns a WhatsApp link to VYKA's team with a pre-written first message. |

## Connect

In an assistant that supports remote MCP servers, add a custom connector with the endpoint above. For clients that only run local servers:

```json
{
  "mcpServers": {
    "vyka-diamonds": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://vyka-diamonds-mcp.saimmehmudkhan.workers.dev/mcp"]
    }
  }
}
```

## Example questions

- "Show me lab-grown oval diamonds around 2 carats, D to F colour, VS2 or better."
- "What does this GIA report number say, and where can I check it?"
- "Compare these two stones by VYKA Score."

Prices are in UAE dirhams (AED), and the AED price is the charged price. Buying happens on the stone's page on vykadiamonds.com, with free insured shipping worldwide.

This repository documents the hosted server. It does not contain the server's source code.
