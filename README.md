# skills-meta

**19 Claude Skills for Meta Ads** - the account's complete Meta skill set in one repo. Running a "skills-meta audit" pulls in all of them. 16 are adapted from skills-ppc (12 from the 35 Google Ads prompt-skills, 4 from the 9 executable Google Ads Scripts - rebuilt as skills, not standalone scripts, since Meta has no native script-runner and the actual value is the analysis, not unattended scheduling); 3 are carried over as-is: `meta-ads-auditor-pro` (this account's own extended audit skill) and `meta-audience-builder` / `meta-creative-writer` (from skills-ppc's own Meta cluster, genuinely Meta-native already, not adapted from a Google skill).

The base `meta-ads-auditor` (skills-ppc's original, un-extended Meta audit skill) is deliberately not included here - `meta-ads-auditor-pro` supersedes it (see that skill's own "What changed" section for why). Two of the 9 executable scripts were also skipped as redundant rather than ported twice: `ad-schedule-performance-analyzer` overlaps `meta-dayparting-analyzer`, and the script version of `anomaly-detector` is the same analysis as the prompt-skill version already adapted here.

Built for Kenny Fuels, Aug 2026 - each skill is a real adaptation, not a find-and-replace port. Where Meta's mechanics genuinely differ from Google's (pixel/CAPI vs. conversion tracking, diagnostic rankings vs. Quality Score, hook rate vs. CTR, ad-set delivery vs. keyword bidding), the skill is rebuilt around Meta's actual signals - not Google's renamed.

Not every skills-ppc skill has a Meta equivalent. Keyword-based skills (`skag-builder`, `keyword-miner`, `negative-keyword-builder`, `search-term-auditor`, `match-type-optimizer`, `competitor-keyword-gap`) and Shopping/PMax-specific skills (`shopping-feed-optimizer`, `pmax-*`, `branded-shopping-excluder`, `auction-insights-analyzer`) don't port - Meta doesn't use keywords, and its Catalog/DPA system is different enough from Shopping/PMax to need its own separate treatment, not a port. RSA-specific skills (`rsa-writer`, `rsa-strength-grader`, `ad-strength-fixer`) also don't port directly - Meta has no equivalent ad format - though the underlying "diagnose weak component, give specific fix" idea lives on in `meta-diagnostic-ranking-fixer`.

---

## How to use

Same pattern as skills-ppc: drop this folder into a Claude Project, connect Meta Ads data (or, for this account, use the live `kenny-fuels-meta-ads` MCP tools directly), and ask.

```
Use the [skill-name] skill on [my Meta account / campaign / ad set].
Goal: [purchases / leads / ROAS]
What I'm trying to improve: [attribution / budget / creative / conversion rate]
Read the skill, then give me the output and the actions ranked by impact.
```

---

## The 19 skills

### Account Audit
| Skill | What it does | Source |
|---|---|---|
| `meta-ads-auditor-pro` | 7-step account audit: tracking (real coverage numbers), structure, delivery-as-trend, creative diagnostic rankings, funnel, and settings-drift re-verification | This account's own extended skill |

### Tracking, Money & Pacing
| Skill | What it does | Adapted from |
|---|---|---|
| `meta-attribution-mapper` | Maps how Meta is crediting conversions - Pixel vs. CAPI, dedup, attribution window, real-vs-platform gap | `attribution-mapper` |
| `meta-roas-analyzer` | Shows where the account actually makes money, using real revenue and category margins, not platform-reported value | `roas-analyzer` |
| `meta-budget-allocator` | Recommends where budget should move within an approved envelope, based on real profit and delivery-cap type | `budget-allocator` |
| `meta-bid-strategy-advisor` | Matches bid strategy (lowest cost / cost cap / bid cap / ROAS floor) to goal, volume, and margin | `bid-strategy-advisor` |
| `meta-anomaly-detector` | Catches spend/conversion/frequency swings and ad-level delivery skew before they compound | `anomaly-detector` |
| `meta-silent-winners-losers` | Finds overlooked ads/segments with strong real ROAS getting starved of budget, and quiet underperformers the aggregate numbers hide | `silent-winners-losers` (script) |
| `meta-seasonal-bid-adjustment-recommender` | Dated, staged ramp-up/wind-down plan for known seasonal demand shifts, from this business's own real historical pattern | `seasonal-bid-adjustment-recommender` (script) |

### Creative & Delivery
| Skill | What it does | Adapted from |
|---|---|---|
| `meta-diagnostic-ranking-fixer` | Diagnoses a below-average quality/engagement/conversion-rate ranking and gives the specific fix | `quality-score-fixer` |
| `meta-hook-rate-optimizer` | Lifts hook rate/thumb-stop ratio - Meta's real leading creative-health signal, not CTR alone | `ctr-optimizer` |
| `meta-dayparting-analyzer` | Finds efficient vs. wasted spend by day/hour and recommends a schedule or bid-adjustment change | `dayparting-analyzer` |
| `meta-placement-optimizer` | Finds placements (Feed/Reels/Stories/Audience Network) burning spend and recommends specific exclusions | `placement-exclusion-automator` (script) |
| `meta-geo-exclusion-analyzer` | Checks geo targeting against real delivery capability first (structural waste), then against performance | `location-excluder` (script) |

### Landing Page & CRO
| Skill | What it does | Adapted from |
|---|---|---|
| `meta-landing-page-brief` | Builds a landing page brief matched to the ad's specific hook and funnel stage | `landing-page-brief` |
| `meta-message-match-checker` | Verifies the landing page delivers exactly what the ad's hook and offer promised | `message-match-checker` |
| `meta-lp-cro-auditor` | Diagnoses conversion friction specific to cold, mobile, scroll-interrupted Meta traffic | `lp-cro-auditor` |
| `meta-form-optimizer` | Tunes a lead form (Instant Form vs. website form) for completion rate vs. lead quality | `form-optimizer` |

### Audience & Creative Build
| Skill | What it does | Source |
|---|---|---|
| `meta-audience-builder` | Builds a full-funnel audience stack: prospecting, lookalikes, retargeting, with exclusions | skills-ppc Meta cluster (native, not adapted) |
| `meta-creative-writer` | Writes Meta ad creative - hook, primary text, headline - across distinct angles matched to awareness stage | skills-ppc Meta cluster (native, not adapted) |

---

## License

Free to use, adapted from Vicky Lalwani's skills-ppc under the same terms. Built for Kenny Fuels' own Meta Ads account management, sharable with any team running Meta alongside Google.
