# Regression report — 2026-12-08 07:22
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** about 10:00 (approx.)
**Totals:** 17 run · 16 passed · 1 failed · 0 flaky · 0 blocked · 0 skipped

## Failures
| ID | Title | Classification | What happened | Evidence |
|---|---|---|---|---|
| REG-ART-07 | Advanced search applies a filter entered after Reset | PRODUCT-BUG | Expected only "Banan" articles after Reset; saw the unfiltered assortment (3,300+ rows) with an empty queryObject, on both the first attempt and a faithful retry. | [screenshot](../../artifacts/REG-ART-07-step3.png) |

## Flaky (passed on retry)
None. (REG-ART-07: a retry that reopened the Advanced search modal after Reset did return 8 rows, but a faithful retry of the same sequence failed again, so it is not flaky.)

## Auto-updated tests (please review)
None.

## Compared with previous run (regression-20261207-0138)
- New failures: none
- Fixed: none (REG-ART-07 is still failing; it failed the same way last time)

## Test data created
None. All tests were read-only. The Active store data switch and the campaign status filter were restored to their original state.

## Could not automate / needs a human
- Nothing blocked. To dismiss the open menu drop-down I moved the mouse with a small Playwright script, and I used scripts to read page text. Screens were not changed by them.
- I left temporary snapshot files in `artifacts/` (`tmp-*.yml`) and `reports/regression-20261208-art02.yml`, because I couldn't delete them. Please remove them.
- Environment note: the active campaign list now has extra campaigns (2026501, 2026503) created by other people. The tests still pass.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| REG-ART-01 | Quick search by name | Articles | P1 | PASS | 20s |
| REG-ART-02 | Quick search by GTIN | Articles | P1 | PASS | 15s |
| REG-ART-03 | Quick search no match | Articles | P2 | PASS | 10s |
| REG-ART-04 | Sort by name | Articles | P2 | PASS | 60s |
| REG-ART-05 | Article details modal | Articles | P2 | PASS | 40s |
| REG-ART-06 | Advanced search Article type = Deposit | Articles | P1 | PASS | 40s |
| REG-ART-07 | Advanced search after Reset | Articles | P1 | FAIL | 150s |
| REG-ART-08 | Advanced search Is on campaign = Yes | Articles | P2 | PASS | 35s |
| REG-ASD-01 | Items with content switch | Articles | P3 | PASS | 20s |
| REG-ASD-02 | Current/Future/Historical tabs | Articles | P2 | PASS | 20s |
| REG-CMP-01 | Search campaigns | Articles | P1 | PASS | 30s |
| REG-CMP-02 | Campaign status filter | Articles | P2 | PASS | 45s |
| REG-CMP-03 | Campaign details | Articles | P1 | PASS | 25s |
| REG-CMP-04 | Campaign overview tabs | Articles | P2 | PASS | 30s |
| REG-HIE-01 | Search hierarchies | Articles | P2 | PASS | 25s |
| REG-HIE-02 | Expand and collapse node | Articles | P3 | PASS | 20s |
| REG-HIE-03 | Hierarchy details and Detail view | Articles | P2 | PASS | 45s |
