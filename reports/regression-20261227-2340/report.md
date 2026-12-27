# Regression report — 2026-12-27 23:40
**Environment:** http://rsposmainproxy/retailsuite/store/# (store LIVS)   **Duration:** ~06:00
**Totals:** 17 run · 14 passed · 2 failed · 1 flaky · 0 blocked · 0 skipped
(The "passed" count excludes the flaky test.)

## Failures
| ID | Title | Classification | What happened | Evidence |
|---|---|---|---|---|
| REG-ART-08 | Advanced search filter Is on campaign = Yes | NEEDS-REVIEW | Expected 238 Banan NOT in the list, but it is listed on both attempts; 238 is on active local campaign "Test 238" (2026521), so the stable-data assumption is likely outdated. | [screenshot](../../artifacts/REG-ART-08-step2.png) |
| REG-ASD-02 | Current, Future and Historical tabs show their content | NEEDS-REVIEW | Step 4: expected Details to show "No batch is selected" on Historical, but batches exist and Details shows batch content (same after reload). | [screenshot](../../artifacts/REG-ASD-02-step4.png) |

## Flaky (passed on retry)
- REG-ART-07 step 3: the first attempt ignored Article Name = Banan after Reset (full assortment returned, known quirk, see config/app.md); the retry on a fresh page returned 8 Banan rows. [screenshot](../../artifacts/REG-ART-07-step3.png)

## Auto-updated tests (please review)
None. Expected results were not changed.

## Compared with previous run (regression-20261226-2313)
- New failures: none
- Fixed: none
- Unchanged: REG-ART-08 and REG-ASD-02 fail the same way; REG-ART-07 was flaky in both runs.

## Test data created
None. The run was read-only. No `AUTOQA-` records were created. UI state was restored (Items with content switch ON; campaign status filter Active only; hierarchies left in List View).

## Could not automate / needs a human
- REG-ART-08: decide whether the stable data should change (238 Banan is now on a local campaign) or the expected result should.
- REG-ASD-02: decide whether Historical should still show "No batch is selected" now that the newest batch is auto-selected.
- REG-ART-07: the Reset-then-filter issue (likely a product bug per the test notes) reproduced on the first attempt again.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| REG-ART-01 | Quick search by name | Articles | P1 | PASS | 20s |
| REG-ART-02 | Quick search by GTIN | Articles | P1 | PASS | 15s |
| REG-ART-03 | Quick search no match | Articles | P2 | PASS | 10s |
| REG-ART-04 | Sort by name | Articles | P2 | PASS | 60s |
| REG-ART-05 | Article details modal | Articles | P2 | PASS | 25s |
| REG-ART-06 | Advanced search Article type = Deposit | Articles | P1 | PASS | 35s |
| REG-ART-07 | Advanced search after Reset | Articles | P1 | PASS (flaky) | 100s |
| REG-ART-08 | Advanced search Is on campaign = Yes | Articles | P2 | FAIL (NEEDS-REVIEW) | 70s |
| REG-ASD-01 | Items with content switch | Articles | P3 | PASS | 15s |
| REG-ASD-02 | Current/Future/Historical tabs | Articles | P2 | FAIL (NEEDS-REVIEW) | 40s |
| REG-CMP-01 | Search campaigns | Articles | P1 | PASS | 20s |
| REG-CMP-02 | Campaign status filter | Articles | P2 | PASS | 35s |
| REG-CMP-03 | Campaign details and filter | Articles | P1 | PASS | 20s |
| REG-CMP-04 | Campaign overview tabs | Articles | P2 | PASS | 15s |
| REG-HIE-01 | Search hierarchies | Articles | P2 | PASS | 20s |
| REG-HIE-02 | Expand/collapse hierarchy node | Articles | P3 | PASS | 20s |
| REG-HIE-03 | Hierarchy details and Detail view | Articles | P2 | PASS | 50s |
