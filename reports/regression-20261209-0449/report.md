# Regression report — 2026-12-09 04:49
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** 00:00
**Totals:** 0 run · 0 passed · 0 failed · 0 flaky · 17 blocked · 0 skipped

## Failures
| ID | Title | Classification | What happened | Evidence |
|---|---|---|---|---|
| ALL (17 tests) | Entire regression suite | ENVIRONMENT | The Playwright MCP server failed to connect (CONNECTION_CLOSED), so there was no browser and no test was executed. | none (no browser) |

## Flaky (passed on retry)
None.

## Auto-updated tests (please review)
None.

## Compared with previous run (regression-20261208-0722)
- New failures: none attributable to the product. This run has only BLOCKED results, so no comparison is valid. The previous run had 16 PASS and 1 FAIL (REG-ART-07, PRODUCT-BUG).
- Fixed: none observed.

## Test data created
None. No AUTOQA- records were created.

## Could not automate / needs a human
The Playwright MCP server needs to be fixed or restarted. Check the runner's MCP config, Node/npx availability, and VPN access to rsposmainproxy. Then re-run /regression.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| REG-ART-01 | Quick search by name returns partial name matches | Articles | P1 | BLOCKED | 0s |
| REG-ART-02 | Quick search by GTIN returns the article | Articles | P1 | BLOCKED | 0s |
| REG-ART-03 | Quick search with no match shows an empty-state message | Articles | P2 | BLOCKED | 0s |
| REG-ART-04 | Sort the article list by name ascending and descending | Articles | P2 | BLOCKED | 0s |
| REG-ART-05 | Article details modal shows read-only basic and store info | Articles | P2 | BLOCKED | 0s |
| REG-ART-06 | Advanced search filter by Article type = Deposit | Articles | P1 | BLOCKED | 0s |
| REG-ART-07 | Advanced search applies a filter entered after Reset | Articles | P1 | BLOCKED | 0s |
| REG-ART-08 | Advanced search filter Is on campaign = Yes | Articles | P2 | BLOCKED | 0s |
| REG-ASD-01 | Items with content switch shows or hides empty categories | Articles | P3 | BLOCKED | 0s |
| REG-ASD-02 | Current, Future and Historical tabs show their content | Articles | P2 | BLOCKED | 0s |
| REG-CMP-01 | Search campaigns by name, ID and with no match | Articles | P1 | BLOCKED | 0s |
| REG-CMP-02 | Campaign status filter includes Expired campaigns | Articles | P2 | BLOCKED | 0s |
| REG-CMP-03 | Open campaign details and filter its articles | Articles | P1 | BLOCKED | 0s |
| REG-CMP-04 | Campaign overview tabs load | Articles | P2 | BLOCKED | 0s |
| REG-HIE-01 | Search hierarchies by ID and with no match | Articles | P2 | BLOCKED | 0s |
| REG-HIE-02 | Expand and collapse a hierarchy node | Articles | P3 | BLOCKED | 0s |
| REG-HIE-03 | Open hierarchy details and switch to Detail view | Articles | P2 | BLOCKED | 0s |
