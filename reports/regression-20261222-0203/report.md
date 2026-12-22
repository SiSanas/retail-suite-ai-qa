# Regression report — 2026-12-22 02:03
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** about 8 min
**Totals:** 17 run · 16 passed · 0 failed · 1 flaky · 0 blocked · 0 skipped

(The flaky test is counted in the 16 passed.)

## Failures
None.

## Flaky (passed on retry)
- REG-ART-07 (Advanced search after Reset): on the first attempt step 3 ignored the Article Name filter and listed the full assortment. After a screenshot and a 3 s wait, the retry returned the 8 Banan rows. This is the known quirk in `config/app.md`. Evidence: [screenshot](../../artifacts/REG-ART-07-step3.png)

## Auto-updated tests (please review)
None.

## Compared with previous run (regression-20261220-2300)
- New failures: none
- Fixed: none
- Unchanged: 16 PASS, with REG-ART-07 flaky in both runs.

## Test data created
None. All tests were read-only, so no `AUTOQA-` records were created. The Active store data switch and the campaign status filter were restored to their original values.

## Could not automate / needs a human
Nothing. Notes:
- To reach pages I sometimes navigated directly by URL hash (e.g. `#/campaigns/list/all`) instead of using the hover menu. The pages were the same.
- The browser console logged repeated errors, most likely the known external image host (`ERR_NAME_NOT_RESOLVED`). I didn't inspect them individually.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| REG-ART-01 | Quick search by name returns partial name matches | Articles | P1 | PASS | 20s |
| REG-ART-02 | Quick search by GTIN returns the article | Articles | P1 | PASS | 15s |
| REG-ART-03 | Quick search with no match shows an empty-state message | Articles | P2 | PASS | 10s |
| REG-ART-04 | Sort the article list by name ascending and descending | Articles | P2 | PASS | 60s |
| REG-ART-05 | Article details modal shows read-only basic and store info | Articles | P2 | PASS | 30s |
| REG-ART-06 | Advanced search filter by Article type = Deposit | Articles | P1 | PASS | 35s |
| REG-ART-07 | Advanced search applies a filter entered after Reset | Articles | P1 | PASS (flaky) | 75s |
| REG-ART-08 | Advanced search filter Is on campaign = Yes | Articles | P2 | PASS | 30s |
| REG-ASD-01 | Items with content switch shows or hides empty categories | Articles | P3 | PASS | 25s |
| REG-ASD-02 | Current Future and Historical tabs show their content | Articles | P2 | PASS | 25s |
| REG-CMP-01 | Search campaigns by name ID and with no match | Articles | P1 | PASS | 30s |
| REG-CMP-02 | Campaign status filter includes Expired campaigns | Articles | P2 | PASS | 60s |
| REG-CMP-03 | Open campaign details and filter its articles | Articles | P1 | PASS | 25s |
| REG-CMP-04 | Campaign overview tabs load | Articles | P2 | PASS | 25s |
| REG-HIE-01 | Search hierarchies by ID and with no match | Articles | P2 | PASS | 20s |
| REG-HIE-02 | Expand and collapse a hierarchy node | Articles | P3 | PASS | 15s |
| REG-HIE-03 | Open hierarchy details and switch to Detail view | Articles | P2 | PASS | 40s |
