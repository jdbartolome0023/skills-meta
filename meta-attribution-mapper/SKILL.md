---
name: meta-attribution-mapper
description: Maps how Meta is crediting conversions - Pixel vs Conversions API, dedup, attribution window, real-vs-platform gap - and recommends the model that fits the account's consent/tracking setup. Use when the user says 'why don't Meta and my store agree', 'is Meta overcounting purchases', 'CAPI vs pixel', 'attribution window', 'real ROAS vs platform ROAS on Meta', or when platform-reported conversions diverge from actual order data.
---

# meta-attribution-mapper

*Adapted from `attribution-mapper` in the 35 PPC Skills set by Vicky Lalwani (Google Ads), rebuilt for Meta's pixel/CAPI/consent mechanics - no direct Google equivalent exists for this problem shape.*

## Purpose

Explain, with numbers, exactly how Meta is crediting conversions right now - and how much of the account's reported ROAS is real. Most Meta accounts run on a platform-reported number that silently diverges from real revenue the moment consent-gating, ad blockers, or a broken CAPI implementation enter the picture. This skill finds the gap, sizes it, and identifies the specific mechanical cause rather than treating "Meta overcounts" as an unexplainable fact of life.

## When to use

- Platform ROAS looks too good (or too bad) to be true
- Real order data (Shopify/WooCommerce/CRM) doesn't match Meta's reported purchases
- Deciding whether to trust Meta's own bidding signal for optimization
- After any consent-mode, CMP, or CAPI change - to confirm it actually moved the needle
- Before recommending a budget or bid change based on ROAS

## Inputs required

- Meta Ads account access (Pixel ID, Events Manager) (required)
- A real revenue source to compare against - order export, CRM, or platform sales data with timestamps and channel/source tagging (required)
- The consent management setup in use (CMP name, what's gated behind consent) (required if EU/UK traffic)
- Optional: prior attribution or tracking audit history for this account

## Step-by-step instructions

1. **Pull the real coverage number, not a yes/no.** In Events Manager Diagnostics, get the Event Match Quality score and the exact server-side coverage percentage for the primary conversion event ("your server is sending N fewer events than pixel"). A "CAPI is live" claim without this number is unverified.
2. **Check for double-counting.** Confirm Pixel and CAPI events for the same conversion are deduplicating into one count, not two, via the shared `event_id`/deduplication key. Undeduped events silently inflate reported conversions and reported ROAS together.
3. **Quantify the real-vs-platform gap directly**, not by proxy. Pull real orders for a clean window (2+ weeks, avoiding known demand spikes), tag by attribution source where possible, and compare against Meta's own reported purchase count/value for the same window and campaigns. State the ratio plainly (e.g. "platform overstated 13x").
4. **Identify the mechanical cause of the gap**, don't just report its size:
   - Consent-gated events: what % of real traffic never fires the pixel because consent was declined (check the CMP's own consent-rate reporting)
   - Attribution-window mismatch: is Meta crediting on a 7-day click / 1-day view window that doesn't match how the business's sales cycle actually converts
   - Cross-device/cross-session loss: orders completed on a different device than the ad click
   - A genuinely broken implementation: pixel firing but with no purchase value, wrong event name, or wrong currency
5. **State both directions of the error, not just one.** Platform data usually overstates (uncredited orders elsewhere inflate the ratio); real order data can also understate Meta's true contribution (a real sale with zero UTM/referrer data might still have originated from a Meta ad the customer saw but didn't click). Give a floor (verified-only) and a ceiling (plausible-but-unconfirmed) rather than a single false-precision number.
6. **Recommend the attribution model that actually fits**, given the sales cycle and data maturity - default 7-day click/1-day view is usually right for e-commerce, but a longer sales cycle or heavy retargeting funnel may need a different window. Only recommend narrowing the window if CAPI/consent coverage is already solid - a narrower window without a tracking fix just makes bad data look more confident.
7. **Give a bidding-trust recommendation**: can the account safely optimize toward Meta's own reported numbers, or should budget/bid decisions be held to real-revenue-verified figures until the coverage gap closes?

## Output format

A single clear statement of the gap (ratio + floor/ceiling), the specific mechanical cause(s) ranked by contribution, and a recommendation: fix the tracking (specific, scoped ask - e.g. "capture Click ID (fbc) server-side"), adjust the attribution window, or hold bidding decisions to real-revenue data until resolved.

## Quality checklist

- [ ] Event Match Quality and server-side coverage % are pulled as real numbers, not asserted
- [ ] Pixel/CAPI dedup is confirmed, not assumed
- [ ] The real-vs-platform gap is quantified against actual order data, not estimated
- [ ] The mechanical cause is identified specifically (consent gap, window mismatch, broken event, cross-device) - not left as "Meta overcounts"
- [ ] Both directions of the error are stated (platform overstatement AND real-data undercount) with a floor/ceiling range, not one number
- [ ] The recommendation is scoped and specific (one fix, one owner), not a general "improve tracking" ask

## Optimization notes

The gap is rarely one clean number - it moves as coverage changes, so re-run this after every tracking fix rather than treating one measurement as final. A consent-gated pixel plus an unfinished CAPI build compounds: each alone might be a 2-3x distortion, together they can be 10-25x. Don't let a real-revenue floor read as "the truth" either - it's a floor, not a ceiling, until server-side coverage is complete.
