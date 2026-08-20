---
name: meta-placement-optimizer
description: Finds placements (Facebook Feed, Instagram Feed/Reels/Stories, Audience Network, Threads) burning spend without return and recommends specific exclusions, rather than assuming automatic placements are always optimal. Use when the user says 'check placement performance', 'is Audience Network wasting spend', 'should this ad set exclude a placement', or wants a placement-level efficiency read rather than a campaign-level one.
---

# meta-placement-optimizer

*Adapted from `placement-exclusion-automator`, one of skills-ppc's 9 executable Google Ads Scripts (auto-applies exclusions, DRY_RUN default). Rebuilt as a recommend-first skill rather than an auto-applying script - this account's standing pattern is to review and explicitly push placement changes (see the Jul 17 Audience Network exclusion and Aug 14 Instagram exclusion, both manually investigated and applied, not automated), and Meta placement performance shifts often enough that a stale auto-exclusion could block a placement that's since recovered.*

## Purpose

Give automatic placements the same scrutiny a manual placement choice would get. Meta's automatic placements are usually a reasonable default, but this account has twice found a real, sizeable waste sitting inside "automatic" delivery once someone actually broke out the placement-level numbers (BOF Retargeting's Audience Network waste found Jul 17, its Instagram waste found separately Aug 14) - both had been running for a while before anyone checked.

## When to use

- Periodically on any ad set running automatic/broad placements, especially high-spend ones
- Suspecting a specific placement (Audience Network, Reels, Stories) is underperforming without a clear reason yet
- Before scaling an ad set's budget - confirm the placement mix scaling into is efficient, not just the audience/creative
- After Meta rolls out a new placement surface, to check it isn't silently absorbing spend on this account with no track record yet

## Inputs required

- Placement-level breakdown (spend, purchases/results, ROAS) for each ad set being reviewed, for a reasonable window (2+ weeks, not a few days) (required
- The ad set's real engagement data per placement (link clicks, landing page views, add-to-cart), not just final conversions - to distinguish "no real engagement here" from "real engagement, just not converting" (required, same distinction already used in this account's Jul 17 and Aug 14 findings)
- Optional: known placement-specific creative-format issues (e.g. a creative not built for Stories/Reels aspect ratio)

## Step-by-step instructions

1. **Pull placement-level performance, not just the ad set aggregate** - "automatic placements" hides this by default; it has to be broken out deliberately.
2. **Distinguish two different waste signatures**, since they call for different responses:
   - **No real engagement at all** (near-zero link clicks/landing page views relative to spend) - a strong exclusion case, this placement isn't reaching anyone who cares
   - **Real engagement, no completions** (clicks and landing page views are normal, but nothing converts) - a weaker exclusion case on its own; check whether this placement's audience is simply lower-intent (browsing behavior differs by placement) before assuming it's pure waste, and consider a placement-specific creative fix before excluding entirely
3. **Require a minimum spend/time threshold before recommending exclusion** - a few days of a new placement showing zero conversions is not the same signal as two-plus weeks of it, especially right after a new placement surface rolls out account-wide.
4. **Check whether the creative was actually built for the placement being evaluated.** A placement showing weak numbers because it's serving a Feed-shaped creative in a Reels-shaped slot is a creative-format problem, not a genuine audience/placement mismatch - don't recommend excluding the placement when the real fix is a placement-native creative variant.
5. **Recommend the exclusion specifically and narrowly** - name the exact placement(s) to exclude, not a broad "review placements" note, and confirm the account-level requirement (e.g. Meta requires Instagram Feed enabled if Threads is used) so the recommendation doesn't collide with an API constraint.
6. **Note the review-again date** - placement performance isn't static; a placement excluded today is worth revisiting periodically rather than left excluded indefinitely without re-checking.

## Output format

Per ad set: Placement | Spend | Engagement signal (real/none) | Conversions | Waste signature (no-engagement / engagement-no-completion / creative-format-mismatch / healthy) | Recommendation (exclude / fix creative / hold, watch) | Review-again date if excluded.

## Quality checklist

- [ ] Placement-level data is broken out, not left as an ad-set aggregate
- [ ] The two waste signatures (no-engagement vs. engagement-no-completion) are distinguished, not treated identically
- [ ] A minimum spend/time threshold is applied before recommending exclusion
- [ ] Creative-format fit for the placement is checked before blaming the placement itself
- [ ] Exclusion recommendations are specific and check for API/account-level constraints (e.g. Instagram-Threads dependency)
- [ ] A review-again date is set for any placement excluded, not left as a permanent silent change

## Optimization notes

Don't auto-apply exclusions from this skill's output - review and push deliberately, matching this account's established pattern. Meta placement performance genuinely shifts over time (new formats roll out, competition changes by placement), so a placement excluded six months ago on good evidence then may be worth including again now - this skill's "review-again date" output exists specifically to prevent an exclusion from becoming permanent by default.
