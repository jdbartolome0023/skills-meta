---
name: meta-bid-strategy-advisor
description: Matches Meta bid strategy (lowest cost, cost cap, bid cap, ROAS floor) to the ad set's goal, conversion volume, and maturity. Use when the user says 'what bid strategy should this use', 'switch to cost cap', 'set a ROAS floor', 'is this ad set ready for value-based bidding', or wants a structured bid-strategy review rather than a reactive one-off change.
---

# meta-bid-strategy-advisor

*Adapted from `bid-strategy-advisor` in the 35 PPC Skills set by Vicky Lalwani (Google Ads), rebuilt for Meta's bid-strategy set (lowest cost / cost cap / bid cap / ROAS floor) and its conversion-volume thresholds for exiting learning, which differ structurally from Google's tCPA/tROAS/Maximize Conversions options.*

## Purpose

Give a structured, repeatable answer to "what bid strategy should this ad set run" instead of a reactive one-off decision made only when something's already gone wrong. This account has made every Meta bid-strategy change so far reactively (Advantage+ toggles enabled/reverted, no systematic review of lowest-cost-vs-cost-cap fit) - this skill makes it a deliberate check.

## When to use

- Launching a new ad set and deciding its starting bid strategy
- An ad set has enough conversion volume that its current strategy might no longer fit
- Considering value-based bidding (ROAS floor) on an ad set currently optimizing for volume
- Performance looks capped and the cause might be bid strategy, not budget or creative

## Inputs required

- Current bid strategy and any bid/cost cap or ROAS floor set (required)
- Conversion volume over the last 2-4 weeks (required - Meta's own guidance is roughly 50 optimization events/week per ad set to exit learning cleanly)
- Real profit margin for the product/category, if considering a ROAS floor (required for that decision specifically)
- Optional: account-wide learning-phase history (has this ad set previously struggled to exit learning at a given budget/strategy)

## Step-by-step instructions

1. **Check conversion volume against the learning-phase threshold first.** An ad set without roughly 50 optimization events/week doesn't have the signal for a tight bid constraint (cost cap, bid cap, or ROAS floor) to work - recommend lowest-cost-without-cap until volume is there, regardless of what the account "wants" to optimize toward.
2. **Match strategy to goal, not just volume:**
   - Lowest cost, no cap: default for new/low-volume ad sets, maximizes learning speed
   - Cost cap: once volume is real and there's a genuine CPA ceiling the business needs to hold
   - Bid cap: rarely the right default - only when a very specific per-event cost ceiling matters more than volume, and the account can tolerate underspend
   - ROAS floor (value-based / minimum-ROAS bidding): only once purchase-value signal is both high-volume AND trustworthy (see `meta-attribution-mapper` - a ROAS floor optimizing against a platform-inflated value number will bid toward the wrong signal)
3. **If a ROAS floor is being considered, sanity-check the floor value against real margin**, not platform-reported value - a floor set against inflated platform numbers will systematically underbid on genuinely profitable traffic.
4. **Check for a graduation-then-regression pattern before recommending a change.** This account has hit this exact sequence twice (Composite Decking, Sand+Stones-adjacent cases): switch to a tighter strategy on promising early volume, then a thin second week collapses the read. Require a full 2+ weeks of stable volume before tightening the strategy, not just the first good week.
5. **State the specific trigger for the NEXT review**, not just the current recommendation - e.g. "revisit cost cap once this ad set clears 50 conversions/week for 2 consecutive weeks."

## Output format

A single recommendation: current strategy | recommended strategy | why (volume/goal/margin fit) | specific numeric trigger for the next review. If no change is recommended, say so explicitly with the reason (usually: not enough volume yet).

## Quality checklist

- [ ] Conversion volume vs. the ~50/week learning-phase threshold is checked before recommending any tightened strategy
- [ ] A ROAS floor, if recommended, is checked against real margin, not platform-reported value
- [ ] The recommendation requires 2+ weeks of stable volume before tightening, not one good week
- [ ] A specific numeric trigger for the next review is stated, not a vague "revisit later"
- [ ] "No change, not enough volume yet" is a valid and explicitly stated output, not skipped

## Optimization notes

Tightening a bid strategy too early is a more common and more expensive mistake than leaving one loose too long - a premature cost cap or ROAS floor starves the ad set of the very volume it needed to earn a tighter constraint. When in doubt, hold at lowest-cost-without-cap longer than feels comfortable.
