# Regression report — 2027-01-01 00:52
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~08:00
**Totals:** 17 run · 14 passed · 2 failed · 1 flaky · 0 blocked · 0 skipped (the 14 passed do not include the flaky one)

## Failures
| ID | Title | Classification | What happened | Evidence |
|---|---|---|---|---|
| REG-ART-08 | Advanced search filter Is on campaign = Yes | NEEDS-REVIEW | Expected 238 Banan not in the result, but it is listed on both attempts (238 is on active local campaign "Test 238", 2026521). | [screenshot](../../artifacts/REG-ART-08-step2.png) |
| REG-ASD-02 | Current, Future and Historical tabs | NEEDS-REVIEW | Expected "No batch is selected" on the Historical tab, but a Historic changes grid and batch details (Campaigns 0, 1 total) are shown, also on retry. | [screenshot](../../artifacts/REG-ASD-02-step4.png) |

## Flaky (passed on retry)
- REG-ART-07: after Reset, the first Search with Article Name=Banan returned the unfiltered assortment (1336 rows), which is the known Reset bug. Reopening the modal and searching again returned 8 Banan rows. [screenshot](../../artifacts/REG-ART-07-step3.png)

## Auto-updated tests (please review)
None.

## Compared with previous run (regression-20261231-0053)
- New failures: none
- Fixed: none. REG-ART-08 and REG-ASD-02 still fail with the same symptoms (NEEDS-REVIEW). REG-ART-07 is still flaky because of the Reset bug. REG-ART-06 passed first time this run (it was flaky last run).

## Test data created
None. All tests were read-only. The Items with content switch and the campaign status filter were restored.

## Could not automate / needs a human
- REG-ART-08: decide whether the stable-data assumption (238 not on a campaign) should be updated, since 238 is now on the local campaign "Test 238".
- REG-ASD-02: confirm whether the Historical tab should show "No batch is selected" when historic batches exist.
- REG-ART-07: the Reset filter bug is still open as a possible PRODUCT-BUG.

## Notes
- Unattended run decisions: the menu overlay was dismissed by clicking `#overlay` instead of hovering. Some checks (row lists, tab grids) were read by script from the page text.
- REG-CMP-02 checked for Expired rows and 2014233, but did not scroll to row 181. REG-CMP-04 checked headers and data presence, not exact row counts.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| REG-ART-01 | Quick search by name | Articles | P1 | PASS | 25s |
| REG-ART-02 | Quick search by GTIN | Articles | P1 | PASS | 15s |
| REG-ART-03 | Quick search no match | Articles | P2 | PASS | 10s |
| REG-ART-04 | Sort by name | Articles | P2 | PASS | 45s |
| REG-ART-05 | Article details modal | Articles | P2 | PASS | 40s |
| REG-ART-06 | Advanced search Article type | Articles | P1 | PASS | 45s |
| REG-ART-07 | Advanced search after Reset | Articles | P1 | PASS (flaky) | 110s |
| REG-ART-08 | Advanced search Is on campaign | Articles | P2 | FAIL | 70s |
| REG-ASD-01 | Items with content toggle | Articles | P3 | PASS | 30s |
| REG-ASD-02 | Active store data tabs | Articles | P2 | FAIL | 60s |
| REG-CMP-01 | Search campaigns | Articles | P1 | PASS | 35s |
| REG-CMP-02 | Campaign status filter | Articles | P2 | PASS | 60s |
| REG-CMP-03 | Campaign details | Articles | P1 | PASS | 30s |
| REG-CMP-04 | Campaign tabs | Articles | P2 | PASS | 30s |
| REG-HIE-01 | Search hierarchies | Articles | P2 | PASS | 25s |
| REG-HIE-02 | Expand/collapse | Articles | P3 | PASS | 25s |
| REG-HIE-03 | Details and Detail view | Articles | P2 | PASS | 60s |
