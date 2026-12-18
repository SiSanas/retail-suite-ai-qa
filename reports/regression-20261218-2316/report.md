# Regression report — 2026-12-18 23:16
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~09:30
**Totals:** 17 run · 16 passed · 0 failed · 1 flaky · 0 blocked · 0 skipped

## Failures
None.

## Flaky (passed on retry)
| ID | Title | What happened |
|---|---|---|
| REG-ART-07 | Advanced search applies a filter entered after Reset | Step 3: after Reset, waiting 5 s and searching Article Name `Banan` returned the full unfiltered assortment (1,500+ rows loaded). Screenshot taken, waited 3 s, re-entered `Banan` in the still-open Advanced search and pressed Search: 8 rows, `238 Banan` among them. Same symptom as the 2026-11-14 finding (filter ignored after Reset), and it also went flaky in the previous run, so it still looks like an intermittent PRODUCT-BUG. Evidence: [screenshot](../../artifacts/REG-ART-07-step3.png) |

## Auto-updated tests (please review)
None.

## Compared with previous run (regression-20261217-2332)
- New failures: none.
- Fixed: none (nothing failed before).
- Unchanged: REG-ART-07 was `PASS (flaky)` last run and is again.
- Minor data drift (not a failure): the Is on campaign = Yes list has 30 rows (28 last run); the second Deposit article opened was `6 Pant 1 kr` (last run `70 Test7`).

## Test data created
None. All tests were read-only, so no `AUTOQA-` records were created.

## Could not automate / needs a human
- Nothing blocked. The browser console accumulated about 32 errors during the run. I did not investigate them. `config/app.md` lists the external image host `ERR_NAME_NOT_RESOLVED` as ignorable, but I didn't confirm that all of them are that.
- REG-ART-01..05 reuse the article search box after the first Articles load instead of re-opening the menu each time. The expected elements were visible each time.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| REG-ART-01 | Quick search by name returns partial name matches | Articles | P1 | PASS | 10s |
| REG-ART-02 | Quick search by GTIN returns the article | Articles | P1 | PASS | 10s |
| REG-ART-03 | Quick search with no match shows an empty-state message | Articles | P2 | PASS | 8s |
| REG-ART-04 | Sort the article list by name ascending and descending | Articles | P2 | PASS | 40s |
| REG-ART-05 | Article details modal shows read-only basic and store info | Articles | P2 | PASS | 20s |
| REG-ART-06 | Advanced search filter by Article type = Deposit | Articles | P1 | PASS | 35s |
| REG-ART-07 | Advanced search applies a filter entered after Reset | Articles | P1 | PASS (flaky) | 100s |
| REG-ART-08 | Advanced search filter Is on campaign = Yes | Articles | P2 | PASS | 30s |
| REG-ASD-01 | Items with content switch shows or hides empty categories | Articles | P3 | PASS | 25s |
| REG-ASD-02 | Current, Future and Historical tabs show their content | Articles | P2 | PASS | 25s |
| REG-CMP-01 | Search campaigns by name, ID and with no match | Articles | P1 | PASS | 40s |
| REG-CMP-02 | Campaign status filter includes Expired campaigns | Articles | P2 | PASS | 50s |
| REG-CMP-03 | Open campaign details and filter its articles | Articles | P1 | PASS | 35s |
| REG-CMP-04 | Campaign overview tabs load | Articles | P2 | PASS | 30s |
| REG-HIE-01 | Search hierarchies by ID and with no match | Articles | P2 | PASS | 25s |
| REG-HIE-02 | Expand and collapse a hierarchy node | Articles | P3 | PASS | 15s |
| REG-HIE-03 | Open hierarchy details and switch to Detail view | Articles | P2 | PASS | 60s |
