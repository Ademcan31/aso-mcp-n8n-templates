# n8n workflows for App Store & Google Play ASO

Three n8n workflows that use the [App Store & Google Play ASO MCP Server](https://apify.com/prime26/app-store-google-play-aso-mcp) on Apify: keyword ranks, low-rated reviews and a chat assistant with live store data.

| Workflow | Needs an LLM | What it does |
|---|---|---|
| [Weekly keyword ranks](workflows/aso-weekly-keyword-ranks.json) | No | Every Monday, checks where your apps rank for up to 10 keywords on the App Store or Google Play. One row per keyword and app, with the keyword's leader. |
| [1-2 star review digest](workflows/aso-negative-review-digest.json) | No | Every Monday, gets the 1-2 star reviews any app got in the last 7 days. Older reviews are not fetched or paid for. |
| [ASO chat assistant](workflows/aso-chat-assistant.json) | Yes | An AI Agent with the server's tools. Ask "where does com.habitnow rank for habit tracker in the US and Germany?" in n8n's chat. |

## Setup

1. Download a workflow file and import it in n8n: **Workflows → Import from file**.
2. Create a **Bearer Auth** credential named "Apify API token" with your token from [Apify Console](https://console.apify.com/settings/integrations) (Settings → API & Integrations), and select it in the HTTP Request or MCP Client node.
3. Edit the **Settings** node: store, country, keywords, apps.
4. Connect the last node to wherever you want the rows: Google Sheets, Slack, email, Notion.

For the chat assistant, also add your key to the chat model node, or swap the model for Anthropic, Gemini or another one.

## Cost

You pay Apify per result, nothing per month:

- keyword check: $0.003 (10 keywords a week ≈ $0.13 a month)
- app details: $0.002 per app and country
- review: $0.0003 per review
- keyword suggestions: $0.001 per lookup

Failed lookups are free. Apify's free plan includes $5 of usage a month.

## Calling the server without n8n

The workflows without an LLM just POST JSON-RPC to the MCP endpoint, so any scheduler can do the same:

```bash
curl -X POST https://prime26--app-store-google-play-aso-mcp.apify.actor/mcp \
  -H "Authorization: Bearer YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"keyword_rankings","arguments":{"store":"googlePlay","keywords":["habit tracker"],"apps":["com.habitnow"]}}}'
```

The tool's JSON is in `result.content[0].text`. See the [server's page](https://apify.com/prime26/app-store-google-play-aso-mcp) for every tool and argument.

## License

MIT
