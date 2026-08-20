---
name: meta-diagnostic-ranking-fixer
description: Diagnoses why an ad's quality_ranking, engagement_rate_ranking, or conversion_rate_ranking is below average, and gives the specific creative/targeting/landing-page change to fix it. Use when the user says 'why is this ad ranked below average', 'fix Meta ad quality ranking', 'diagnostic rankings', or wants a specific fix rather than a general 'refresh the creative' recommendation.
---

# meta-diagnostic-ranking-fixer

*Adapted from `quality-score-fixer` in the 35 PPC Skills set by Vicky Lalwani (Google Ads) - rebuilt around Meta's own three diagnostic rankings (`quality_ranking`, `engagement_rate_ranking`, `conversion_rate_ranking`), which are Meta's direct structural equivalent to Google's Quality Score components, but diagnose and fix differently since they're ad-level rankings, not keyword-level.*

## Purpose

Turn a below-average diagnostic ranking into a specific fix, the same way `quality-score-fixer` does for Google's QS components - instead of a generic "the creative is fatigued, refresh it" response that doesn't identify which specific ranking is weak or why. `meta-ads-auditor-pro` already pulls these three rankings as part of a broader audit; this skill goes deep on just this metric once a weak ranking is found.

## When to use

- An ad shows below average on one or more of the three diagnostic rankings
- CPMs are rising or delivery is weakening without an obvious frequency/budget cause
- Before writing new creative - to diagnose what specifically was wrong with the old creative, not just replace it blind
- Comparing two ads with similar spend but different rankings, to understand why

## Inputs required

- The ad's three diagnostic rankings via the Ads API: `quality_ranking`, `engagement_rate_ranking`, `conversion_rate_ranking` (required - these are Meta-reported relative-to-competing-ads rankings, not raw metrics)
- The ad's creative (copy, image/video, CTA) and landing page (required)
- Placement mix the ad is running in (required - a ranking issue can be placement-specific)

## Step-by-step instructions

1. **Pull all three rankings, not just one** - they diagnose different things and a fix for one won't necessarily help another:
   - `quality_ranking` below average: perceived ad quality relative to competing ads for the same audience - usually a creative-quality problem (low production value, excessive text on image, feels like an ad rather than native content)
   - `engagement_rate_ranking` below average: the ad isn't earning engagement (likes/comments/shares/clicks) relative to competitors - usually a hook or relevance problem, the content isn't stopping the scroll or doesn't feel relevant to this specific audience
   - `conversion_rate_ranking` below average: engagement is fine but it's not converting relative to competitors - point to the landing page or the offer, not the creative (run `meta-message-match-checker` and `meta-lp-cro-auditor` before assuming a creative fix will help here)
2. **Match the fix to the specific weak ranking** - don't apply a creative rewrite to fix a conversion-rate-ranking problem that's actually a landing page issue, and don't chase a landing-page fix for a quality_ranking problem that's actually about the creative's production quality or on-image text density.
3. **Check if the weak ranking is placement-specific** - an ad can rank fine in Feed but poorly in Stories/Reels if the creative wasn't built for that aspect ratio/format; check placement-level ranking data before rewriting the whole ad when only one placement is underperforming.
4. **Cross-reference against frequency and creative age** - a ranking that was fine and has recently dropped, with frequency climbing over the same window, points to fatigue (see `meta-hook-rate-optimizer`) rather than a fundamentally weak original creative.
5. **Give the specific change, not a general direction** - "reduce on-image text, the current creative has roughly 30% text coverage which likely hurts quality_ranking" beats "improve the creative quality."

## Output format

Per ad: the three rankings (average/below average, flagged) | Which ranking(s) are weak | The specific diagnosed cause | The specific fix, matched to the weak ranking | Whether the issue is placement-specific.

## Quality checklist

- [ ] All three rankings are pulled and reported, not just the one that prompted the check
- [ ] The fix is matched to the specific weak ranking (creative for quality/engagement, landing page for conversion-rate)
- [ ] Placement-specific rankings are checked before recommending a full creative rewrite
- [ ] Fatigue (rising frequency + declining ranking together) is distinguished from a fundamentally weak original creative
- [ ] The fix is specific and actionable, not a general "improve the creative" statement

## Optimization notes

The conversion_rate_ranking is the one most often misdiagnosed as a creative problem when it's actually the landing page - always rule out message match and page friction before rewriting an ad that's engaging fine but not converting. These rankings are relative to competing ads for the same audience, so a below-average ranking can also shift purely because competition in the auction changed, not because anything about this ad got worse - check trend, not just the current snapshot.
