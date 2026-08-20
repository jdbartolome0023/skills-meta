---
name: meta-lp-cro-auditor
description: Diagnoses why a landing page underconverts for Meta traffic specifically - mobile rendering, load speed, trust signals scaled to funnel stage, and friction points a search-traffic CRO audit would miss. Use when the user says 'why isn't this page converting Meta traffic', 'CRO audit for Meta', 'this page works for Google but not Meta', or wants a conversion-rate diagnosis beyond message match alone.
---

# meta-lp-cro-auditor

*Adapted from `lp-cro-auditor` in the 35 PPC Skills set by Vicky Lalwani (Google Ads), weighted toward the specific friction points that hit cold, mobile, scroll-interrupted Meta traffic harder than active-intent search traffic.*

## Purpose

Go beyond message match (see `meta-message-match-checker`) to diagnose the structural and experiential reasons a page underconverts specifically for Meta-sourced visitors - who arrive with less patience, less pre-formed intent, and overwhelmingly on mobile, compared to a Google Search visitor who typed the query themselves.

## When to use

- Message match is confirmed clean but conversion rate is still weak
- A page performs differently for Meta traffic than for Google traffic on the same product
- Before scaling budget into a page that hasn't been stress-tested for conversion friction
- Mobile-specific conversion rate looks notably worse than desktop

## Inputs required

- The landing page URL and, ideally, a mobile screenshot/recording of the real user path (required)
- Conversion rate by device, if available (required to confirm a mobile-specific problem)
- The funnel stage this traffic represents (cold prospecting vs warm retargeting) (required - changes how much friction is tolerable)
- Optional: session recordings, scroll-depth data, page speed test results

## Step-by-step instructions

1. **Test load speed on mobile specifically, on a throttled connection**, not just desktop. Meta traffic has near-zero patience for a slow load compared to search traffic - a page that "loads fine" on office wifi may be losing most cold-traffic visitors before it renders.
2. **Check the above-the-fold mobile experience first** - what's visible without scrolling, on a real phone screen size, not a desktop browser resized. If the offer/value prop isn't visible immediately, cold Meta traffic bounces before scrolling to find it.
3. **Count the friction steps to conversion** - every additional field, click, or page between landing and completing the goal. Cold traffic tolerates far fewer steps than warm/retargeting traffic; scale the acceptable friction to the funnel stage explicitly.
4. **Check for navigation/exit paths that let traffic wander off-goal** - a full site nav bar, unrelated product recommendations, or outbound links above the conversion point all cost more on Meta traffic than search traffic, since the visitor didn't arrive with a specific destination already in mind the way a search click implies.
5. **Check trust signals are present and match the funnel stage** - cold traffic needs visible proof (reviews, security badges, clear return/delivery policy) before it will convert; warm retargeting traffic already has some trust and can convert with less.
6. **Check the CTA is singular and unambiguous** - one primary action, visually dominant, not competing with secondary CTAs of similar visual weight.
7. **Rank findings by expected impact**, not just by what's easiest to fix - a slow mobile load speed usually costs more conversion than a suboptimal button color, even though the button is the easier fix.

## Output format

A ranked list: Issue | Evidence (specific, not general impression) | Estimated impact | Funnel-stage relevance | Fix. Ordered by impact, not ease.

## Quality checklist

- [ ] Load speed is tested on mobile, throttled, not just desktop
- [ ] Above-the-fold content is assessed on real mobile screen dimensions
- [ ] Friction-step count is scaled against the funnel stage (cold vs warm), not judged against a fixed standard
- [ ] Trust signals are checked against what the specific funnel stage actually needs
- [ ] Findings are ranked by estimated impact, not listed by ease of fix

## Optimization notes

A page can pass every search-traffic CRO checklist and still fail Meta traffic specifically, because the two traffic types arrive with fundamentally different intent and patience. Always run this alongside `meta-message-match-checker`, not instead of it - a page can have zero message mismatch and still lose visitors purely on mobile friction.
