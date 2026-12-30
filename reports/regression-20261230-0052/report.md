# Regression report — 2026-12-30 00:52
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~08:00
**Totals:** 17 run · 14 passed · 3 failed · 0 flaky · 0 blocked · 0 skipped

## Failures
| ID | Title | Classification | What happened | Evidence |
|---|---|---|---|---|
| REG-ART-07 | Advanced search applies a filter entered after Reset | PRODUCT-BUG | Expected only "Banan" articles (~8 rows) after Reset + Article Name=Banan, but the unfiltered assortment was listed; reproduced on retry (known quirk). | [screenshot](../../artifacts/REG-ART-07-step3.png) |
| REG-ART-08 | Advanced search filter Is on campaign = Yes | NEEDS-REVIEW | Expected 238 Banan not to be listed, but it is (also on retry); 238 is on active local campaign "Test 238" (2026521), so the stable-data assumption is probably outdated. | [screenshot](../../artifacts/REG-ART-08-step2.png) |
| REG-ASD-02 | Current, Future and Historical tabs show their content | NEEDS-REVIEW | Expected Historical Details to show "No batch is selected", but it shows the first batch's data (Articles 1 / Campaigns 0), also after reload. | [screenshot](../../artifacts/REG-ASD-02-step4.png) |

## Flaky (passed on retry)
None.

## Auto-updated tests (please review)
None.

## Compared with previous run (regression-20261229-0317)
- New failures: none
- Fixed: none (the same 3 tests fail as before: REG-ART-07, REG-ART-08, REG-ASD-02)

## Test data created
None. All tests were read-only. Settings changed and restored: Items with content switch (ON), campaign status filter (Active only), hierarchy view (List View).

## Could not automate / needs a human
- REG-ART-08: decide whether the test should use a different "not on campaign" article, or whether 238 should be removed from campaign "Test 238".
- REG-ASD-02: decide whether Historical should auto-select the first batch (behaviour change) or not.

## Notes
- Login worked on the first try; LIVS was selected and confirmed in the header.
- REG-ART-04: the first header click was blocked by the open menu (known quirk); retried after moving the mouse away.
- REG-HIE-02: one click used a stale element reference (tooling issue, not an app issue) and was redone with a fresh snapshot.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| REG-ART-01 | Quick search by name | Articles | P1 | PASS | 15s |
| REG-ART-02 | Quick search by GTIN | Articles | P1 | PASS | 15s |
| REG-ART-03 | Quick search no match | Articles | P2 | PASS | 10s |
| REG-ART-04 | Sort by name | Articles | P2 | PASS | 45s |
| REG-ART-05 | Article details modal | Articles | P2 | PASS | 25s |
| REG-ART-06 | Advanced search Article type = Deposit | Articles | P1 | PASS | 25s |
| REG-ART-07 | Advanced search after Reset | Articles | P1 | FAIL (PRODUCT-BUG) | 90s |
| REG-ART-08 | Advanced search Is on campaign = Yes | Articles | P2 | FAIL (NEEDS-REVIEW) | 45s |
| REG-ASD-01 | Items with content switch | Articles | P3 | PASS | 25s |
| REG-ASD-02 | Active store data tabs | Articles | P2 | FAIL (NEEDS-REVIEW) | 40s |
| REG-CMP-01 | Search campaigns | Articles | P1 | PASS | 25s |
| REG-CMP-02 | Campaign status filter | Articles | P2 | PASS | 35s |
| REG-CMP-03 | Campaign details and filter | Articles | P1 | PASS | 20s |
| REG-CMP-04 | Campaign overview tabs | Articles | P2 | PASS | 15s |
| REG-HIE-01 | Search hierarchies | Articles | P2 | PASS | 15s |
| REG-HIE-02 | Expand and collapse node | Articles | P3 | PASS | 50s |
| REG-HIE-03 | Hierarchy details and Detail view | Articles | P2 | PASS | 30s |
