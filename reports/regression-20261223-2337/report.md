# Regression report — 2026-12-23 23:37
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~14:00
**Totals:** 17 run · 15 passed · 2 failed · 0 flaky · 0 blocked · 0 skipped

## Failures
| ID | Title | Classification | What happened | Evidence |
|---|---|---|---|---|
| REG-ART-07 | Advanced search applies a filter entered after Reset | PRODUCT-BUG | Expected only the ~8 "Banan" articles after Reset + Article Name=Banan, but the full unfiltered assortment was listed (also on retry); known issue from 2026-11-14. | [screenshot](../../artifacts/REG-ART-07-step3.png), [retry](../../artifacts/REG-ART-07-step3-retry.png) |
| REG-ART-08 | Advanced search filter Is on campaign = Yes | NEEDS-REVIEW | Expected 238 Banan NOT in the result, but it is listed (both attempts); 238 is now on active campaign 2026521 "Test 238" (starts 12/23/26), so the filter itself appears correct and the test data assumption looks outdated. | [screenshot](../../artifacts/REG-ART-08-step2.png) |

## Flaky (passed on retry)
None at test level. Within REG-ART-07, step 1 first returned "No articles found" and passed on a retry after a fresh load (the test still fails at step 3). Screenshot: [step 1](../../artifacts/REG-ART-07-step1.png).

## Auto-updated tests (please review)
None.

## Compared with previous run (regression-20261223-0026)
- New failures: REG-ART-08 (was PASS (flaky); now fails consistently because 238 Banan is on the new campaign 2026521 "Test 238")
- Fixed: none
- Still failing: REG-ART-07

## Test data created
None (read-only run). No AUTOQA- records were created.

## Could not automate / needs a human
- REG-ART-08: someone should decide whether the new campaign "Test 238" (2026521, on article 238 Banan) should stay. If it stays, the test needs a different "not on campaign" article. Note also that REG-CMP-04 Top 5 grids now include Banan / "Test 238" rows (still a pass).
- REG-ART-07: needs a product fix (filter ignored after Reset).
- Note: the browser console logged repeated errors during the run (not investigated; the known external-image `ERR_NAME_NOT_RESOLVED` is expected).

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| REG-ART-01 | Quick search by name returns partial name matches | Articles | P1 | PASS | 30s |
| REG-ART-02 | Quick search by GTIN returns the article | Articles | P1 | PASS | 25s |
| REG-ART-03 | Quick search with no match shows an empty-state message | Articles | P2 | PASS | 15s |
| REG-ART-04 | Sort the article list by name ascending and descending | Articles | P2 | PASS | 75s |
| REG-ART-05 | Article details modal shows read-only basic and store info | Articles | P2 | PASS | 50s |
| REG-ART-06 | Advanced search filter by Article type = Deposit | Articles | P1 | PASS | 95s |
| REG-ART-07 | Advanced search applies a filter entered after Reset | Articles | P1 | FAIL | 260s |
| REG-ART-08 | Advanced search filter Is on campaign = Yes | Articles | P2 | FAIL | 100s |
| REG-ASD-01 | Items with content switch shows or hides empty categories | Articles | P3 | PASS | 35s |
| REG-ASD-02 | Current, Future and Historical tabs show their content | Articles | P2 | PASS | 30s |
| REG-CMP-01 | Search campaigns by name, ID and with no match | Articles | P1 | PASS | 40s |
| REG-CMP-02 | Campaign status filter includes Expired campaigns | Articles | P2 | PASS | 90s |
| REG-CMP-03 | Open campaign details and filter its articles | Articles | P1 | PASS | 35s |
| REG-CMP-04 | Campaign overview tabs load | Articles | P2 | PASS | 40s |
| REG-HIE-01 | Search hierarchies by ID and with no match | Articles | P2 | PASS | 30s |
| REG-HIE-02 | Expand and collapse a hierarchy node | Articles | P3 | PASS | 25s |
| REG-HIE-03 | Open hierarchy details and switch to Detail view | Articles | P2 | PASS | 60s |
