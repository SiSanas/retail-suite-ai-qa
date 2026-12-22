# Regression report — 2026-12-23 00:26
**Environment:** http://rsposmainproxy/retailsuite/store/# (store LIVS)   **Duration:** ~11:00
**Totals:** 17 run · 15 passed · 1 failed · 1 flaky · 0 blocked · 0 skipped

(The 15 passed does not include the flaky test; 16 tests are green in total.)

## Failures
| ID | Title | Classification | What happened | Evidence |
|---|---|---|---|---|
| REG-ART-07 | Advanced search applies a filter entered after Reset | PRODUCT-BUG | After Reset, Article Name = Banan was expected to return only the ~8 Banan rows, but the first attempt returned the full unfiltered assortment and the retry (after 3 s) still did not return the Banan rows. | [screenshot](../../artifacts/REG-ART-07-step3.png), [step 1](../../artifacts/REG-ART-07-step1.png) |

Note on REG-ART-07: step 1 (Article Id 238) also showed "No articles found" on the first attempt, then passed after a fresh page load. Step 1 is not the main failure, but see the flaky note below. The retry result of step 3 was read from the DOM and not confirmed by screenshot, so treat the "retry still wrong" detail as lower confidence than the first attempt.

## Flaky (passed on retry)
- REG-ART-08: the Advanced search "Is on campaign = Yes" first returned the unfiltered assortment (no Reset was used). The retry after 3 s returned the expected list. Screenshot of the failed first attempt: [screenshot](../../artifacts/REG-ART-08-step2.png).
- Common pattern: Advanced search sometimes ignores the filter on the first Search. In ART-08 this happened without Reset, which goes beyond the Reset-only quirk in `config/app.md`. Worth a human look.

## Auto-updated tests (please review)
None.

## Compared with previous run (regression-20261222-0203)
- New failures: REG-ART-07 (was `PASS (flaky)` last time, now `FAIL`).
- New flaky: REG-ART-08 (was `PASS`).
- Fixed: none.

## Test data created
None (all tests were read-only; no `AUTOQA-` records were created).

## Could not automate / needs a human
- Advanced search filter being ignored on the first Search (ART-07, ART-08) needs a product owner decision on whether this is one defect.
- The browser has no mouse-move tool; to close the hover drop-down I hovered the `#overlay` element instead, which works equivalently.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| REG-ART-01 | Quick search by name returns partial name matches | Articles | P1 | PASS | 25s |
| REG-ART-02 | Quick search by GTIN returns the article | Articles | P1 | PASS | 15s |
| REG-ART-03 | Quick search with no match shows an empty-state message | Articles | P2 | PASS | 10s |
| REG-ART-04 | Sort the article list by name ascending and descending | Articles | P2 | PASS | 60s |
| REG-ART-05 | Article details modal shows read-only basic and store info | Articles | P2 | PASS | 35s |
| REG-ART-06 | Advanced search filter by Article type = Deposit | Articles | P1 | PASS | 35s |
| REG-ART-07 | Advanced search applies a filter entered after Reset | Articles | P1 | FAIL (PRODUCT-BUG) | 170s |
| REG-ART-08 | Advanced search filter Is on campaign = Yes | Articles | P2 | PASS (flaky) | 90s |
| REG-ASD-01 | Items with content switch shows or hides empty categories | Articles | P3 | PASS | 30s |
| REG-ASD-02 | Current Future and Historical tabs show their content | Articles | P2 | PASS | 25s |
| REG-CMP-01 | Search campaigns by name ID and with no match | Articles | P1 | PASS | 40s |
| REG-CMP-02 | Campaign status filter includes Expired campaigns | Articles | P2 | PASS | 75s |
| REG-CMP-03 | Open campaign details and filter its articles | Articles | P1 | PASS | 30s |
| REG-CMP-04 | Campaign overview tabs load | Articles | P2 | PASS | 35s |
| REG-HIE-01 | Search hierarchies by ID and with no match | Articles | P2 | PASS | 25s |
| REG-HIE-02 | Expand and collapse a hierarchy node | Articles | P3 | PASS | 20s |
| REG-HIE-03 | Open hierarchy details and switch to Detail view | Articles | P2 | PASS | 55s |
