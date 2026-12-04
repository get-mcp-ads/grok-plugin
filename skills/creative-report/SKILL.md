---
name: creative-report
description: Open a creative analytics report in the conversation, with ad cards, the KPIs the person picks, a date range, a comparison and a ranking. Use when someone asks for a creative report, creative analytics, top or worst ads, winning creatives, or which ads to scale or cut.
---

# Creative report: ad cards, chosen KPIs and a date range

Goal: one report the person can explore and change on their own. It shows each ad's visual next to the KPIs they care about, plus the account totals for the period and a comparison that says which ads do better or worse.

## Steps

1. Resolve the account.
   - Use `list_accounts`. If several accounts match, call `choose_ad_account`. Pass `workspace_id` on every call.
   - Supported sources: Meta, TikTok, Pinterest, Snapchat, Reddit, Amazon sponsored ads and Google Performance Max.
2. Settle the period.
   - Use the dates the person gave. Otherwise use their default from `get_plugin_settings`. If neither exists, use the last 7 complete days.
3. Pick the KPIs.
   - Use the ones the person named, at most six, for example spend, cpa, roas, ctr, cpm or conversions.
   - If they named none, use spend, cpa and roas for sales accounts, or spend, ctr and cpc for traffic accounts.
4. Call `get_creative_performance` with the platform, account, dates, metrics and a limit of 24. For Amazon, repeat the call with the returned `reportJobToken` after the suggested delay.
5. In two or three sentences, say what stands out: the top ads on the main KPI and the ones that cost the most for the least. Then tell the person what they can change in the report themselves:
   - the period;
   - any KPI, by clicking its name;
   - the comparison, against the account average or the previous period;
   - the sort order, and the table view.

## Rules

- Never add up cards to get a total. The report's figures come from the platform's account total for the period.
- A missing value is unavailable, not zero. A creative absent from the previous period has no change.
- Do not call an ad fatigued without its age and its daily trend. Use `get_creative_trends` for that.
- When the person selects creatives and asks for an analysis, call `show_creatives` before judging a visual.
- Change nothing in the account from this report. To pause or change budgets, use the cockpit's preview and confirmation.
