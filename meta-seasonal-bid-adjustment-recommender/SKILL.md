---
name: meta-seasonal-bid-adjustment-recommender
description: Recommends bid, budget, and creative-timing adjustments ahead of known seasonal demand shifts, based on the business's actual historical pattern rather than generic calendar assumptions. Use when the user says 'prep for heating season', 'seasonal budget plan', 'when should we scale this back up', or is planning ahead of a known demand swing rather than reacting to one already underway.
---

# meta-seasonal-bid-adjustment-recommender

*Adapted from `seasonal-bid-adjustment-recommender`, one of skills-ppc's 9 executable Google Ads Scripts (report-only). Rebuilt as a skill - the value is the seasonal-timing analysis and recommendation, which applies identically in concept to Meta as to Google, just executed through the account's live Meta data instead of a native Google Ads Script.*

## Purpose

Turn a known, recurring seasonal pattern into a specific, dated action plan - when to start scaling budget up or down, by how much, and what creative needs to be ready before demand arrives - instead of reacting to the season after it's already changed spend efficiency. This account runs an explicitly seasonal business (heating oil, firewood, gas cylinders all have real winter/summer demand swings) with a real September heating-season ramp-up already planned; this skill is what should drive that plan's specifics.

## When to use

- Ahead of a known seasonal transition (heating season ramp-up, summer BBQ/gas season, off-season wind-down)
- Building next quarter's budget plan
- Deciding how early to start scaling a seasonal campaign back up, and how fast
- Comparing this year's actual seasonal pattern against last year's to catch a shift in timing

## Inputs required

- At least one prior year (or, at minimum, this year's own off-season-to-peak transition) of spend/conversion/ROAS data by campaign, by week (required - a single season's data can't distinguish a real pattern from a one-off)
- The category's real margin, to convert seasonal volume swings into a real-profit-based ramp plan, not just a spend plan (required)
- Any known non-seasonal factors that could confound the pattern (a pricing change, a stockout, a tracking gap during the comparison window) (required to flag, not necessarily to have resolved)

## Step-by-step instructions

1. **Establish the real seasonal pattern from this business's own data first**, not a generic calendar assumption - pull the actual week-by-week volume/ROAS trend across the available history for each seasonal category.
2. **Identify the actual inflection points**, not calendar-round numbers - if real demand starts climbing in early September rather than "September 1," the ramp plan should start there, not on an arbitrary date.
3. **Recommend a staged ramp, not a single jump** - same overscale-collapse risk already established in this account on both Google and Meta (Compost's Jul 8 2x scale-up, Firewood B2C's Aug 4 60% raise both collapsed delivery efficiency). A seasonal ramp should move in the same conservative 30-50% per-step range unless the campaign already has a track record at the target budget from a prior season.
4. **Flag the creative-readiness requirement explicitly** - a seasonal ramp with stale, single-creative ad sets. Check ad set creative count and freshness before recommending a budget increase; a bigger budget on a fatigued or single-creative ad set will convert worse than the same budget with fresh creative, undermining the case for the ramp before it's even tested.
5. **Give both directions**: the ramp-up plan ahead of peak season, and the wind-down plan ahead of off-season - both with dated milestones, not just one direction.
6. **Cross-check against the same category's seasonal pattern on Google Ads for the same business**, if available - a genuine demand-driven seasonal shift should show on both channels; a pattern only visible on one channel points to a channel-specific cause (budget/creative/tracking) rather than real seasonality, and shouldn't be planned around as if it were.

## Output format

A dated ramp plan per seasonal category: Current state | Historical inflection point (from real data, not calendar) | Staged budget targets with dates | Creative-readiness check (pass/fail, what's needed) | Wind-down trigger and plan for the other end of the season.

## Quality checklist

- [ ] The seasonal pattern is derived from this business's own real historical data, not a generic assumption
- [ ] Inflection points are dated from actual demand shift, not a round calendar date
- [ ] The ramp is staged (30-50% steps), not a single jump to target budget
- [ ] Creative readiness is checked and required before the ramp, not assumed
- [ ] Both ramp-up and wind-down directions are covered
- [ ] The pattern is cross-checked against the same category's Google Ads seasonal data where available

## Optimization notes

The biggest risk with seasonal ramps on Meta specifically isn't underspending during peak season - it's scaling too fast and tripping the same delivery-efficiency collapse this account has already hit twice. A seasonal plan that starts the ramp a week earlier at a smaller step size beats one that waits for peak season to be obviously underway and then jumps straight to target budget.
