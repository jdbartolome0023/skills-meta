---
name: meta-geo-exclusion-analyzer
description: Finds underperforming or fulfillment-mismatched geographies inside a Meta ad set's targeting and recommends specific exclusions or corrections. Use when the user says 'check geo performance on Meta', 'is this ad set targeting somewhere it shouldn't', 'exclude this county/region', or wants a targeting-vs-delivery-capability check for a geo-restricted product.
---

# meta-geo-exclusion-analyzer

*Adapted from `location-excluder`, one of skills-ppc's 9 executable Google Ads Scripts (auto-applies exclusions, DRY_RUN default). Rebuilt as a recommend-first skill covering both underperformance-based exclusion AND fulfillment-mismatch exclusion - the latter is a distinct, higher-stakes check this account's own `meta-ads-auditor-pro` (Step 2) already established as critical after finding a real live case (Heating Oil B2C targeting two counties with no delivery coverage, found and fixed Aug 14).*

## Purpose

Catch two different geo problems with the same check: locations that simply underperform (normal optimization), and locations that are targeted despite the business being unable to actually fulfill orders there (a structural error, not a performance issue - wastes 100% of spend in that geo by definition, regardless of how good the ad is). For a geo-restricted, delivery-based business like this one, the second case matters more and is easier to miss.

## When to use

- Setting up or reviewing targeting for any product with a real delivery-area limit
- After any change to the business's actual delivery/service area (a new county added, a delivery partner change)
- Periodically on any live geo-targeted ad set, not just at launch - targeting can drift from delivery reality over time without anyone changing it deliberately
- Reviewing underperformance in a geo-targeted campaign, to check whether it's a fulfillment mismatch before assuming it's a normal optimization problem

## Inputs required

- The ad set's live `targeting.geo_locations` (and any exclusions already set) (required)
- The business's actual current delivery/service area for this specific product - the real rate card or fulfillment capability, not just what the ad set's name implies (required - cross-check the primary source, don't infer from the ad set name)
- Geo-level performance breakdown (spend, conversions, real ROAS if available) for the targeted area (required for the underperformance-based check)

## Step-by-step instructions

1. **Check fulfillment mismatch first, before performance** - this is the higher-stakes, structural problem. Pull the ad set's live geo targeting and compare directly against the actual current delivery rate card for this specific product, not against what the ad set's name says or what a sibling campaign/ad set targets. Test the real order form or checkout for a genuinely restricted product if there's any doubt, the same way this account confirmed the Heating Oil case via the live order form's county dropdown.
2. **Don't assume consistency across products or channels** - this account's own history shows targeting can drift out of sync per-product even when a sibling ad set or the equivalent Google campaign is correctly scoped (Heating Oil B2C had drifted while B2B and the Google campaign for the same product hadn't) - check each ad set's live state independently, not by analogy to a sibling.
3. **If a fulfillment mismatch is found, fix it immediately as its own item** - this isn't a performance optimization to weigh against other priorities, it's wasted spend with zero possible return by definition. Flag it at the top of any output, ahead of the performance-based findings below.
4. **For the performance-based check**: pull real conversion/ROAS by geo within the correctly-scoped targeting area, and flag areas with a real, sustained underperformance pattern (not a single thin-data day) relative to the rest of the targeted area.
5. **Recommend exclusion (performance case) or correction (fulfillment case) specifically** - name the exact geo unit, and for a fulfillment mismatch, specify the corrected targeting scope to replace it with (matching the rate card exactly), not just "narrow the geo."
6. **Set a re-verification cadence, not a one-time check** - given this account's demonstrated pattern of geo-targeting drift happening silently over time, recommend this check be re-run periodically on any geo-restricted campaign, not treated as solved once fixed.

## Output format

Two sections, fulfillment-mismatch findings listed first regardless of dollar size: (1) Fulfillment mismatch: Ad set | Live targeting | Real delivery area | Gap | Corrected targeting to apply. (2) Performance-based: Ad set | Geo unit | Spend | Real ROAS | Recommendation (exclude/hold/watch).

## Quality checklist

- [ ] Fulfillment mismatch is checked first and reported first, ahead of performance findings
- [ ] The live targeting is compared against the actual current rate card/delivery capability, not inferred from the ad set name or a sibling ad set
- [ ] Each ad set is checked independently, not assumed consistent with a sibling or the equivalent Google campaign
- [ ] Performance-based exclusions require sustained underperformance, not a single thin-data window
- [ ] Corrected targeting for a fulfillment mismatch is specified exactly, not just "narrow this"
- [ ] A re-verification cadence is recommended, not treated as a one-time fix

## Optimization notes

A fulfillment mismatch is pure waste, not a spectrum - unlike a performance-based exclusion decision, there's no tradeoff to weigh once one is confirmed, fix it immediately. Given this account's real, demonstrated pattern of settings and targeting quietly drifting from what was deliberately set (see `meta-ads-auditor-pro` Step 6), treat any geo targeting older than a few weeks as due for re-verification rather than assumed still correct.
