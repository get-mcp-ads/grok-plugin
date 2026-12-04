---
name: get-started
description: Set up Get MCP Ads right after installation. Checks which ad platforms are connected, helps choose the accounts to read, saves the default client and reporting period, and suggests three first requests. Use after installing the plugin or when someone asks how to start with Get MCP Ads.
---

# Get started with Get MCP Ads

Goal: in a few minutes the person sees their connected accounts, has defaults that match how they work, and knows three useful things to ask.

## Steps

1. Call `get_sources`.
   - No source connected: ask which platform to start with, call `connect_source` and give the one-time link. It opens the platform's own consent screen, then they come back to the conversation.
   - Connected but no account ticked: list the accounts `get_sources` found, ask which ones Get MCP Ads may read, then save the choice with `select_ad_accounts` (pass every account to keep). Only owners and admins can do this; anyone else asks one of them.
   - Otherwise, summarize in one sentence: sources and number of selected accounts.
2. Call `get_plugin_settings`.
   - More than one client workspace and no default client: ask once which client they work on most, then save it with `update_plugin_settings` and `default_workspace`.
   - Only ask about the reporting period if they mention one. The default is the last 7 complete days.
3. Call `list_accounts` and show the accounts grouped by workspace.
4. Suggest three first requests that fit their sources, for example:
   - "What changed in my Meta account last week, and why?"
   - "Show my top 10 creatives by ROAS this month."
   - "Compare last week's spend and CPA across my ad accounts."

## Rules

- Never guess an account when several match: use `choose_ad_account`.
- Keep each source's currency and attribution; never add amounts across currencies.
- Nothing changes on an ad account without a preview and the person's confirmation (`change_campaigns` previews first, then applies with its confirm token).
- Never mention prices, plans to buy or trials. If something is not included in their plan, say so plainly.
