---
name: meta-dayparting-analyzer
description: Finds the days and hours where Meta spend converts efficiently versus where it wastes, and recommends ad-set scheduling and bid-adjustment changes so budget concentrates in the high-return windows. Use when the user says 'dayparting on Meta', 'ad schedule for Meta', 'is weekend spend wasted', 'what hours should this run', or wants a time-of-day/day-of-week performance read.
---

# meta-dayparting-analyzer

*Adapted from `dayparting-analyzer` in the 35 PPC Skills set by Vicky Lalwani (Google Ads) - the underlying analysis is channel-agnostic; the mechanism differs since Meta's ad-set-level scheduling only applies under specific bid-strategy conditions, unlike Google's campaign-level ad schedule with bid adjustments available broadly.*

## Purpose

Find real time-of-day/day-of-week performance patterns in Meta spend and recommend a scheduling or budget-pacing change - a lever this account has never used on Meta despite having it available, and despite the account's own Google Ads side already finding a real weekend-CPA pattern worth acting on.

## When to use

- Suspecting weekend or off-hours spend is less efficient than weekday/peak-hours spend
- Deciding whether to schedule an ad set to specific hours/days rather than run continuously
- Reviewing cost efficiency before scaling a campaign's budget
- Comparing against a known pattern already found on the Google Ads side of the same account, to check whether it holds on Meta too

## Inputs required

- Spend, conversions, and cost-per-result broken out by day of week and hour, for at least 2-3 weeks (required - a shorter window won't separate a real pattern from noise)
- Current bid strategy per ad set (required - Meta's ad-set scheduling is only available under a bid cap or cost cap strategy, not lowest-cost-without-cap; this constrains what's actually actionable)
- Optional: known business-hours constraints (e.g. a phone-order business that can't fulfill overnight)

## Step-by-step instructions

1. **Pull the day-of-week and hour-of-day breakdown** across at least 2-3 weeks - enough to distinguish a real pattern from a single unusual day.
2. **Check statistical thinness before concluding anything** - a day/hour with very little spend can show an extreme cost-per-result purely from small sample size, not a real pattern. Flag thin-data windows explicitly rather than recommending a schedule change based on them.
3. **Compare the real pattern found against the account's existing Google Ads dayparting findings for the same business**, if available - a genuine weekend/off-hours softness in real customer behavior should show up on both channels; a pattern that only appears on one channel is more likely a channel-specific delivery artifact than true demand seasonality.
4. **Check the bid strategy constraint before recommending ad-set scheduling** - Meta only allows dayparting under a bid cap or cost cap strategy. If the ad set runs lowest-cost-without-cap, the actionable lever is a manual budget/bid-cap change or a deliberate strategy switch (coordinate with `meta-bid-strategy-advisor`), not a direct schedule toggle.
5. **Recommend the lightest-touch fix first** - a bid adjustment or partial budget shift toward the high-return windows, before recommending a hard schedule cutoff that fully stops delivery during a window, since a hard cutoff also stops the algorithm's ability to learn from that window's traffic entirely.
6. **State the expected trade-off explicitly** - concentrating budget into fewer high-return hours can reduce total reach/volume even as efficiency improves; name this trade-off rather than presenting the recommendation as a free win.

## Output format

A day/hour performance table (cost-per-result, flagged for thin data where relevant) | Recommended action (bid adjustment, budget shift, or schedule change) | The bid-strategy prerequisite if scheduling is recommended | The expected trade-off.

## Quality checklist

- [ ] The analysis window is 2-3+ weeks, not a single-day or single-week read
- [ ] Thin-data windows are flagged explicitly, not treated with the same confidence as high-volume windows
- [ ] The finding is cross-checked against the same business's Google Ads dayparting pattern where available
- [ ] The bid-strategy prerequisite for Meta scheduling is checked before recommending a schedule change
- [ ] The lightest-touch fix (bid/budget shift) is recommended before a hard schedule cutoff
- [ ] The volume-vs-efficiency trade-off is stated explicitly, not omitted

## Optimization notes

Meta's algorithm is generally better at finding efficient delivery windows on its own than a manual schedule cutoff is at finding them for it - a hard schedule restriction is a blunter tool here than Google's more flexible ad-schedule-plus-bid-adjustment combination. Prefer nudging (bid/budget) over restricting (hard schedule) unless the inefficient window is severe and consistent across several weeks.
