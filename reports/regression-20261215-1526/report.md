# Regression report — 2026-12-15 15:26
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~10:00
**Totals:** 17 run · 16 passed · 1 failed · 0 flaky · 0 blocked · 0 skipped

## Failures
| ID | Title | Classification | What happened | Evidence |
|---|---|---|---|---|
| REG-ART-07 | Advanced search applies a filter entered after Reset | PRODUCT-BUG | After Reset, Article Name=Banan was ignored and the unfiltered assortment (3364 rows) was listed instead of ~8 Banan rows; same on retry. | [screenshot](../../artifacts/REG-ART-07-step3.png) |

## Flaky (passed on retry)
None.

## Auto-updated tests (please review)
None.

## Compared with previous run (regression-20261214-0906)
- New failures: none
- Fixed: none (REG-ART-07 is still failing — the known Reset bug from 2026-11-14)

## Test data created
None (read-only run).

## Could not automate / needs a human
Nothing. Notes:
- A Bash call to read the test cases was denied; they were read with the Read tool. No impact on results.
- The Campaign status filter was changed (Expired ticked) in REG-CMP-02 and restored to Active only. Items with content switch in REG-ASD-01 was left ON. Hierarchies left in List View.
- An extra evidence screenshot (`artifacts/REG-ART-02-evidence.png`) was taken for a passing test by mistake.
- REG-ART-06/ART-08 result counts differ slightly from the 2026-11-14 baseline (32 vs 30 rows for Is on campaign); not asserted as exact.
- Browser console showed errors throughout (not investigated; known external image host `ERR_NAME_NOT_RESOLVED`).

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| REG-ART-01 | Quick search by name returns partial name matches | Articles | P1 | PASS | 25s |
| REG-ART-02 | Quick search by GTIN returns the article | Articles | P1 | PASS | 20s |
| REG-ART-03 | Quick search with no match shows an empty-state message | Articles | P2 | PASS | 10s |
| REG-ART-04 | Sort the article list by name ascending and descending | Articles | P2 | PASS | 40s |
| REG-ART-05 | Article details modal shows read-only basic and store info | Articles | P2 | PASS | 40s |
| REG-ART-06 | Advanced search filter by Article type = Deposit | Articles | P1 | PASS | 45s |
| REG-ART-07 | Advanced search applies a filter entered after Reset | Articles | P1 | FAIL (PRODUCT-BUG) | 120s |
| REG-ART-08 | Advanced search filter Is on campaign = Yes | Articles | P2 | PASS | 30s |
| REG-ASD-01 | Items with content switch shows or hides empty categories | Articles | P3 | PASS | 30s |
| REG-ASD-02 | Current, Future and Historical tabs show their content | Articles | P2 | PASS | 30s |
| REG-CMP-01 | Search campaigns by name, ID and with no match | Articles | P1 | PASS | 40s |
| REG-CMP-02 | Campaign status filter includes Expired campaigns | Articles | P2 | PASS | 75s |
| REG-CMP-03 | Open campaign details and filter its articles | Articles | P1 | PASS | 40s |
| REG-CMP-04 | Campaign overview tabs load | Articles | P2 | PASS | 40s |
| REG-HIE-01 | Search hierarchies by ID and with no match | Articles | P2 | PASS | 25s |
| REG-HIE-02 | Expand and collapse a hierarchy node | Articles | P3 | PASS | 40s |
| REG-HIE-03 | Open hierarchy details and switch to Detail view | Articles | P2 | PASS | 60s |
