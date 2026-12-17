# Regression report — 2026-12-17 23:32
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~10:40 (approximate)
**Totals:** 17 run · 16 passed · 0 failed · 1 flaky · 0 blocked · 0 skipped

Login worked, store LIVS was selected, and the header showed LIVS. The report folder name uses an assumed local time of UTC+1, because the shell (`date`) was not permitted in this run. Durations in the tables are approximate and were estimated from artifact timestamps.

## Failures
None.

## Flaky (passed on retry)
| ID | Step | First attempt | Retry |
|---|---|---|---|
| REG-ART-07 | 1 | Advanced search with Article Id `238` returned "No articles found" ([screenshot](../../artifacts/REG-ART-07-step1.png)) | Returned `238 Banan` after reloading the page |
| REG-ART-07 | 3 | After Reset, Article Name `Banan` returned 3,319 rows, which is the unfiltered assortment ([screenshot](../../artifacts/REG-ART-07-step3.png)) | Returned exactly the 8 Banan rows, `238 Banan` among them |

The first attempt at step 3 matches the product bug recorded in this test's Notes (a filter entered after Reset is ignored). The retry passed, so the bug is intermittent and was not fixed. It still needs a human to look at it.

Possible cause of the step 1 failure: my F5 key presses did not appear to reload the page (element refs and field contents were unchanged). A filter left over from REG-ART-06 (Article type = Deposit) may therefore have carried over. This is a hypothesis, not a confirmed cause.

## Auto-updated tests (please review)
None.

## Compared with previous run (regression-20261217-0123)
- New failures: none.
- Fixed: all 17 tests. The previous run had every test `BLOCKED` / `ENVIRONMENT` ("App unreachable"), and this run executed all of them.
- This does not compare against the last run in which the tests actually ran, so a real regression since then would not show here.

## Test data created
None. The run was read-only. The Campaigns status filter was changed (Expired ticked) and restored to Active only.

## Could not automate / needs a human
- REG-ART-07: investigate the intermittent "filter ignored after Reset" behaviour (see Flaky).
- Deviations from the written steps, which could affect how much the results prove:
  - F5 did not reload the page, so the "reload the page" part of REG-ART-06 / 07 / 08 step 1 was not a true reload. The Advanced search form was clean (Article type empty, Status "Created, Active") whenever I checked it.
  - For REG-ART-02 to 05, I searched from the already-open Articles page instead of reopening Articles > Articles from the menu each time.
  - For REG-CMP-02 to 04 and REG-HIE-02 / 03, I did not re-verify the step 1 "Expected" text beyond the grid, tree or search box being visible.
- Housekeeping: temporary snapshot files named `artifacts/tmp-*.md` remain from this run. They can be deleted, and I couldn't delete them without a shell.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| REG-ART-01 | Quick search by name returns partial name matches | Articles | P1 | PASS | ~15s |
| REG-ART-02 | Quick search by GTIN returns the article | Articles | P1 | PASS | ~12s |
| REG-ART-03 | Quick search with no match shows an empty-state message | Articles | P2 | PASS | ~8s |
| REG-ART-04 | Sort the article list by name ascending and descending | Articles | P2 | PASS | ~40s |
| REG-ART-05 | Article details modal shows read-only basic and store info | Articles | P2 | PASS | ~20s |
| REG-ART-06 | Advanced search filter by Article type = Deposit | Articles | P1 | PASS | ~35s |
| REG-ART-07 | Advanced search applies a filter entered after Reset | Articles | P1 | PASS (flaky) | ~150s |
| REG-ART-08 | Advanced search filter Is on campaign = Yes | Articles | P2 | PASS | ~40s |
| REG-ASD-01 | Items with content switch shows or hides empty categories | Articles | P3 | PASS | ~25s |
| REG-ASD-02 | Current Future and Historical tabs show their content | Articles | P2 | PASS | ~25s |
| REG-CMP-01 | Search campaigns by name ID and with no match | Articles | P1 | PASS | ~50s |
| REG-CMP-02 | Campaign status filter includes Expired campaigns | Articles | P2 | PASS | ~60s |
| REG-CMP-03 | Open campaign details and filter its articles | Articles | P1 | PASS | ~35s |
| REG-CMP-04 | Campaign overview tabs load | Articles | P2 | PASS | ~30s |
| REG-HIE-01 | Search hierarchies by ID and with no match | Articles | P2 | PASS | ~25s |
| REG-HIE-02 | Expand and collapse a hierarchy node | Articles | P3 | PASS | ~25s |
| REG-HIE-03 | Open hierarchy details and switch to Detail view | Articles | P2 | PASS | ~60s |
