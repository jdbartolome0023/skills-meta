---
name: meta-message-match-checker
description: Verifies the landing page delivers exactly what the Meta ad's hook and creative promised. Use when the user says 'check message match on Meta', 'does this page match the ad', 'why is this ad's landing page conversion rate weak', or after launching new creative to confirm the destination still lines up.
---

# meta-message-match-checker

*Adapted from `message-match-checker` in the 35 PPC Skills set by Vicky Lalwani (Google Ads) - checks against the ad's hook/visual and offer instead of a search headline/keyword, since that's what actually sets visitor expectation on Meta.*

## Purpose

Catch the gap between what a Meta ad promises and what the landing page actually delivers - the single most common, most fixable cause of a good ad with a bad landing page conversion rate. On Meta this gap is easy to introduce silently: creative gets refreshed more often than the landing page does, and a new hook can drift away from what the linked page still says.

## When to use

- An ad has a strong click/hook rate but weak landing-page conversion
- After refreshing creative on an ad set - confirm the still-linked page matches the new angle
- Reviewing a campaign before scaling budget, to rule out a mismatch as the ceiling
- Building or reviewing a new campaign before launch

## Inputs required

- The ad's creative: hook (first line/first 2 seconds of video), primary text, image/video, and offer (required)
- The landing page it links to (required)
- Optional: landing-page conversion rate data, to prioritize which ad/page pairs to check first

## Step-by-step instructions

1. **Extract the specific promise from the ad**, not the product category - the hook, the specific offer (price, discount, guarantee), and the visual's implied use case. "Boots on sale" and "€145 DEWALT boots, was €164.95" are different promises even for the same product.
2. **Check the landing page delivers that exact promise above the fold** - same price/offer visible immediately, same visual context (if the ad shows the product in a specific use case, does the page's hero image match), same specific claim (if the ad says "free delivery," does the page say that too, not a different delivery term).
3. **Check for offer drift specifically** - a common silent-failure pattern is the ad's promo code, price, or sale window no longer matching the live page (expired sale still advertised, code that doesn't work, price mismatch). Flag this as high-priority since it actively damages trust, not just conversion rate.
4. **Check visual continuity** - does clicking through feel like a continuation of the ad, or a jarring context switch (different product photography style, different tone, unrelated hero image)? This matters more on Meta than Search since the visitor was mid-scroll, not actively searching, and a jarring switch reads as a bait-and-switch even when the underlying offer is technically accurate.
5. **Rate the match on a simple scale** (Matched / Partial mismatch / Full mismatch) with the specific gap named, not just a pass/fail.

## Output format

Per ad/page pair: Ad promise (hook + offer) | Page delivery | Match rating (Matched/Partial/Full mismatch) | Specific gap if any | Fix needed.

## Quality checklist

- [ ] The ad's promise is extracted specifically (hook + exact offer), not generalized to the product category
- [ ] Offer drift (price, code, sale window) is checked explicitly, not just general message tone
- [ ] Visual continuity between ad and page is assessed, not just copy
- [ ] Every pair gets a specific match rating with the exact gap named

## Optimization notes

Check this every time creative refreshes, not just at campaign launch - a page that matched the original ad angle can silently drift out of match the moment a new hook or offer goes live on the ad side without a corresponding page update. This is the fastest, cheapest fix available when a good ad underconverts - always check here before assuming the audience or bid strategy is the problem.
