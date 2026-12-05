# Regression report — 2026-12-05 02:09
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~07:00 (approx.)
**Totals:** 17 run · 16 passed · 1 failed · 0 flaky · 0 blocked · 0 skipped

Note: `date` could not be run (Bash was denied), so the folder timestamp is estimated from the browser's UTC clock plus the local offset implied by the earlier smoke run folder. Durations are approximate.

## Failures
| ID | Title | Classification | What happened | Evidence |
|---|---|---|---|---|
| REG-ART-07 | Advanced search applies a filter entered after Reset | PRODUCT-BUG | Expected only "Banan" articles (about 8 rows) after Reset + Article Name=Banan, but the filter was ignored and 3364 unfiltered rows were listed (same on retry after reload). | [screenshot](../../artifacts/REG-ART-07-step3.png) |

## Flaky (passed on retry)
None.

## Auto-updated tests (please review)
None.

## Compared with previous run (regression-20261203-2048)
- New failures: none
- Fixed: none (REG-ART-07 still fails, known Reset bug first seen 2026-11-14)

## Test data created
None. All tests were read-only. The Campaigns status filter was changed and restored to Active only, and the Items with content switch was left ON.

## Could not automate / needs a human
None.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| REG-ART-01 | Quick search by name returns partial name matches | Articles | P1 | PASS | 15s |
| REG-ART-02 | Quick search by GTIN returns the article | Articles | P1 | PASS | 15s |
| REG-ART-03 | Quick search with no match shows an empty-state message | Articles | P2 | PASS | 10s |
| REG-ART-04 | Sort the article list by name ascending and descending | Articles | P2 | PASS | 60s |
| REG-ART-05 | Article details modal shows read-only basic and store info | Articles | P2 | PASS | 25s |
| REG-ART-06 | Advanced search filter by Article type = Deposit | Articles | P1 | PASS | 35s |
| REG-ART-07 | Advanced search applies a filter entered after Reset | Articles | P1 | FAIL | 110s |
| REG-ART-08 | Advanced search filter Is on campaign = Yes | Articles | P2 | PASS | 30s |
| REG-ASD-01 | Items with content switch shows or hides empty categories | Articles | P3 | PASS | 20s |
| REG-ASD-02 | Current, Future and Historical tabs show their content | Articles | P2 | PASS | 20s |
| REG-CMP-01 | Search campaigns by name, ID and with no match | Articles | P1 | PASS | 30s |
| REG-CMP-02 | Campaign status filter includes Expired campaigns | Articles | P2 | PASS | 35s |
| REG-CMP-03 | Open campaign details and filter its articles | Articles | P1 | PASS | 25s |
| REG-CMP-04 | Campaign overview tabs load | Articles | P2 | PASS | 25s |
| REG-HIE-01 | Search hierarchies by ID and with no match | Articles | P2 | PASS | 25s |
| REG-HIE-02 | Expand and collapse a hierarchy node | Articles | P3 | PASS | 15s |
| REG-HIE-03 | Open hierarchy details and switch to Detail view | Articles | P2 | PASS | 40s |
