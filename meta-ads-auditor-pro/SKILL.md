---
name: meta-ads-auditor-pro
description: Audits a Meta Ads account structure, delivery, and creative quality against live API data - not account summaries. Use when the user says 'audit my Meta ads', 'Facebook ads audit', 'Instagram ads', 'review my Meta account', 'why isn't Meta working', or wants a prioritized read of their Meta Ads. Surfaces structural issues (budget optimization, audience overlap, fragmentation, settings drift), delivery problems (learning phase, frequency trend), creative fatigue and diagnostic rankings, and tracking gaps, ranked by impact.
---

# meta-ads-auditor-pro

*Extended from `meta-ads-auditor` in the 17 PPC Skills set by Vicky Lalwani, Digital Marketing Director - brought up to the same verification depth as `google-ads-auditor` / `quality-score-auditor` after a live audit found real gaps (Aug 2026, Kenny Fuels account).*

## Purpose

Turn a Meta Ads account into a prioritized fix list - structure, delivery, creative, tracking, and settings integrity - so the user knows the highest-impact changes to make first. Every finding is backed by a specific live metric, not a general impression, and every "recent decision" is re-verified against live state rather than assumed still in effect.

## When to use

- Reviewing or taking over a Meta Ads account
- Performance is declining or volatile
- The user wants a prioritized Meta optimization list
- Diagnosing why Meta spend isn't converting
- Re-verifying a prior audit's findings before acting on them (recommended before any live change)

## Inputs required

- Meta Ads account access or the account data (required)
- The goal (purchases, leads, traffic) (required)
- Optional: date range, the Pixel/Conversions API status, the account's own tracker/change-log history (if available - see Step 6)

## Step-by-step instructions

1. **Verify tracking first, with numbers, not a yes/no.** Confirm the Pixel is firing and the Conversions API is live via Events Manager Diagnostics. Pull the Event Match Quality score and the server-side coverage percentage ("your server is sending N fewer events than pixel") for the primary conversion event - a "CAPI is live" claim without a coverage number is not verified. Check for event dedup (same event landing via pixel and CAPI counted once, not twice). Untrusted data invalidates every check after this one.

2. **Check structure precisely, per ad set:**
   - Fragmentation: ad sets with daily spend too thin to exit the learning phase (`learning_stage_info` on `insights`, or fewer than ~50 optimization events/week as a rule of thumb).
   - Audience overlap: pull a real Audience Overlap comparison (Meta's own tool, or the equivalent overlap % between custom/lookalike audiences feeding different ad sets in the same funnel stage) - don't infer overlap from ad set names alone.
   - CBO vs ABO fit: is budget allocation matching where the algorithm actually wants to spend, or is a manual ABO split fighting the algorithm's own signal.
   - **Geo/audience targeting vs. real fulfillment capability**: for any product with a delivery area, county exclusion, or service limit, cross-check the ad set's live `targeting.geo_locations` against the actual delivery rate card or checkout capability (test the live order form if the product is county-restricted) - not just against what the ad set's name says. A mismatch here wastes spend on people who can't complete a purchase.

3. **Check delivery as a trend, not a snapshot.** Pull frequency and CPM over the last 2-3 weeks, not just the current window - a single-point frequency read can't distinguish "stable at 3.5" from "climbing toward fatigue." Flag ad sets stuck in learning, frequency trending up without a corresponding ROAS hold, CPM spikes, and audiences too narrow to scale (`reach` capping out against `impressions`).

4. **Check creative with Meta's own diagnostic rankings, not just click-through eyeballing.** Pull each active ad's `quality_ranking`, `engagement_rate_ranking`, and `conversion_rate_ranking` from the Ads API - these are Meta's equivalent of Google's Quality Score components (below average on any of the three is the actionable signal, same logic as `quality-score-auditor`). Separately check creative fatigue as a CTR-over-time trend (declining CTR + rising frequency together, not either alone) and creative volume per ad set (1 active creative = no rotation, no A/B signal, faster fatigue - flag single-creative ad sets explicitly). Check placement-level spend efficiency (Audience Network waste, Reels/Stories vs feed) rather than assuming the account-wide placement mix is fine.

5. **Check the funnel structure.** Confirm there's a real prospecting-to-retargeting structure: does a BOF/retargeting layer exist, is it actually fed by the TOF campaigns' pixel/CAPI events (check the custom audience source, not just that a retargeting campaign exists), and does it rotate more than one stale creative.

6. **Check for settings drift - compare what's documented as decided against what's actually live.** This is the highest-signal, most commonly-missed check: pull the account's own change log or prior tracker entries for recent deliberate changes (budget shifts, Advantage+ toggles, ad pauses, geo restrictions) and re-verify each one against live API state. Meta silently reverts settings without any user action or audit trail more often than accounts expect (an ad set flagged "paused" that's still spending, an Advantage+ toggle that quietly switched off, an ad-set name left stale after its targeting was corrected). Treat any documented decision older than a few days as unverified until re-checked live - do not assume a past commit or tracker entry still reflects reality.

7. **Compile the top 10 issues**, tagged effort and impact, ordered by impact-to-effort, each backed by the specific metric that proves it (not a general impression) and routed to the right fix.

## Output format

A prioritized to-do list (top 10): Issue | Category (structure/delivery/creative/tracking/settings-drift) | Supporting metric | Effort | Impact | Fix | Which skill handles it.

## Quality checklist

- [ ] Pixel and Conversions API tracking are verified with an actual coverage/match-quality number, not a yes/no
- [ ] Audience overlap is checked with a real overlap comparison, not inferred from ad set names
- [ ] Geo/audience targeting is cross-checked against real fulfillment capability for any delivery-restricted product
- [ ] Frequency and CPM are read as a trend across 2-3 weeks, not a single snapshot
- [ ] Every ad's diagnostic rankings (quality/engagement/conversion rate) are pulled, not just CTR
- [ ] Creative fatigue is confirmed as declining CTR + rising frequency together, and single-creative ad sets are flagged
- [ ] Every documented "recent decision" is re-verified against live settings, not assumed still in effect
- [ ] The list is short, ranked, backed by specific metrics, and routed to specialist skills

## Optimization notes

Meta punishes fragmentation. Ten ad sets each with a small budget never exit the learning phase - consolidation often beats granular control. On Meta, creative is the targeting; a tired creative tanks an account faster than any audience problem. Verify Pixel and CAPI first, with a real coverage number - broken events mean optimizing toward nothing. And don't trust the account's own history at face value: a change that was deliberately made and logged a few days ago may not still be live today - Meta's own systems and the account's own audit tooling both make silent, undocumented reversions often enough that re-verifying beats assuming.

## What changed from the base `meta-ads-auditor` skill

Found live, Aug 14 2026, auditing the Kenny Fuels Meta account - three real issues the base skill's checklist wouldn't have caught:

1. **Geo targeting vs. real fulfillment** (new: Step 2, geo/fulfillment cross-check) - an ad set was targeting two counties where the product legitimately could not be delivered (confirmed via the live order form and the original delivery rate card). The base skill's structure check covers fragmentation and overlap, but nothing about targeting-vs-capability.
2. **Settings drift** (new: Step 6, entirely new checklist item) - an Advantage+ Audience toggle that was deliberately enabled and logged had silently reverted days later, with no record of anyone doing it deliberately. The base skill has no step that re-verifies past decisions against current live state.
3. **Snapshot vs. trend** (sharpened: Steps 3 and 4) - the base skill's frequency/fatigue language didn't specify a trend window, which in practice meant single point-in-time reads that can't actually distinguish stable from fatiguing.
