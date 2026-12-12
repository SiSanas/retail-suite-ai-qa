# Regression report — 2026-12-12 11:01
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~10:00
**Totals:** 17 run · 16 passed · 1 failed · 0 flaky · 0 blocked · 0 skipped

## Failures
| ID | Title | Classification | What happened | Evidence |
|---|---|---|---|---|
| REG-ART-07 | Advanced search applies a filter entered after Reset | PRODUCT-BUG | Expected only "Banan" articles (about 8 rows) after Reset + Article Name=Banan, but the unfiltered assortment was listed (3,311 rows, first 10087 Recipe Article Test 2); the retry on a fresh page also failed (3,350 rows). | [screenshot](../../artifacts/REG-ART-07-step3.png) |

## Flaky (passed on retry)
None.

## Auto-updated tests (please review)
None.

## Compared with previous run (regression-20261211-1032)
- New failures: none
- Fixed: none (REG-ART-07 still fails, same known Reset bug as in every earlier run)

## Test data created
None. All 17 tests are read-only; no AUTOQA- records were created.

## Could not automate / needs a human
Nothing blocked. Observations (not part of any Expected result, so no test status changed):
- On every article details page the "Report" widget shows "Error rendering report, contact administrator". Worth a human look.
- The Advanced search modal keeps its previous filter values within a page session (e.g. Article type = Deposit stayed set after REG-ART-06). I reloaded the page before REG-ART-07 and REG-ART-08 so they started clean. Tests that run Advanced search back-to-back should say "reload the page first" (REG-ART-07 step 1 does not).
- The Articles drop-down overlay blocked clicks until the mouse was moved off the menu (known quirk); I used a mouse move to clear it.
- Environment counts differ from the 2026-11-14 baseline, as expected for shared test data: Is-on-campaign = 31 rows, Deposit = 11 rows, Top 5 campaign tabs = 3 rows, Active store data shows "Labels to print - exported to POS (29)". All are inside each test's stated ranges.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| REG-ART-01 | Quick search by name returns partial name matches | Articles | P1 | PASS | 25s |
| REG-ART-02 | Quick search by GTIN returns the article | Articles | P1 | PASS | 20s |
| REG-ART-03 | Quick search with no match shows an empty-state message | Articles | P2 | PASS | 10s |
| REG-ART-04 | Sort the article list by name ascending and descending | Articles | P2 | PASS | 60s |
| REG-ART-05 | Article details modal shows read-only basic and store info | Articles | P2 | PASS | 40s |
| REG-ART-06 | Advanced search filter by Article type = Deposit | Articles | P1 | PASS | 45s |
| REG-ART-07 | Advanced search applies a filter entered after Reset | Articles | P1 | FAIL (PRODUCT-BUG) | 120s |
| REG-ART-08 | Advanced search filter Is on campaign = Yes | Articles | P2 | PASS | 30s |
| REG-ASD-01 | Items with content switch shows or hides empty categories | Articles | P3 | PASS | 30s |
| REG-ASD-02 | Current, Future and Historical tabs show their content | Articles | P2 | PASS | 30s |
| REG-CMP-01 | Search campaigns by name, ID and with no match | Articles | P1 | PASS | 40s |
| REG-CMP-02 | Campaign status filter includes Expired campaigns | Articles | P2 | PASS | 60s |
| REG-CMP-03 | Open campaign details and filter its articles | Articles | P1 | PASS | 40s |
| REG-CMP-04 | Campaign overview tabs load | Articles | P2 | PASS | 40s |
| REG-HIE-01 | Search hierarchies by ID and with no match | Articles | P2 | PASS | 25s |
| REG-HIE-02 | Expand and collapse a hierarchy node | Articles | P3 | PASS | 40s |
| REG-HIE-03 | Open hierarchy details and switch to Detail view | Articles | P2 | PASS | 60s |
