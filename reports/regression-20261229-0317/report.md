# Regression report — 2026-12-29 03:17
**Environment:** http://rsposmainproxy/retailsuite/store/# (store LIVS)   **Duration:** ~13:00 (approx.)
**Totals:** 17 run · 14 passed · 3 failed · 0 flaky · 0 blocked · 0 skipped

## Failures
| ID | Title | Classification | What happened | Evidence |
|---|---|---|---|---|
| REG-ART-07 | Advanced search applies a filter entered after Reset | PRODUCT-BUG | Expected only "Banan" articles (~8 rows) after Reset + Article Name=Banan, but 3,364 unfiltered rows were listed; reproduced on a full retry. | [screenshot](../../artifacts/REG-ART-07-step3.png) |
| REG-ART-08 | Advanced search filter Is on campaign = Yes | NEEDS-REVIEW | Expected 238 Banan not to be listed, but it is (on both attempts); 238 is on active local campaign "Test 238" (2026521), so the test data assumption is probably outdated. | [screenshot](../../artifacts/REG-ART-08-step2.png) |
| REG-ASD-02 | Current, Future and Historical tabs show their content | NEEDS-REVIEW | Expected Details to show "No batch is selected" on Historical, but it shows the first batch's data (also after reload). | [screenshot](../../artifacts/REG-ASD-02-step4.png) |

## Flaky (passed on retry)
None. (REG-ART-04: the first header click was blocked by the open menu, a known quirk; the step passed after moving the mouse away.)

## Auto-updated tests (please review)
None.

## Compared with previous run (regression-20261227-2340)
- New failures: REG-ART-07 (was PASS (flaky) last run, now fails on retry as well; the known Reset bug).
- Fixed: none. REG-ART-08 and REG-ASD-02 still fail (NEEDS-REVIEW, unchanged).

## Test data created
None (all tests read-only; no AUTOQA- records created). The Items with content switch and campaign status filter were restored.

## Could not automate / needs a human
- REG-ART-08: decide whether the stable-data assumption (238 not on a campaign) or the test expectation should change.
- REG-ASD-02: confirm whether auto-selecting the first historic batch is intended.
- Note: one stray forced click opened article 10087's detail view (read-only, no change made).

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| REG-ART-01 | Quick search by name | Articles | P1 | PASS | 20s |
| REG-ART-02 | Quick search by GTIN | Articles | P1 | PASS | 25s |
| REG-ART-03 | Quick search no match | Articles | P2 | PASS | 10s |
| REG-ART-04 | Sort by name | Articles | P2 | PASS | 60s |
| REG-ART-05 | Article details modal | Articles | P2 | PASS | 30s |
| REG-ART-06 | Adv. search article type | Articles | P1 | PASS | 40s |
| REG-ART-07 | Adv. search after Reset | Articles | P1 | FAIL | 200s |
| REG-ART-08 | Adv. search on campaign | Articles | P2 | FAIL | 90s |
| REG-ASD-01 | Items with content switch | Articles | P3 | PASS | 30s |
| REG-ASD-02 | Active store data tabs | Articles | P2 | FAIL | 60s |
| REG-CMP-01 | Search campaigns | Articles | P1 | PASS | 25s |
| REG-CMP-02 | Campaign status filter | Articles | P2 | PASS | 40s |
| REG-CMP-03 | Campaign details | Articles | P1 | PASS | 25s |
| REG-CMP-04 | Campaign tabs | Articles | P2 | PASS | 25s |
| REG-HIE-01 | Search hierarchies | Articles | P2 | PASS | 20s |
| REG-HIE-02 | Expand/collapse node | Articles | P3 | PASS | 20s |
| REG-HIE-03 | Hierarchy details / Detail view | Articles | P2 | PASS | 50s |
