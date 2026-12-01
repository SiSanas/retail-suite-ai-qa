# Regression report — 2026-12-01 09:40
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~06:30
**Totals:** 17 run · 16 passed · 1 failed · 0 flaky · 0 blocked · 0 skipped

## Failures
| ID | Title | Classification | What happened | Evidence |
|---|---|---|---|---|
| REG-ART-07 | Advanced search applies a filter entered after Reset | PRODUCT-BUG | After Reset, Article Name=Banan was expected to return ~8 Banan rows but the list showed 3,362 unfiltered rows (first 240 Oxfilé), on the first attempt and on the retry after a page reload. | [screenshot](../../artifacts/REG-ART-07-step3.png) |

## Flaky (passed on retry)
None.

## Auto-updated tests (please review)
None.

## Compared with previous run (regression-20261130-0146)
- New failures: REG-ART-07 (was `PASS (flaky)`; the Reset bug reproduced on both attempts this time, so it is a consistent failure).
- Fixed: REG-ART-08 (was FAIL/ENVIRONMENT because 238 Banan was on the local campaign 2026475, which ended 11/30/26; 238 is no longer in the "Is on campaign = Yes" result).

## Test data created
None (all tests are read-only; no AUTOQA- records were created).

## Could not automate / needs a human
Nothing. Note: the main-menu drop-down covered page content in REG-ART-04 (known quirk). It was dismissed by moving the mouse away.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| REG-ART-01 | Quick search by name returns partial name matches | Articles | P1 | PASS | 15s |
| REG-ART-02 | Quick search by GTIN returns the article | Articles | P1 | PASS | 10s |
| REG-ART-03 | Quick search with no match shows an empty-state message | Articles | P2 | PASS | 8s |
| REG-ART-04 | Sort the article list by name ascending and descending | Articles | P2 | PASS | 40s |
| REG-ART-05 | Article details modal shows read-only basic and store info | Articles | P2 | PASS | 25s |
| REG-ART-06 | Advanced search filter by Article type = Deposit | Articles | P1 | PASS | 30s |
| REG-ART-07 | Advanced search applies a filter entered after Reset | Articles | P1 | FAIL | 110s |
| REG-ART-08 | Advanced search filter Is on campaign = Yes | Articles | P2 | PASS | 25s |
| REG-ASD-01 | Items with content switch shows or hides empty categories | Articles | P3 | PASS | 25s |
| REG-ASD-02 | Current, Future and Historical tabs show their content | Articles | P2 | PASS | 20s |
| REG-CMP-01 | Search campaigns by name, ID and with no match | Articles | P1 | PASS | 25s |
| REG-CMP-02 | Campaign status filter includes Expired campaigns | Articles | P2 | PASS | 40s |
| REG-CMP-03 | Open campaign details and filter its articles | Articles | P1 | PASS | 25s |
| REG-CMP-04 | Campaign overview tabs load | Articles | P2 | PASS | 20s |
| REG-HIE-01 | Search hierarchies by ID and with no match | Articles | P2 | PASS | 20s |
| REG-HIE-02 | Expand and collapse a hierarchy node | Articles | P3 | PASS | 15s |
| REG-HIE-03 | Open hierarchy details and switch to Detail view | Articles | P2 | PASS | 30s |
