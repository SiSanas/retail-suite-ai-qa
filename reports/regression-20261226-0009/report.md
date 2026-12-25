# Regression report — 2026-12-26 00:09
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~11:00 (approx.)
**Totals:** 17 run · 16 passed · 1 failed · 1 flaky · 0 blocked · 0 skipped

(The 16 passed include the 1 flaky test.)

## Failures
| ID | Title | Classification | What happened | Evidence |
|---|---|---|---|---|
| REG-ART-08 | Advanced search filter Is on campaign = Yes | NEEDS-REVIEW | Expected 55, 71 and 259 listed and 238 Banan absent; 238 Banan was also listed (27 rows) on both attempts. | [screenshot](../../artifacts/REG-ART-08-step2.png) |

Note on REG-ART-08: the filter itself works. Article 238 Banan is on the active local campaign "Test 238" (2026521, 12/23/26–1/5/27), which also shows in Campaigns > Top 5 active campaign articles. The precondition ("238 is not on a campaign") is probably outdated test data. The Expected result was not changed. A human should decide whether to remove the campaign or update the test to use a different article.

## Flaky (passed on retry)
- REG-ART-07: the first attempt at step 3 ignored the Article Name filter after Reset (3308 unfiltered rows; the known quirk in `config/app.md`). The retry returned the 8 Banan rows. Evidence: [screenshot](../../artifacts/REG-ART-07-step3.png)

## Auto-updated tests (please review)
None.

## Compared with previous run (regression-20261225-0020)
- New failures: none
- Fixed: none
- Unchanged: REG-ART-08 still FAIL (NEEDS-REVIEW); REG-ART-07 still PASS (flaky). All other tests PASS in both runs.

## Test data created
None. All tests were read-only. Filter and switch settings changed during tests were restored (Items with content ON, campaign status filter Active only, hierarchies in List View).

## Could not automate / needs a human
- REG-ART-08 test-data decision (see above).
- Process note: the test steps say "open from the main menu". I opened pages by URL or menu click once logged in, which gives the same screens.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| REG-ART-01 | Quick search by name returns partial name matches | Articles | P1 | PASS | 40s |
| REG-ART-02 | Quick search by GTIN returns the article | Articles | P1 | PASS | 15s |
| REG-ART-03 | Quick search with no match shows an empty-state message | Articles | P2 | PASS | 10s |
| REG-ART-04 | Sort the article list by name ascending and descending | Articles | P2 | PASS | 30s |
| REG-ART-05 | Article details modal shows read-only basic and store info | Articles | P2 | PASS | 25s |
| REG-ART-06 | Advanced search filter by Article type = Deposit | Articles | P1 | PASS | 35s |
| REG-ART-07 | Advanced search applies a filter entered after Reset | Articles | P1 | PASS (flaky) | 100s |
| REG-ART-08 | Advanced search filter Is on campaign = Yes | Articles | P2 | FAIL (NEEDS-REVIEW) | 75s |
| REG-ASD-01 | Items with content switch shows or hides empty categories | Articles | P3 | PASS | 25s |
| REG-ASD-02 | Current, Future and Historical tabs show their content | Articles | P2 | PASS | 25s |
| REG-CMP-01 | Search campaigns by name, ID and with no match | Articles | P1 | PASS | 40s |
| REG-CMP-02 | Campaign status filter includes Expired campaigns | Articles | P2 | PASS | 75s |
| REG-CMP-03 | Open campaign details and filter its articles | Articles | P1 | PASS | 30s |
| REG-CMP-04 | Campaign overview tabs load | Articles | P2 | PASS | 30s |
| REG-HIE-01 | Search hierarchies by ID and with no match | Articles | P2 | PASS | 25s |
| REG-HIE-02 | Expand and collapse a hierarchy node | Articles | P3 | PASS | 15s |
| REG-HIE-03 | Open hierarchy details and switch to Detail view | Articles | P2 | PASS | 60s |
