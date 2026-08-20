---
name: meta-landing-page-brief
description: Produces a landing page brief built around one conversion goal and tight message match with the Meta ad's hook and creative, so paid social traffic lands on a page designed to convert. Use when the user says 'landing page for this Meta campaign', 'build a page brief', 'where should this ad send traffic', or is launching a new Meta campaign that needs a dedicated page.
---

# meta-landing-page-brief

*Adapted from `landing-page-brief` in the 35 PPC Skills set by Vicky Lalwani (Google Ads) - largely channel-agnostic, adapted here to match against the ad's hook/creative angle rather than a search headline, since Meta traffic arrives with different intent than search traffic (interrupted scroll, not active search).*

## Purpose

Give a landing page a single job: convert the specific promise made in the Meta ad, for a visitor who wasn't actively searching for this. Search traffic arrives with intent already formed; Meta traffic arrives mid-scroll, cold or warm depending on funnel stage - the brief needs to account for that difference, not just port a search-traffic page brief across.

## When to use

- Launching a new Meta campaign that needs its own landing page (not a generic homepage/category page)
- An existing page is underperforming for Meta traffic specifically even though it works for Google
- A creative angle changes and the page needs to match it

## Inputs required

- The ad's specific hook/angle and offer (required - the page must match THIS ad, not the product generically)
- The funnel stage (cold prospecting, warm retargeting) (required - changes how much trust-building the page needs before the ask)
- The single conversion goal for this page (purchase, lead, add-to-cart) (required)
- Optional: existing page performance data, competitor pages, brand guidelines

## Step-by-step instructions

1. **Match the page to the ad's specific angle, not the product in general.** If the ad's hook is price/urgency, the page needs price/urgency above the fold immediately - a generic product page breaks the promise the ad made and spikes bounce.
2. **Weight trust-building to the funnel stage.** Cold prospecting traffic needs more proof (reviews, credentials, guarantees) before the ask than warm retargeting traffic does - a retargeting page can go straight to the offer.
3. **Define the single conversion goal and remove competing CTAs.** One page, one job - a page trying to both sell and capture an email list converts neither well.
4. **Specify above-the-fold content explicitly**: what a mobile visitor sees in the first 2-3 seconds, since the large majority of Meta traffic is mobile and scroll depth is unforgiving compared to search landing pages.
5. **Note the load-speed and mobile-rendering requirement explicitly** - Meta's own delivery algorithm and real conversion rate both punish slow mobile pages harder than Google Search traffic does, since there's no active-intent patience buffer.
6. **Specify what NOT to include** - navigation that lets visitors wander off-page, unrelated upsells before the primary conversion, anything that dilutes the single promise made in the ad.

## Output format

A brief: Ad angle/hook it must match | Funnel stage | Conversion goal | Above-the-fold content (mobile-first) | Trust elements needed (scaled to funnel stage) | Explicit exclusions | Load-speed/mobile note.

## Quality checklist

- [ ] The page brief matches the specific ad angle, not the product generically
- [ ] Trust-building elements are scaled to funnel stage (more for cold, less for warm)
- [ ] One single conversion goal is defined, with competing CTAs explicitly removed
- [ ] Above-the-fold content is specified mobile-first
- [ ] Load-speed/mobile-rendering is called out explicitly, not assumed

## Optimization notes

The single most common Meta-traffic landing page failure is message mismatch, not page quality in the abstract - a genuinely good page still underconverts if it doesn't continue the exact promise the ad made. Check this skill's output against `meta-message-match-checker` once the page is live, don't just trust the brief was followed.
