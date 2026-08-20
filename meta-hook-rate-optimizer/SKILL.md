---
name: meta-hook-rate-optimizer
description: Lifts hook rate / thumb-stop ratio on Meta ads that underperform for their placement and format - Meta's real equivalent to Google's click-through rate as the leading creative-health signal. Use when the user says 'improve CTR on Meta', 'hook rate is low', 'thumb-stop ratio', 'people are scrolling past this ad', or wants a creative-specific fix rather than a targeting or bid change.
---

# meta-hook-rate-optimizer

*Adapted from `ctr-optimizer` in the 35 PPC Skills set by Vicky Lalwani (Google Ads) - rebuilt around hook rate/thumb-stop ratio (the first 3 seconds of video, or the first glance at a static image) as the actual leading signal on Meta, since Meta traffic is interrupted-scroll, not active-search, so CTR alone under-explains why an ad isn't stopping the scroll in the first place.*

## Purpose

Diagnose and fix weak stop-the-scroll performance specifically - the Meta equivalent of Google's CTR-vs-position problem, but centered on the first-impression moment (the hook) rather than headline relevance to a typed query, since Meta visitors never typed anything that signals intent.

## When to use

- CTR or hook rate is below the ad set's other creatives, or below account benchmark for the placement
- A new creative launched and needs a fast read on whether the hook is working before committing more spend to it
- Frequency is climbing and CTR is dropping together - checking whether this is fatigue or the hook was never that strong
- Comparing two creative angles to decide which earns more spend

## Inputs required

- The creative(s): video (with the first 3 seconds specifically) or static image, plus primary text (required)
- Hook rate / 3-second video views as a % of impressions, or CTR if hook-rate data isn't available (required)
- Placement breakdown (Feed, Stories, Reels) (required - hook expectations differ meaningfully by placement)
- Optional: frequency trend, to distinguish fatigue from a weak original hook

## Step-by-step instructions

1. **Isolate the hook specifically** - for video, the first 3 seconds only; for static image, what's visible before any scroll/tap. This is the actual decision point, not the ad as a whole.
2. **Match hook style to placement.** Feed tolerates a slightly slower build; Stories and Reels are unforgiving - if the hook doesn't land in literally the first frame or first line, the scroll continues. A single creative repurposed unchanged across all three placements is a common, fixable cause of placement-specific hook-rate weakness.
3. **Check whether the hook creates pattern interrupt or blends in.** Native-feeling but visually unremarkable content often underperforms content that looks different from the organic posts around it - motion, text overlay, an unexpected first frame, a direct address to camera are all pattern-interrupt levers worth testing distinctly, not just producing more polished versions of the same static-product-photo hook.
4. **Distinguish fatigue from a weak original hook.** Pull the trend: a hook rate that was strong and has declined as frequency climbed is fatigue (needs a new hook, not a "better" version of the same one); a hook rate that was never strong from launch points to the hook concept itself, not overexposure.
5. **Recommend genuinely distinct hook variants to test**, not minor edits of the same idea - different opening line, different first visual, different pattern-interrupt mechanism. Coordinate with `meta-creative-writer`'s angle-generation approach (problem-agitation, social proof, before-after, curiosity) rather than iterating cosmetically on one angle.
6. **Set the specific metric and threshold for judging the test** - hook rate/3-second-view rate first, since that's the leading indicator; full-funnel conversion as the real success measure, since a hook can win attention without earning a click that converts.

## Output format

Per ad: hook rate (or CTR) vs. benchmark/other ad set creatives | placement breakdown | fatigue vs. weak-hook diagnosis | recommended new hook angle(s) to test, genuinely distinct from the current one | the metric and threshold to judge the test by.

## Quality checklist

- [ ] The hook specifically (first 3 seconds / first glance) is isolated from the ad as a whole
- [ ] Placement-specific hook performance is checked, not just an account-wide average
- [ ] Fatigue (declining hook rate + rising frequency) is distinguished from a hook that was never strong
- [ ] Recommended variants are genuinely distinct angles, not minor edits of the same concept
- [ ] The judging metric is hook rate as the leading signal, with full-funnel conversion as the real success measure

## Optimization notes

A high hook rate that doesn't convert isn't a failure of this skill's job - it did its job (earning attention), and the funnel handoff (landing page, offer, conversion rate ranking) is a separate diagnosis, covered by `meta-diagnostic-ranking-fixer` and `meta-message-match-checker`. Don't let a weak full-funnel result get blamed on the hook if the hook rate itself was genuinely strong.
