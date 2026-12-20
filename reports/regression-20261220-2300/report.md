# Regression report — 2026-12-20 23:00
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~10:00
**Totals:** 17 run · 17 passed · 0 failed · 1 flaky · 0 blocked · 0 skipped

(Filter: none, all of `test-cases/regression/`. "Passed" includes the flaky test.)

## Failures
None.

## Flaky (passed on retry)
| ID | What happened |
|---|---|
| REG-ART-07 | Step 3: after Reset, waiting 5 s and searching Article Name `Banan` ignored the filter and the full assortment loaded (10087, 244, 128, … unrelated articles) instead of about 8 rows ([screenshot](../../artifacts/REG-ART-07-step3.png)). After a 3 s wait, repeating the search returned the expected 8 rows including `238 Banan`. This is the known filter-after-Reset quirk in `config/app.md` and it reproduced on the first attempt again, as in the previous run. Likely a real product defect that only passes on retry, so it is worth a human look. |

## Auto-updated tests (please review)
None.

## Compared with previous run (regression-20261219-2236)
- New failures: none.
- Fixed: none (nothing failed last time).
- Same as last run: 16 PASS and REG-ART-07 PASS (flaky), with the same flaky step.

## Test data created
None (all tests were read-only; no `AUTOQA-` records created).

## Could not automate / needs a human
Nothing.

## Notes
- Login worked on the first try; store LIVS was picked from the drop-down and the header showed "LIVS".
- The open main-menu drop-down covered page content in several tests; hovering the `#overlay` element closed it (known quirk).
- Tests REG-ART-06/08 say "reload the page". Opening Articles > Articles through the menu gives a clean form (hash navigation only, no real reload), and Reset was not pressed.
- Re-opening Campaigns or Hierarchies from the menu while already on that route keeps the previous search text, so the search box was cleared by hand where needed.
- Browser console shows a growing number of errors (23 by the end of the run); they were not investigated and did not affect any assertion.
- Temporary snapshot files `artifacts/tmp-reg-*.md` were written while running and can be deleted.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| REG-ART-01 | Quick search by name returns partial name matches | Articles | P1 | PASS | 25s |
| REG-ART-02 | Quick search by GTIN returns the article | Articles | P1 | PASS | 20s |
| REG-ART-03 | Quick search with no match shows an empty-state message | Articles | P2 | PASS | 12s |
| REG-ART-04 | Sort the article list by name ascending and descending | Articles | P2 | PASS | 60s |
| REG-ART-05 | Article details modal shows read-only basic and store info | Articles | P2 | PASS | 45s |
| REG-ART-06 | Advanced search filter by Article type = Deposit | Articles | P1 | PASS | 50s |
| REG-ART-07 | Advanced search applies a filter entered after Reset | Articles | P1 | PASS (flaky) | 110s |
| REG-ART-08 | Advanced search filter Is on campaign = Yes | Articles | P2 | PASS | 40s |
| REG-ASD-01 | Items with content switch shows or hides empty categories | Articles | P3 | PASS | 25s |
| REG-ASD-02 | Current Future and Historical tabs show their content | Articles | P2 | PASS | 35s |
| REG-CMP-01 | Search campaigns by name ID and with no match | Articles | P1 | PASS | 50s |
| REG-CMP-02 | Campaign status filter includes Expired campaigns | Articles | P2 | PASS | 60s |
| REG-CMP-03 | Open campaign details and filter its articles | Articles | P1 | PASS | 35s |
| REG-CMP-04 | Campaign overview tabs load | Articles | P2 | PASS | 30s |
| REG-HIE-01 | Search hierarchies by ID and with no match | Articles | P2 | PASS | 30s |
| REG-HIE-02 | Expand and collapse a hierarchy node | Articles | P3 | PASS | 20s |
| REG-HIE-03 | Open hierarchy details and switch to Detail view | Articles | P2 | PASS | 60s |
