# Regression report — 2026-12-11 10:32
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~11:00
**Totals:** 17 run · 16 passed · 1 failed · 0 flaky · 0 blocked · 0 skipped

## Failures
| ID | Title | Classification | What happened | Evidence |
|---|---|---|---|---|
| REG-ART-07 | Advanced search applies a filter entered after Reset | PRODUCT-BUG | Expected only "Banan" articles (~8 rows) after Reset, but the unfiltered assortment was listed (1597 rows), also on retry after 3 s wait on a fresh page. | [screenshot](../../artifacts/REG-ART-07-step3.png) |

## Flaky (passed on retry)
None.

## Auto-updated tests (please review)
None.

## Compared with previous run (regression-20261210-0847)
- New failures: none
- Fixed: none
- Still failing: REG-ART-07 (known Reset bug, same behaviour)

## Test data created
None. All tests were read-only. (Filters changed temporarily in REG-CMP-02 and REG-ASD-01 were restored: campaign status = Active only; Items with content = ON.)

## Could not automate / needs a human
Nothing. Run notes:
- Menu drop-downs covered page content after navigation; moved the mouse off via the page overlay (known quirk).
- Re-navigating to the same URL hash does not reload the SPA, so search text persisted; handled by clearing the box.
- The browser console logged errors throughout (likely the known external image host `ERR_NAME_NOT_RESOLVED`); not investigated further.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| REG-ART-01 | Quick search by name returns partial name matches | Articles | P1 | PASS | 25s |
| REG-ART-02 | Quick search by GTIN returns the article | Articles | P1 | PASS | 15s |
| REG-ART-03 | Quick search with no match shows an empty-state message | Articles | P2 | PASS | 10s |
| REG-ART-04 | Sort the article list by name ascending and descending | Articles | P2 | PASS | 60s |
| REG-ART-05 | Article details modal shows read-only basic and store info | Articles | P2 | PASS | 30s |
| REG-ART-06 | Advanced search filter by Article type = Deposit | Articles | P1 | PASS | 45s |
| REG-ART-07 | Advanced search applies a filter entered after Reset | Articles | P1 | FAIL | 120s |
| REG-ART-08 | Advanced search filter Is on campaign = Yes | Articles | P2 | PASS | 30s |
| REG-ASD-01 | Items with content switch shows or hides empty categories | Articles | P3 | PASS | 30s |
| REG-ASD-02 | Current, Future and Historical tabs show their content | Articles | P2 | PASS | 30s |
| REG-CMP-01 | Search campaigns by name, ID and with no match | Articles | P1 | PASS | 40s |
| REG-CMP-02 | Campaign status filter includes Expired campaigns | Articles | P2 | PASS | 50s |
| REG-CMP-03 | Open campaign details and filter its articles | Articles | P1 | PASS | 40s |
| REG-CMP-04 | Campaign overview tabs load | Articles | P2 | PASS | 30s |
| REG-HIE-01 | Search hierarchies by ID and with no match | Articles | P2 | PASS | 25s |
| REG-HIE-02 | Expand and collapse a hierarchy node | Articles | P3 | PASS | 40s |
| REG-HIE-03 | Open hierarchy details and switch to Detail view | Articles | P2 | PASS | 60s |
