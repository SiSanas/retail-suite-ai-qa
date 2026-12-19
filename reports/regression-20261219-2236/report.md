# Regression report — 2026-12-19 22:36
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~11:00
**Totals:** 17 run · 16 passed · 0 failed · 1 flaky · 0 blocked · 0 skipped

(Filter: none, all of `test-cases/regression/`. "Passed" includes the flaky test.)

## Failures
None.

## Flaky (passed on retry)
| ID | What happened |
|---|---|
| REG-ART-07 | Step 3: after Reset, waiting 5 s and searching Article Name `Banan` ignored the filter and the full assortment loaded (150+ rows, first 250 lines of snapshot all unrelated articles). After a screenshot ([screenshot](../../artifacts/REG-ART-07-step3.png)) and a 3 s wait, repeating the Banan search returned the expected 8 rows including `238 Banan`. Same symptom as the known filter-after-Reset quirk in `config/app.md`; it reproduced on the first attempt again. Likely a real product defect that is intermittent, so it is worth a human look. |

## Auto-updated tests (please review)
None.

## Compared with previous run (regression-20261218-2316)
- New failures: none.
- Fixed: none (nothing failed last time).
- Same as last run: 16 PASS and REG-ART-07 PASS (flaky), with the same flaky step.

## Test data created
None (all tests were read-only; no `AUTOQA-` records created).

## Could not automate / needs a human
Nothing.

## Notes
- Login worked on the first try; store LIVS was picked from the drop-down and the header showed "LIVS".
- Several steps needed the menu overlay dismissed (moving the pointer over the overlay) before clicking page content; this is a known quirk.
- Reloading by URL only did a hash navigation (no real reload) for tests REG-ART-06/08 that say "reload the page"; the page was reached via the menu with a clean form instead, and Reset was not pressed.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| REG-ART-01 | Quick search by name returns partial name matches | Articles | P1 | PASS | 25s |
| REG-ART-02 | Quick search by GTIN returns the article | Articles | P1 | PASS | 15s |
| REG-ART-03 | Quick search with no match shows an empty-state message | Articles | P2 | PASS | 12s |
| REG-ART-04 | Sort the article list by name ascending and descending | Articles | P2 | PASS | 60s |
| REG-ART-05 | Article details modal shows read-only basic and store info | Articles | P2 | PASS | 40s |
| REG-ART-06 | Advanced search filter by Article type = Deposit | Articles | P1 | PASS | 50s |
| REG-ART-07 | Advanced search applies a filter entered after Reset | Articles | P1 | PASS (flaky) | 110s |
| REG-ART-08 | Advanced search filter Is on campaign = Yes | Articles | P2 | PASS | 40s |
| REG-ASD-01 | Items with content switch shows or hides empty categories | Articles | P3 | PASS | 25s |
| REG-ASD-02 | Current Future and Historical tabs show their content | Articles | P2 | PASS | 25s |
| REG-CMP-01 | Search campaigns by name ID and with no match | Articles | P1 | PASS | 50s |
| REG-CMP-02 | Campaign status filter includes Expired campaigns | Articles | P2 | PASS | 55s |
| REG-CMP-03 | Open campaign details and filter its articles | Articles | P1 | PASS | 35s |
| REG-CMP-04 | Campaign overview tabs load | Articles | P2 | PASS | 30s |
| REG-HIE-01 | Search hierarchies by ID and with no match | Articles | P2 | PASS | 30s |
| REG-HIE-02 | Expand and collapse a hierarchy node | Articles | P3 | PASS | 20s |
| REG-HIE-03 | Open hierarchy details and switch to Detail view | Articles | P2 | PASS | 60s |
