# Regression report — 2026-12-25 00:20
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~09:00 (per-test durations in results.csv are approximate)
**Totals:** 17 run · 15 passed · 1 failed · 1 flaky · 0 blocked · 0 skipped

## Failures
| ID | Title | Classification | What happened | Evidence |
|---|---|---|---|---|
| REG-ART-08 | Advanced search filter Is on campaign = Yes | NEEDS-REVIEW | Expected the list to exclude `238` Banan, but it was listed on both attempts (55, 71 and 259 were listed correctly). | [screenshot](../../artifacts/REG-ART-08-step2.png) |

Note on REG-ART-08: article 238 is now on active local campaign 2026521 "Test 238" (12/23/26–1/5/27). This was seen on the 238 details page, in the Campaigns grid and in "Top 5 active campaign articles". The filter looks correct and the stable-data assumption looks outdated. I did not change the Expected result. A human should decide whether to remove that campaign or update the test.

## Flaky (passed on retry)
- REG-ART-07 — Step 3: after Reset, the Article Name = Banan filter was ignored on the first attempt (3,298 unfiltered rows; [screenshot](../../artifacts/REG-ART-07-step3.png)). The retry, after a 3 s wait, returned 8 Banan rows. This is the known quirk "filter entered after Reset is ignored". It failed on both attempts in the previous run, so it is intermittent and worth a developer look.

## Auto-updated tests (please review)
None.

## Compared with previous run (regression-20261223-2337)
- New failures: none.
- Fixed: REG-ART-07 (FAIL/PRODUCT-BUG last time; PASS (flaky) now).
- Unchanged: REG-ART-08 still fails as NEEDS-REVIEW, with the same cause.

## Test data created
None. All tests were read-only. The UI settings changed during the run were restored: Items with content switch ON, campaign status filter Active only, hierarchy view List View.

## Could not automate / needs a human
- The REG-ART-08 stable-data decision above.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| REG-ART-01 | Quick search by name returns partial name matches | Articles | P1 | PASS | 35s |
| REG-ART-02 | Quick search by GTIN returns the article | Articles | P1 | PASS | 15s |
| REG-ART-03 | Quick search with no match shows an empty-state message | Articles | P2 | PASS | 10s |
| REG-ART-04 | Sort the article list by name ascending and descending | Articles | P2 | PASS | 60s |
| REG-ART-05 | Article details modal shows read-only basic and store info | Articles | P2 | PASS | 25s |
| REG-ART-06 | Advanced search filter by Article type = Deposit | Articles | P1 | PASS | 40s |
| REG-ART-07 | Advanced search applies a filter entered after Reset | Articles | P1 | PASS (flaky) | 120s |
| REG-ART-08 | Advanced search filter Is on campaign = Yes | Articles | P2 | FAIL (NEEDS-REVIEW) | 80s |
| REG-ASD-01 | Items with content switch shows or hides empty categories | Articles | P3 | PASS | 25s |
| REG-ASD-02 | Current, Future and Historical tabs show their content | Articles | P2 | PASS | 25s |
| REG-CMP-01 | Search campaigns by name, ID and with no match | Articles | P1 | PASS | 25s |
| REG-CMP-02 | Campaign status filter includes Expired campaigns | Articles | P2 | PASS | 40s |
| REG-CMP-03 | Open campaign details and filter its articles | Articles | P1 | PASS | 25s |
| REG-CMP-04 | Campaign overview tabs load | Articles | P2 | PASS | 25s |
| REG-HIE-01 | Search hierarchies by ID and with no match | Articles | P2 | PASS | 15s |
| REG-HIE-02 | Expand and collapse a hierarchy node | Articles | P3 | PASS | 20s |
| REG-HIE-03 | Open hierarchy details and switch to Detail view | Articles | P2 | PASS | 50s |
