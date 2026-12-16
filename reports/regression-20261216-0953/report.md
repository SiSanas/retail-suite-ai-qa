# Regression report — 2026-12-16 09:53
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~08:00
**Totals:** 17 run · 16 passed · 1 failed · 0 flaky · 0 blocked · 0 skipped

## Failures
| ID | Title | Classification | What happened | Evidence |
|---|---|---|---|---|
| REG-ART-07 | Advanced search applies a filter entered after Reset | PRODUCT-BUG | After Reset, Article Name=Banan was ignored and the unfiltered assortment was listed (3364 rows, first 10087 Recipe Article Test 2) instead of about 8 Banan rows; same on retry. | [screenshot](../../artifacts/REG-ART-07-step3.png) |

## Flaky (passed on retry)
None.

## Auto-updated tests (please review)
None.

## Compared with previous run (regression-20261215-1526)
- New failures: none
- Fixed: none (REG-ART-07 still fails, known Reset bug)

## Test data created
None. All tests were read-only. The Items with content switch and the campaign status filter were restored to their original state.

## Could not automate / needs a human
Nothing. Notes: REG-ART-02..05 reused the search box on the already open Articles page instead of reopening it from the menu. The browser console error counter rose to 36 during the run. It was not investigated and no test asserts on it.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| REG-ART-01 | Quick search by name | Articles | P1 | PASS | 10s |
| REG-ART-02 | Quick search by GTIN | Articles | P1 | PASS | 8s |
| REG-ART-03 | Quick search no match | Articles | P2 | PASS | 6s |
| REG-ART-04 | Sort by name | Articles | P2 | PASS | 40s |
| REG-ART-05 | Article details modal | Articles | P2 | PASS | 25s |
| REG-ART-06 | Advanced search Article type = Deposit | Articles | P1 | PASS | 30s |
| REG-ART-07 | Advanced search after Reset | Articles | P1 | FAIL | 96s |
| REG-ART-08 | Advanced search Is on campaign = Yes | Articles | P2 | PASS | 25s |
| REG-ASD-01 | Items with content switch | Articles | P3 | PASS | 25s |
| REG-ASD-02 | Current/Future/Historical tabs | Articles | P2 | PASS | 20s |
| REG-CMP-01 | Search campaigns | Articles | P1 | PASS | 25s |
| REG-CMP-02 | Campaign status filter | Articles | P2 | PASS | 25s |
| REG-CMP-03 | Campaign details and article filter | Articles | P1 | PASS | 20s |
| REG-CMP-04 | Campaign overview tabs | Articles | P2 | PASS | 25s |
| REG-HIE-01 | Search hierarchies | Articles | P2 | PASS | 20s |
| REG-HIE-02 | Expand and collapse node | Articles | P3 | PASS | 10s |
| REG-HIE-03 | Hierarchy details and Detail view | Articles | P2 | PASS | 40s |
