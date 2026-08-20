---
name: meta-anomaly-detector
description: Catches sudden, unexplained swings in Meta spend, conversions, frequency, or delivery split, and works through the likely causes systematically before they compound. Use when the user says 'something looks off on Meta', 'why did purchases drop', 'check for anomalies', 'is this normal', or as a standing weekly check before problems compound.
---

# meta-anomaly-detector

*Adapted from `anomaly-detector` in the 35 PPC Skills set by Vicky Lalwani (Google Ads), rebuilt around Meta's own failure signatures (delivery skew between ads in one ad set, silent settings reversion, frequency-driven fatigue) which don't map onto Google's spend/CPC/CPA anomaly patterns.*

## Purpose

Catch a real problem within days, not weeks. This account has twice found a real issue only after it had been quietly running for a week or more (the Compost Ad1/Ad2 delivery skew, the Heating Oil B2B Advantage+ silent revert) - both were visible in the data well before they were caught by hand. This skill runs the same check on a schedule instead of relying on a manual deep-dive to notice.

## When to use

- Weekly, as a standing check (pairs with the account's own weekly report cadence)
- Spend, conversions, or ROAS look off versus the recent trend
- After any deliberate account change, to confirm it's behaving as expected
- Before a scheduled recheck date on a prior fix, to catch drift early

## Inputs required

- Daily spend/conversions/ROAS by campaign for the last 2-4 weeks, for trend baseline (required)
- Ad-level delivery split within multi-ad ad sets (spend, purchases per ad) (required)
- Frequency trend by ad set over the same window (required)
- A record of recent deliberate changes (budget moves, Advantage+ toggles, new creative, pauses) to check against (required - without this, a real anomaly and an expected result of a deliberate change look identical)

## Step-by-step instructions

1. **Establish the baseline before flagging a swing.** Use a 2-4 week trailing window, not a single prior day - a Tuesday-to-Wednesday jump is often normal weekly seasonality, not an anomaly.
2. **Check for delivery skew inside multi-ad ad sets specifically** - one ad taking a disproportionate share of spend for a disproportionately worse (or, less obviously, disproportionately better in a way that starves the other ad of useful learning) return. This is a Meta-specific failure mode with no Google equivalent (Google splits by keyword/ad group, not by algorithmic ad-level delivery weighting inside a shared budget).
3. **Check frequency as a leading indicator**, not just a lagging one - a frequency climbing while ROAS is still fine is often the early warning before the ROAS drop, not simultaneous with it.
4. **Cross-check every swing against the recent-changes log first.** A conversion drop the same week as a deliberate budget cut is expected, not an anomaly - don't waste investigation cycles re-diagnosing an intended result. A swing with NO matching deliberate change is the real signal.
5. **Check for settings drift as a cause**, not just an effect - Meta has silently reverted deliberate settings on this account before (Advantage+ toggles, ad-set names going stale). If a swing has no logged cause, verify live settings against the last-known-good state before assuming it's a market/creative/audience issue.
6. **Classify each swing found**: expected (matches a logged change), real anomaly needing investigation, or settings drift. Don't report a swing without one of these three labels.
7. **For real anomalies, walk the likely-cause ladder systematically** rather than guessing: tracking/attribution issue first (does the drop show in real order data too, or just platform-reported?), then delivery/creative (frequency, ad-level skew, disapproval), then audience/market (genuine demand shift, seasonality, a competitor event).

## Output format

A short list of flagged swings, each tagged: Expected / Real anomaly / Settings drift, with the specific metric and window, the likely cause (if found), and the recommended next check or fix. Silence on anything that's genuinely normal - this isn't a full performance report.

## Quality checklist

- [ ] The baseline is a 2-4 week trend, not a single-day comparison
- [ ] Ad-level delivery skew inside shared-budget ad sets is checked explicitly
- [ ] Frequency is checked as a leading indicator, not only alongside a ROAS drop
- [ ] Every swing is cross-checked against the recent-changes log before being flagged as unexplained
- [ ] Settings drift is checked as a possible cause, not assumed away
- [ ] Every flagged item has one of three labels: expected / real anomaly / settings drift

## Optimization notes

The highest-value catches on Meta specifically are the quiet ones - a slow frequency climb or a delivery skew that never triggers an obvious "spend crashed" alarm because total campaign spend looks normal even while one ad inside it is burning budget for nothing. Look inside the aggregate numbers, not just at them.
