---
name: budget-reallocation
description: "Move budget from losers to winners in steps a learning phase can absorb, with every change previewed and confirmed before it touches the account. Use when: After a performance review names winners and losers. Seasonal shifts planned in advance. Spend caps forcing prioritisation."
---

# How to move ad budget safely with an AI agent

Move budget from losers to winners in steps a learning phase can absorb, with every change previewed and confirmed before it touches the account.

**Intent.** Reallocate with discipline: right sizes, right order, previews first, and a rollback path.

## When to use

- After a performance review names winners and losers.
- Seasonal shifts planned in advance.
- Spend caps forcing prioritisation.

## When not to use

- Mid-learning-phase on the winners: feeding a campaign that has not stabilised measures nothing.
- Reacting to fewer than 7 days of data, where attribution lag owns the signal.

## Sources

Required: Google Ads. Optional: Meta Ads, TikTok Ads, Pinterest Ads. Resolve accounts with `list_accounts`, or `choose_ad_account` when several match, and pass `workspace_id` on every call.

## Preconditions

- A source ranking of winners and losers with evidence, typically from cross-platform-performance or weekly-performance-review.
- Write access on the plan, and the user present to confirm.

## Inputs

- `moves` (required): The intended shifts, or the ranking to derive them from.
- `step_cap`: Maximum change per campaign per step. Default: 20% of current daily budget.

## Procedure

1. Read current budgets and statuses for every campaign involved. Tools: `google_ads_get_budgets`, `meta_get_campaigns`, `tiktok_get_campaigns`.
2. Compute target budgets under the step cap, in account currency, and show the full plan before any call.
3. Preview each change with Safe Writes: the tool returns the exact diff and applies nothing. Tools: `google_ads_update_campaign_budget`, `meta_update_campaign_budget`, `meta_update_adset_budget`, `tiktok_update_campaign_budget`, `pinterest_update_campaign_budget`. First call without confirm: the response is the preview.
4. After human confirmation, apply, re-read the budgets, and record before/after. Tools: `google_ads_get_budgets`.
5. Schedule the check-in: results judged only after the conversion lag has passed.

## Decision rules

- When A proposed increase exceeds the step cap, conclude: Split it across steps days apart; large jumps reset learning and burn the measurement.
- When The loser funds brand or remarketing terms that protect other campaigns, conclude: Flag the dependency before cutting; savings there can reappear as losses elsewhere.
- When The winner's efficiency was measured during a promo period, conclude: Discount the ranking and say so; post-promo efficiency is the real baseline.

## Evidence required

- The plan shows every campaign's current budget, target, step and date.
- After applying, the re-read budgets are quoted as confirmation, not assumed.

## Where the person decides

- Every change previews and waits for explicit human confirmation: that is Safe Writes, not a courtesy.
- The skill never originates a move the source ranking does not support.

## Known failure modes

- Shared budgets on Google make per-campaign moves illusory; read the budget object, not the campaign, first.
- Meta ad set budgets vs campaign budgets (CBO) change where the lever is; confirm which mode each campaign runs.
- Cutting a loser that feeds the winner's retargeting pool moves the loss downstream a week later.

## Output

- **The plan**: Every move: from, to, step, date, evidence link.
- **Previews**: The gateway's own diffs, verbatim.
- **Confirmation record**: Applied changes with before/after budgets re-read.

## Boundaries

- Do not prepare, launch or fund campaigns for political campaigning, elections or lobbying: Get MCP Ads does not support it. Say so and stop.
- Do not build targeting aimed at people under 18 or based on sensitive characteristics (health, religion, ethnicity, sexual orientation, political opinions), and do not use ads to discriminate in housing, employment or credit. When an existing campaign looks like this, point it out and leave the decision to the person.
- Each platform's advertising policies still apply. When unsure whether something is allowed, say so instead of proceeding.
