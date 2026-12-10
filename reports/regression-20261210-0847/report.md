# Regression report — 2026-12-10 08:47
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~08:00 (08:47–08:55)
**Totals:** 17 run · 16 passed · 1 failed · 0 flaky · 0 blocked · 0 skipped

## Failures
| ID | Title | Classification | What happened | Evidence |
|---|---|---|---|---|
| REG-ART-07 | Advanced search applies a filter entered after Reset | PRODUCT-BUG | Expected only ~8 "Banan" articles after Reset, but the filter was ignored and the full assortment (1161+ rows, first row 240 Oxfile) was listed; same on retry. | [screenshot](../../artifacts/REG-ART-07-step3.png) |

## Flaky (passed on retry)
None.

## Auto-updated tests (please review)
None.

## Compared with previous run
Previous run `regression-20261209-0449` was entirely BLOCKED (Playwright MCP connection closed), so the comparison is against the last executed run `regression-20261208-0722`.
- New failures: none (REG-ART-07 failed there too — known Reset bug, unchanged).
- Fixed: none. The 2026-12-09 BLOCKED tests all ran and passed this time, except REG-ART-07.

## Test data created
None. All tests were read-only. Campaign status filter was restored to Active only; the "Items with content" switch was left ON.

## Could not automate / needs a human
None. Notes:
- Direct hash URLs redirect to Home on a fresh load, so navigation used the menu links.
- Advanced search keeps its previous values within a page session (Article type=Deposit persisted), so the page was reloaded before REG-ART-07.
- Some steps used a harmless mouse move (via `browser_run_code_unsafe`) to close the hover menu that covered the page.
- Login: the placeholders were accepted; store LIVS was chosen and confirmed.

## All results
| ID | Title | Module | Priority | Status |
|---|---|---|---|---|
| REG-ART-01 | Quick search by name returns partial name matches | Articles | P1 | PASS |
| REG-ART-02 | Quick search by GTIN returns the article | Articles | P1 | PASS |
| REG-ART-03 | Quick search with no match shows an empty-state message | Articles | P2 | PASS |
| REG-ART-04 | Sort the article list by name ascending and descending | Articles | P2 | PASS |
| REG-ART-05 | Article details modal shows read-only basic and store info | Articles | P2 | PASS |
| REG-ART-06 | Advanced search filter by Article type = Deposit | Articles | P1 | PASS |
| REG-ART-07 | Advanced search applies a filter entered after Reset | Articles | P1 | FAIL |
| REG-ART-08 | Advanced search filter Is on campaign = Yes | Articles | P2 | PASS |
| REG-ASD-01 | Items with content switch shows or hides empty categories | Articles | P3 | PASS |
| REG-ASD-02 | Current Future and Historical tabs show their content | Articles | P2 | PASS |
| REG-CMP-01 | Search campaigns by name ID and with no match | Articles | P1 | PASS |
| REG-CMP-02 | Campaign status filter includes Expired campaigns | Articles | P2 | PASS |
| REG-CMP-03 | Open campaign details and filter its articles | Articles | P1 | PASS |
| REG-CMP-04 | Campaign overview tabs load | Articles | P2 | PASS |
| REG-HIE-01 | Search hierarchies by ID and with no match | Articles | P2 | PASS |
| REG-HIE-02 | Expand and collapse a hierarchy node | Articles | P3 | PASS |
| REG-HIE-03 | Open hierarchy details and switch to Detail view | Articles | P2 | PASS |
