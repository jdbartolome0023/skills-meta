---
name: meta-budget-allocator
description: Recommends where Meta budget should move across campaigns/ad sets, within an approved total envelope, based on real profitability and delivery constraints. Use when the user says 'reallocate Meta budget', 'where should this budget go', 'is this campaign budget-capped or rank-capped', 'scale this and cut that', or wants a budget-move recommendation rather than a raw performance report.
---

# meta-budget-allocator

*Adapted from `budget-allocator` in the 35 PPC Skills set by Vicky Lalwani (Google Ads), rebuilt for Meta's ABO/CBO mechanics and delivery signals (frequency, learning phase) instead of Google's impression-share lost-to-budget/lost-to-rank split, which has no Meta equivalent.*

## Purpose

Turn a set of campaign performance numbers into a specific, envelope-respecting budget move - which ad sets are capped and could use more, which are wasting spend at their current level, and exactly how much to shift. This account has manually rebuilt this logic three times already (Jul 28, Aug 4, Aug 19 reallocations); this skill standardizes it.

## When to use

- Deciding whether to raise or cut a campaign/ad set's daily budget
- A campaign looks budget-constrained (spending its full budget every day, still converting well) or budget-wasted (spending its full budget with poor real return)
- Rebalancing within an approved total spend envelope without needing new sign-off
- After a real-ROAS read (see `meta-roas-analyzer`) surfaces a profitability gap between campaigns

## Inputs required

- Current budgets and real spend by campaign/ad set (required)
- The approved total daily/monthly envelope (required - confirm this explicitly, don't assume current spend = the ceiline)
- Real profit by campaign/ad set, ideally from `meta-roas-analyzer` (required)
- Delivery signals: frequency trend, learning-phase status, whether the ad set is capping out on `reach` (required)
- Optional: known seasonality or a fixed campaign end date (e.g. a 2-week sale)

## Step-by-step instructions

1. **Confirm the envelope first.** State the approved total explicitly and whether this move needs new sign-off (net-zero shift within an already-approved envelope, same pattern this account already uses, typically doesn't) or whether it increases total spend (does).
2. **Classify each campaign/ad set as budget-capped or delivery-capped**, not just "performing well" or "performing poorly":
   - Budget-capped: spending its full daily budget consistently, real ROAS is healthy, more budget would likely convert at a similar rate
   - Delivery-capped: NOT spending its full budget even though it's live (audience too narrow, high frequency signaling saturation, stuck in learning) - more budget here won't help until the delivery constraint is fixed
   - Genuinely underperforming: spending its budget but real ROAS/profit doesn't support the current level, let alone more
3. **Use real profit, not platform ROAS, to rank candidates for more budget** - pull from `meta-roas-analyzer` rather than re-deriving.
4. **Size the move conservatively on a fresh scale-up.** This account has hit an overscale-collapse pattern twice already (Compost's Jul 8 2x scale, Firewood B2C's Aug 4 60% raise) - both times a large single-step increase collapsed delivery efficiency within days. Default to moving in the 30-50% range per step for anything without an established track record at the new level, not straight to the new target.
5. **Recommend the cut side with equal rigor** - don't just find where to add budget, name specifically what gets reduced to fund it, and confirm the cut candidate is genuinely low-value (not just currently under-delivering for a fixable reason like a broken ad).
6. **Set an explicit recheck date and what to look for** - budget-lost delivery easing, real ROAS holding at the new spend level, frequency/learning-phase status on the funded side. Flag the specific overscale-collapse risk if the move is large or the ad set has no track record at this budget before.

## Output format

A table: Campaign/Ad set | Current Budget | Classification (budget-capped/delivery-capped/underperforming) | Real Profit | Recommended Budget | Change | Rationale. Plus: total envelope impact (net-zero or net increase), and a recheck date with the specific signal to check.

## Quality checklist

- [ ] The approved envelope is stated explicitly, and whether this move needs sign-off
- [ ] Each line is classified budget-capped / delivery-capped / underperforming - not just ranked by ROAS
- [ ] Ranking for more budget uses real profit, not platform ROAS
- [ ] Scale-up size is conservative (30-50% range) for any ad set without a track record at the new level
- [ ] The cut side is named specifically, not left implicit
- [ ] A recheck date and the specific signal to look for are both stated

## Optimization notes

Delivery-capped campaigns are the most commonly misdiagnosed - a campaign not spending its full budget looks like an opportunity to just "let it run," but if the real cause is audience saturation or high frequency, more budget won't fix it and may make frequency worse. Diagnose the cap type before recommending the move, not after. A large step-change in budget resets an ad set's learning phase - factor that lag into how soon you expect the recheck to show a clean read.
