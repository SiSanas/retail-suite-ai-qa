# Regression report — 2027-01-02 00:57
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~08:00
**Totals:** 17 run · 14 passed · 2 failed · 1 flaky · 0 blocked · 0 skipped
(the 1 flaky test, REG-ART-07, passed on retry and is not counted in "passed")

## Failures
| ID | Title | Classification | What happened | Evidence |
|---|---|---|---|---|
| REG-ART-08 | Advanced search Is on campaign = Yes | NEEDS-REVIEW | Expected 238 Banan to be absent; it is listed (on both attempts), most likely because it is on active local campaign 2026521 "Test 238". | [screenshot](../../artifacts/REG-ART-08-step2.png) |
| REG-ASD-02 | Current, Future and Historical tabs | NEEDS-REVIEW | Expected Details to show "No batch is selected" on the Historical tab; it shows batch data (Campaigns 0, "1 total") (also on retry). | [screenshot](../../artifacts/REG-ASD-02-step4.png) |

## Flaky (passed on retry)
- REG-ART-07: after Reset, the first Search in step 3 returned the unfiltered assortment (known Reset bug, see config/app.md). Reopening Advanced search and searching again returned the 8 Banan rows. [screenshot](../../artifacts/REG-ART-07-step3.png)

## Auto-updated tests (please review)
None.

## Compared with previous run (regression-20270101-0052)
- New failures: none
- Fixed: none
- Unchanged: REG-ART-08 and REG-ASD-02 still fail (NEEDS-REVIEW); REG-ART-07 is still flaky.

## Test data created
None. All tests were read-only. Temporary UI state: the campaign status filter was changed and restored to Active only; the Items with content switch was toggled and left ON; the hierarchy view was switched to Detail view and left in List View.

## Could not automate / needs a human
- REG-ART-08: a human should decide whether "238 Banan" is expected on an active campaign (local campaign 2026521 "Test 238" is Active until 1/5/27), so the test's data assumption or its Expected line needs review.
- REG-ASD-02: a human should decide whether the Historical tab should preselect no batch, or whether the app now preselects the latest batch.
- REG-ART-07: the Reset bug is a product issue for the app team to triage.

## Notes
- Tooling: several `browser_snapshot` files were saved under `artifacts/snap-*.md` as working evidence; a stray `_snap-art05.md` is also in this report folder (could not be deleted from the session). They are not test results.
- In REG-ART-05 the search for `238` listed 2386711300003 ENTRECOTE BITP SCO above 238 Banan (the known quirk says the exact match comes first). No Expected line covered the order, so it was not counted as a failure.
- The browser console logged errors throughout the run (33 by the end); they were not asserted on.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| REG-ART-01 | Quick search by name returns partial name matches | Articles | P1 | PASS | 30s |
| REG-ART-02 | Quick search by GTIN returns the article | Articles | P1 | PASS | 20s |
| REG-ART-03 | Quick search with no match shows an empty-state message | Articles | P2 | PASS | 10s |
| REG-ART-04 | Sort the article list by name ascending and descending | Articles | P2 | PASS | 60s |
| REG-ART-05 | Article details modal shows read-only basic and store info | Articles | P2 | PASS | 45s |
| REG-ART-06 | Advanced search filter by Article type = Deposit | Articles | P1 | PASS | 50s |
| REG-ART-07 | Advanced search applies a filter entered after Reset | Articles | P1 | PASS (flaky) | 110s |
| REG-ART-08 | Advanced search filter Is on campaign = Yes | Articles | P2 | FAIL | 75s |
| REG-ASD-01 | Items with content switch shows or hides empty categories | Articles | P3 | PASS | 30s |
| REG-ASD-02 | Current, Future and Historical tabs show their content | Articles | P2 | FAIL | 60s |
| REG-CMP-01 | Search campaigns by name, ID and with no match | Articles | P1 | PASS | 35s |
| REG-CMP-02 | Campaign status filter includes Expired campaigns | Articles | P2 | PASS | 60s |
| REG-CMP-03 | Open campaign details and filter its articles | Articles | P1 | PASS | 30s |
| REG-CMP-04 | Campaign overview tabs load | Articles | P2 | PASS | 25s |
| REG-HIE-01 | Search hierarchies by ID and with no match | Articles | P2 | PASS | 20s |
| REG-HIE-02 | Expand and collapse a hierarchy node | Articles | P3 | PASS | 30s |
| REG-HIE-03 | Open hierarchy details and switch to Detail view | Articles | P2 | PASS | 60s |
