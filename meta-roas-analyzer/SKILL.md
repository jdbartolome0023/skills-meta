---
name: meta-roas-analyzer
description: Shows where the Meta account actually makes money, using real revenue and category margins rather than platform-reported conversion value. Use when the user says 'real ROAS on Meta', 'which campaigns are actually profitable', 'profitability check', 'is this campaign making money', or wants a margin-adjusted read of Meta performance rather than a raw platform number.
---

# meta-roas-analyzer

*Adapted from `roas-analyzer` in the 35 PPC Skills set by Vicky Lalwani (Google Ads), rebuilt around real order data and category margins instead of Google's conversion-value column - necessary on Meta specifically because platform-reported value is a common overstatement point (see `meta-attribution-mapper`).*

## Purpose

Turn platform ROAS into real profit. A campaign can show a strong platform ROAS while running a real loss once margin and true attribution are applied - this account has hit that exact pattern multiple times (Compost, Gas Cylinders, Heating Oil). This skill produces the real number every time performance or budget decisions are on the table, instead of re-deriving the method from scratch each time.

## When to use

- Deciding whether to scale, hold, or cut a campaign's budget
- Building a weekly/monthly performance report
- Ciaran (or any stakeholder) asks "is this actually working"
- Before any reallocation between campaigns
- Comparing Meta's real return against Google's, for the same category

## Inputs required

- Meta Ads insights (spend, platform-reported purchases/value) by campaign/ad set, for the period (required)
- Real order data (revenue, product/category, order date) for the same period, ideally with attribution/source tagging (required)
- Category-level gross margin % (required - ask for it if not supplied, don't assume a flat margin across categories)
- Optional: known tracking-gap context (see `meta-attribution-mapper`) if a real-vs-platform gap is already quantified

## Step-by-step instructions

1. **Pull platform spend and reported value** by campaign/ad set for the period.
2. **Pull real revenue for the same period**, matched to campaign/category wherever the order data allows (coupon codes, UTM tags, product category, or a fingerprint match on order value + item count when direct attribution is missing - state the match rate, don't silently assume 100% coverage).
3. **Apply the real category margin**, not platform ROAS, to get real gross profit: `real revenue × margin % - spend = real profit`.
4. **Flag the confidence level of each number explicitly.** Orders with direct attribution (coupon/UTM match) are high-confidence; fingerprint-matched or unmatched-but-plausible orders are lower-confidence - state both a verified floor and an optimistic ceiling when attribution is incomplete, same standard as `meta-attribution-mapper`.
5. **Compare real ROAS against platform ROAS explicitly** and name the gap - this is often the single most important line in the output, since it's what stops a stakeholder from reading platform numbers as gospel.
6. **Rank campaigns/categories by real profit, not platform ROAS or spend.** A campaign with modest platform ROAS but strong real margin can outrank a "10x ROAS" campaign selling a thin-margin product.
7. **Call out the specific action implied**: which campaigns are safe to scale on real numbers, which need a margin-aware budget cut even though platform ROAS looks fine, and which are genuinely unclear pending better attribution data.

## Output format

A table: Campaign/Category | Spend | Real Revenue (confidence: verified/estimated) | Margin % | Real Profit | Platform ROAS | Real ROAS | Recommendation. Plus one line stating the overall real-vs-platform gap for the account.

## Quality checklist

- [ ] Real revenue is pulled from actual order data, not platform-reported conversion value
- [ ] Margin % is category-specific, not a flat blended guess
- [ ] Attribution confidence (verified vs estimated) is stated per line, not implied as 100%
- [ ] Real ROAS and platform ROAS are shown side by side, with the gap named
- [ ] Ranking is by real profit, not platform ROAS
- [ ] Recommendations distinguish "safe to scale," "cut despite good platform ROAS," and "unclear, needs better attribution" as three different categories

## Optimization notes

The gap between platform and real ROAS isn't static - it moves with consent rates, CAPI coverage, and the order-matching rate, so a real-ROAS read from three weeks ago can already be stale. Re-run this before any budget decision rather than trusting a cached number. When margin data is genuinely unavailable for a category, say so explicitly and hold the recommendation rather than guessing a margin - a wrong margin assumption is worse than an honest "pending."
