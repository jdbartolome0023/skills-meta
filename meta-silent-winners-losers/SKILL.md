---
name: meta-silent-winners-losers
description: Surfaces overlooked ads, ad sets, or audience segments with strong real ROAS getting starved of budget, and quiet underperformers burning spend without anyone noticing because the account-level or campaign-level numbers look fine. Use when the user says 'find silent winners', 'what's underperforming that I haven't caught', 'anything hiding in the aggregate numbers', or before a budget reallocation to check for opportunities the headline metrics don't surface.
---

# meta-silent-winners-losers

*Adapted from `silent-winners-losers`, one of skills-ppc's 9 executable Google Ads Scripts (report-only). Rebuilt as a skill rather than a standalone script - the underlying value is the analysis, not unattended scheduling, and Meta has no native script-runner to make the "script" framing meaningful the way it does inside Google Ads.*

## Purpose

Find what the aggregate numbers hide. A campaign or ad set can look perfectly healthy at the level someone normally checks while a specific ad, audience segment, or sub-group inside it is either quietly overperforming (and starved of budget) or quietly bleeding spend (and never flagged because the parent number still looks fine). This account has found real examples of both patterns purely by accident during deeper investigations (Compost's Ad1/Ad2 delivery skew, Gas Cylinders B2C Canisters underperforming while B2B Canisters carries the campaign) - this skill looks for that pattern deliberately instead of waiting to trip over it.

## When to use

- Before any budget reallocation (see `meta-budget-allocator`) - to check for a starved winner one level below where the reallocation logic is looking
- Periodically as a standing check, alongside `meta-anomaly-detector`
- When account-level or campaign-level ROAS looks flat/unremarkable but something underneath might not be
- After adding a new ad or audience segment to an existing ad set, to check it isn't quietly dragging or carrying the group

## Inputs required

- Ad-level and, where relevant, audience-segment-level performance data within each ad set (required - this only works one level below wherever the reallocation decision is normally made)
- Real revenue/margin context if available, not just platform ROAS (see `meta-roas-analyzer`) - a "winner" on platform ROAS alone can still be a real loser
- The current budget/delivery split within each ad set (required to identify starvation, not just performance)

## Step-by-step instructions

1. **Go one level below wherever budget decisions are normally made.** If budget decisions happen at the ad-set level, look inside each ad set at the ad level; if ads are already the finest granularity being reviewed, look at placement or audience-segment breakdowns within each ad.
2. **Find silent winners**: an ad/segment with real ROAS meaningfully above its ad set's blended average, but receiving materially less than a proportional share of spend. Flag the specific gap - "Ad 2 gets 12% of spend but would need 40%+ of an even split to match its real ROAS if all delivery went proportionally to performance."
3. **Find silent losers**: an ad/segment with real ROAS meaningfully below its ad set's blended average, camouflaged because the parent ad set's total still looks acceptable. Distinguish a genuine loser from early learning-phase noise - require enough volume (real conversions, not just spend) before flagging, same threshold discipline as `meta-bid-strategy-advisor`.
4. **Check whether the imbalance is a delivery-algorithm artifact or a real signal.** Meta's own delivery system will sometimes correctly starve a genuinely weaker ad on its own - the finding here is specifically the CASES where delivery hasn't yet caught up to a real performance gap, or where a strong performer is capped by something other than the algorithm's own judgment (recently added, thin creative rotation, audience overlap with a sibling ad set).
5. **Rank findings by real-money impact**, not by percentage gap alone - a large percentage swing on tiny spend matters less than a smaller percentage swing on a meaningful budget.

## Output format

Two short ranked lists: Silent winners (ad/segment | real ROAS vs. ad set average | current spend share | recommended action) and Silent losers (same columns). Each entry states whether the imbalance looks like a genuine finding or likely algorithm-in-progress, so it's clear which need action now vs. which just need watching.

## Quality checklist

- [ ] The analysis goes one level below wherever budget decisions are normally reviewed
- [ ] Findings use real ROAS/profit, not platform-reported ROAS alone
- [ ] Silent losers require a minimum real-conversion volume before being flagged, not just low platform ROAS on thin data
- [ ] Each finding distinguishes "genuine signal" from "algorithm still catching up"
- [ ] Ranking is by real-money impact, not percentage gap alone

## Optimization notes

This is most valuable precisely when nothing else looks broken - it's built to catch the pattern that doesn't trigger `meta-anomaly-detector` (no sudden swing, just a persistent quiet imbalance) and that a campaign-level `meta-roas-analyzer` pass wouldn't isolate on its own. Run it as a deliberate, separate check, not just as a byproduct of another audit.
