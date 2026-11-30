# Why no sales yet: deep investigation (2026-11-30 16:30 UTC)

## Funnel (owner Cyprus traffic excluded)
| Step | Our number | Market | Verdict |
|---|---|---|---|
| Ad seen -> click | 0.38% CTR, $1.12/click | CTR 0.15-0.8%, CPC $0.50-1.50 | OK (not the main problem) |
| Click -> page loads | 65 clicks -> ~48 Gumroad views -> 35 GA sessions | some loss in Pinterest in-app browser is normal | OK-ish |
| Page -> "buy" click | 1 real checkout start / ~45 real views = ~2% | add-to-cart ~5-6% (Shopify avg 4.6%) | MAIN WEAK SPOT |
| Checkout -> paid | 0 of 1 | too small to judge | WAIT |

## Root causes, ranked by evidence
1. TRUST (strongest): 0 reviews and an unknown Gumroad shop vs Etsy bundle sellers with 400-3,000+ reviews (etsy_competitors_2026-11-25.md). Seller interviews: most template sales happen inside Etsy's own app/search (OneSunnyDayDesigns, CHACHASUPPLY). Owner rule: no Etsy selling - noted, not recommended against owner's decision.
2. KEYWORD COVERAGE: 1 keyword ("wedding invitation suite", 100K-500K/month US) = 97% of impressions. Big matching searches we barely reach (Pinterest keyword metrics, US monthly): diy wedding invitations 1M-2M (phrase, ~0 impr), elegant wedding invitations 500K-1M (not targeted, matches our design), floral wedding invitations 100K-500K (not targeted, matches our watercolor roses), printable wedding invitations 100K-500K (broad, 14 impr), wedding welcome sign 4M-5M and seating chart wedding 500K-1M (our suite includes both; SIGNS group paused).
3. BUDGET TIMING/COUNTRY: ~41% of impressions in Australia (CTR 0.25%) because delivery happens 01-10 UTC; US 0.49%, GB 0.60%.
4. AD MIX: SU36 is the only ad with real engaged visitors + the checkout start; SU35 0.24% CTR, 1/7 engaged.
5. NOT the main cause: price ($34 sits mid-range for real Etsy bundle prices paid $22-55; earlier KNOWLEDGE note "top of $5-33" compared to single suites - corrected), ad CTR, page speed (owner tested: fast).

## Fix list (when)
- NOW (no learning reset, owner yes): pause SU35 so budget flows to SU36/SU39/SU24/SU37.
- DEC 3 (one combined change, owner yes): add keywords elegant/floral wedding invitations, wedding invitation ideas? (no: browsers), move "diy wedding invitations" + "printable wedding invitations" to BROAD; US+GB weighted (exclude or separate AU); consider turning on SIGNS group (welcome sign 4-5M) as a 2nd angle at small budget.
- RUNNING: page test (first screen) to ~Dec 11, measured by real checkout starts per Gumroad view.
- TRUST: honest only - make the "Preview the real template" link prominent (page plan step 3, after the test), first buyers asked for star rating (receipt already does), retargeting once audiences fill.
- MONEY PROTECTION: ~$150 total with 0 sales -> recommend pause and rethink (offer/page/channel).

## Sources
- Pinterest keyword metrics API (ad account 549770755316), 2026-11-30.
- marketing/research/etsy_competitors_2026-11-25.md (AnyAPI Etsy data).
- Alura seller interviews: https://www.alura.io/interview/onesunnydaydesigns , https://www.alura.io/interview/chachasupply , https://www.alura.io/interview/linksoflaurel , https://www.alura.io/customers/millustrationatelier , https://www.alura.io/customers/bradleygraceprints
- Pinterest wedding trends: https://newsroom.pinterest.com/en-gb/news/the-annual-pinterest-wedding-trends-report
