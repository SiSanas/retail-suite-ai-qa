# Regression report — 2026-12-31 00:53
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~11:30
**Totals:** 17 run · 13 passed · 2 failed · 2 flaky · 0 blocked · 0 skipped

(Flaky tests passed on retry and are counted separately from "passed".)

## Failures
| ID | Title | Classification | What happened | Evidence |
|---|---|---|---|---|
| REG-ART-08 | Advanced search filter Is on campaign = Yes | NEEDS-REVIEW | Expected 238 Banan not to be listed, but it is listed with 55, 71 and 259 on both attempts (238 is on active local campaign "Test 238", 2026521, so the stable-data assumption is likely outdated). | [screenshot](../../artifacts/REG-ART-08-step2.png) |
| REG-ASD-02 | Current, Future and Historical tabs show their content | NEEDS-REVIEW | Expected Details to show "No batch is selected" on the Historical tab, but it shows batch data (Articles 1 / Campaigns 0), also after a reload. | [screenshot](../../artifacts/REG-ASD-02-step4.png) |

## Flaky (passed on retry)
- **REG-ART-06** (Advanced search, Article type = Deposit): the first attempt, after pressing F5 on a page that still held `238` in the quick-search box, returned "No articles found" (the stale quick-search text was probably combined with the filter). A fresh Articles page and a clean search showed 12 rows including 301 and 120, both type Deposit. Evidence of first attempt: [screenshot](../../artifacts/REG-ART-06-step2.png).
- **REG-ART-07** (filter entered after Reset): **the first attempt reproduced the known Reset bug.** After Reset, Article Name=Banan returned the unfiltered assortment (1,193+ rows, starting at 10087 Recipe Article Test 2) instead of ~8 rows. Re-opening Advanced search and pressing Search again returned the 8 Banan rows. By the retry rule this is `PASS (flaky)`, but the underlying behaviour (the first Search after Reset ignores the filter) is still present, so a human should look at it. Previous run recorded this as FAIL / PRODUCT-BUG. Evidence of first attempt: [screenshot](../../artifacts/REG-ART-07-step3.png).

## Auto-updated tests (please review)
None.

## Compared with previous run (reports/regression-20261230-0052)
- New failures: none.
- Fixed / changed status: REG-ART-07 (FAIL → PASS flaky; see above, the bug is likely still there), REG-ART-06 (PASS → PASS flaky).
- Still failing: REG-ART-08, REG-ASD-02 (both NEEDS-REVIEW, same behaviour as before).

## Test data created
None. All tests were read-only. Settings changed temporarily were restored: Items with content switch ON; campaign status filter Active only; hierarchy page left in List View.

## Could not automate / needs a human
- REG-ART-08: decide whether the test data assumption (238 not on a campaign) should be updated or whether the campaign "Test 238" (2026521) should be removed.
- REG-ASD-02: decide whether "No batch is selected" is still the intended behaviour on the Historical tab when batches exist.
- REG-ART-07: decide whether the Reset bug is fixed or just intermittent.

## Notes
- Hash-URL navigation did not change the route; I used the menu instead. The open menu overlay blocked clicks several times, so I moved the mouse off it (`#overlay`) as per the known quirk.
- REG-CMP-03: I opened the 2014233 row from the Active-only list (2 rows) rather than typing 2014233 into the search first; all expected results were observed.
- The browser console logged errors throughout the run (35 by the end); I did not investigate them.
- Extra snapshot files `artifacts/snap-*.md` were saved while reading pages; only the `REG-*.png` files are evidence.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| REG-ART-01 | Quick search by name returns partial name matches | Articles | P1 | PASS | 20s |
| REG-ART-02 | Quick search by GTIN returns the article | Articles | P1 | PASS | 15s |
| REG-ART-03 | Quick search with no match shows an empty-state message | Articles | P2 | PASS | 10s |
| REG-ART-04 | Sort the article list by name ascending and descending | Articles | P2 | PASS | 75s |
| REG-ART-05 | Article details modal shows read-only basic and store info | Articles | P2 | PASS | 30s |
| REG-ART-06 | Advanced search filter by Article type = Deposit | Articles | P1 | PASS (flaky) | 110s |
| REG-ART-07 | Advanced search applies a filter entered after Reset | Articles | P1 | PASS (flaky) | 150s |
| REG-ART-08 | Advanced search filter Is on campaign = Yes | Articles | P2 | FAIL (NEEDS-REVIEW) | 75s |
| REG-ASD-01 | Items with content switch shows or hides empty categories | Articles | P3 | PASS | 25s |
| REG-ASD-02 | Current, Future and Historical tabs show their content | Articles | P2 | FAIL (NEEDS-REVIEW) | 60s |
| REG-CMP-01 | Search campaigns by name, ID and with no match | Articles | P1 | PASS | 30s |
| REG-CMP-02 | Campaign status filter includes Expired campaigns | Articles | P2 | PASS | 90s |
| REG-CMP-03 | Open campaign details and filter its articles | Articles | P1 | PASS | 25s |
| REG-CMP-04 | Campaign overview tabs load | Articles | P2 | PASS | 30s |
| REG-HIE-01 | Search hierarchies by ID and with no match | Articles | P2 | PASS | 25s |
| REG-HIE-02 | Expand and collapse a hierarchy node | Articles | P3 | PASS | 25s |
| REG-HIE-03 | Open hierarchy details and switch to Detail view | Articles | P2 | PASS | 60s |
