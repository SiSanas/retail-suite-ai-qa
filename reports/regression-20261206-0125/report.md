# Regression report — 2026-12-06 01:25
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~10:00
**Totals:** 17 run · 16 passed · 1 failed · 0 flaky · 0 blocked · 0 skipped

## Failures
| ID | Title | Classification | What happened | Evidence |
|---|---|---|---|---|
| REG-ART-07 | Advanced search applies a filter entered after Reset | PRODUCT-BUG | After Reset, Article Name=Banan was expected to return ~8 rows but the list showed 3,299 unfiltered rows (3,309 on retry after reload). | [screenshot](../../artifacts/REG-ART-07-step3.png) |

## Flaky (passed on retry)
None.

## Auto-updated tests (please review)
None.

## Compared with previous run (regression-20261205-0209)
- New failures: none
- Fixed: none (REG-ART-07 is still failing, the known Reset bug)

## Test data created
None (all tests were read-only; no AUTOQA- records were created).

## Could not automate / needs a human
Nothing.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| REG-ART-01 | Quick search by name | Articles | P1 | PASS | 15s |
| REG-ART-02 | Quick search by GTIN | Articles | P1 | PASS | 15s |
| REG-ART-03 | Quick search no match | Articles | P2 | PASS | 10s |
| REG-ART-04 | Sort by name | Articles | P2 | PASS | 60s |
| REG-ART-05 | Article details modal | Articles | P2 | PASS | 25s |
| REG-ART-06 | Advanced search Article type = Deposit | Articles | P1 | PASS | 35s |
| REG-ART-07 | Advanced search after Reset | Articles | P1 | FAIL (PRODUCT-BUG) | 110s |
| REG-ART-08 | Advanced search Is on campaign = Yes | Articles | P2 | PASS | 30s |
| REG-ASD-01 | Items with content switch | Articles | P3 | PASS | 20s |
| REG-ASD-02 | Current/Future/Historical tabs | Articles | P2 | PASS | 20s |
| REG-CMP-01 | Search campaigns | Articles | P1 | PASS | 30s |
| REG-CMP-02 | Campaign status filter | Articles | P2 | PASS | 35s |
| REG-CMP-03 | Campaign details | Articles | P1 | PASS | 25s |
| REG-CMP-04 | Campaign overview tabs | Articles | P2 | PASS | 25s |
| REG-HIE-01 | Search hierarchies | Articles | P2 | PASS | 25s |
| REG-HIE-02 | Expand/collapse node | Articles | P3 | PASS | 15s |
| REG-HIE-03 | Hierarchy details and Detail view | Articles | P2 | PASS | 40s |
