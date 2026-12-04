# Get MCP Ads plugin for Grok Bot and Grok Build

Agentic ads manager. MCP server and plugin for reading performance, auditing accounts, analyzing creatives, launching campaigns and changing budgets or statuses after a confirmed preview, across 14 advertising and analytics platforms: Meta (Facebook and Instagram), Google Ads, TikTok, Pinterest, Snapchat, Microsoft Advertising, Amazon Ads, Apple Ads, X Ads, LinkedIn Ads, Reddit Ads, RTB House, Google Analytics and Google Search Console.

This plugin adds the Get MCP Ads remote MCP server and a set of skills for common paid media work: weekly reviews, cross-platform comparisons, account audits, creative fatigue, anomaly investigation, budget reallocation and creative reports.

## What is inside

- `mcp.json`: the remote MCP server `https://mcp.getmcpads.com/mcp` (Streamable HTTP, OAuth 2.1 with PKCE and Dynamic Client Registration).
- `skills/`: eight skills. They only call Get MCP Ads tools and never change an ad account without a preview and the person's confirmation.

No binary, no script, no secret. Credentials stay on the connector backend after the OAuth sign-in.

## Setup

1. Install the plugin, or add a custom connector with the URL `https://mcp.getmcpads.com/mcp`.
2. Choose **Authorize**. Sign in to Get MCP Ads, then review and approve the workspaces and ad accounts the assistant may reach.
3. Ask: "Which ad accounts are connected to Get MCP Ads?"

A Get MCP Ads account is required. Platforms are connected from the Get MCP Ads dashboard or from the conversation with `connect_source`. Available features depend on your Get MCP Ads plan and on each platform's API access.

## Safety

- Only the ad accounts you explicitly select are reachable.
- Every change is previewed first and applied only after your confirmation.
- New campaigns are created paused.
- Each source keeps its own currency and attribution.

## Links

- Website: https://www.getmcpads.com
- Privacy policy: https://www.getmcpads.com/privacy
- Terms: https://www.getmcpads.com/terms
- Support: https://www.getmcpads.com/contact or hello@getmcpads.com

## License

MIT
