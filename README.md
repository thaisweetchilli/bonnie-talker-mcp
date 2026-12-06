# Bonnie Talker

Compare 329+ spirits, wines, Champagnes and 0.0% bottles across 14 sensory dimensions, build multi-bottle cocktail gift sets, and check live verified UK/US/EU retail prices.

Connect to **https://www.bonnietalker.com/api/v1/mcp** using Streamable HTTP. The server is hosted, free and read-only. No Bonnie account, API key or local server is required. For adults of legal drinking age.

## Try a question

| Tool | Something to ask |
| --- | --- |
| `recommend_drinks_or_gifts` | My dad likes Talisker 10. Which two smoky whiskies would you pick for a £50 UK gift, and why? |
| `build_cocktail_gift_bundle` | Put together an Espresso Martini gift set. Which bottles do I need, and can you verify a UK shelf total for the set? |
| `compare_bottles` | Compare Ledaig 10 and Ardnamurchan AD/ for a coastal-whisky drinker. Show the trade-offs and the sources. |
| `parse_shelf_or_intent` | I have Ledaig 10 Year Old and Cointreau. Which exact bottles can you identify from my shelf? |
| `get_live_deals` | Which US bottles have a checked price in dollars? Separate confirmed discounts from ordinary shelf prices. |

## Connect your assistant

**Claude Desktop.** Open Settings → Connectors → Add custom connector, enter Bonnie Talker and paste the remote URL above. If you use the desktop JSON configuration instead, merge the following entry into your settings and restart Claude Desktop. This alternative runs a bridge and requires Node.js and npm. [Claude connector instructions](https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp) · [Bridge documentation](https://github.com/geelen/mcp-remote).

```json
{"mcpServers":{"bonnie-talker":{"command":"npx","args":["-y","mcp-remote@0.17.4","https://www.bonnietalker.com/api/v1/mcp"]}}}
```

**Cursor.** [Add to Cursor](https://cursor.com/en/install-mcp?name=bonnie-talker&config=eyJ1cmwiOiJodHRwczovL3d3dy5ib25uaWV0YWxrZXIuY29tL2FwaS92MS9tY3AifQ%3D%3D) or merge this into your project’s `.cursor/mcp.json`. Review the URL and enable the tools. [Cursor documentation](https://cursor.com/docs/context/mcp/install-links).

```json
{"mcpServers":{"bonnie-talker":{"url":"https://www.bonnietalker.com/api/v1/mcp"}}}
```

**VS Code.** [Add to VS Code](vscode:mcp/install?%7B%22name%22%3A%22bonnie-talker%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fwww.bonnietalker.com%2Fapi%2Fv1%2Fmcp%22%7D) or add this entry in `.vscode/mcp.json`. Start the server in the editor and confirm trust when prompted. [VS Code documentation](https://code.visualstudio.com/docs/copilot/customization/mcp-servers).

```json
{"servers":{"bonnie-talker":{"type":"http","url":"https://www.bonnietalker.com/api/v1/mcp"}}}
```

**ChatGPT.** In a workspace with custom apps enabled, open Settings → Apps and create an app with the remote URL above. Select no authentication and follow the workspace approval flow. For developers, the equivalent OpenAI Responses API `tools` setting is below. [OpenAI remote MCP documentation](https://developers.openai.com/api/docs/guides/tools-connectors-mcp).

```json
{"tools":[{"type":"mcp","server_label":"bonnie_talker","server_url":"https://www.bonnietalker.com/api/v1/mcp","require_approval":"always"}]}
```

**OpenAI Agents SDK (Python).** Pass the connected server to your agent inside its context manager. [Agents SDK documentation](https://openai.github.io/openai-agents-python/mcp/).

```python
from agents import Agent, Runner
from agents.mcp import MCPServerStreamableHttp

async def find_gift():
    async with MCPServerStreamableHttp(
        name="Bonnie Talker",
        params={"url": "https://www.bonnietalker.com/api/v1/mcp"},
    ) as server:
        agent = Agent(name="Gift finder", mcp_servers=[server])
        return await Runner.run(agent, "Compare Ledaig 10 and Ardnamurchan AD/.")
```

## Read a price

Choose a market and currency together (UK/GBP, US/USD or EU/EUR). Check pack size, market, retailer and observation time. A returned offer can exclude delivery. Bonnie returns a priced bundle only when it can verify a complete set of offers. Ask for the dated evidence before treating a price as a discount. Prices and availability can change before checkout.

[Bonnie Talker](https://bonnietalker.com) · [Privacy](https://www.bonnietalker.com/gifts/privacy.html) · [Support](mailto:hello@bonnietalker.com) · [Live API specification](https://www.bonnietalker.com/openapi.json)

The MIT licence covers this connection wrapper. The hosted service, editorial content, retailer data and brand artwork have their own terms.
