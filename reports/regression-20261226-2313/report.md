# Regression report — 2026-12-26 23:13
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~10:00 (browser time, approx.)
**Totals:** 17 run · 14 passed · 2 failed · 1 flaky · 0 blocked · 0 skipped
(The 14 passed do not include the flaky test; counting it, 15 tests ended in a pass.)

Login worked on the first try (store LIVS confirmed in the header). No AUTOQA data was needed or created.

## Failures
| ID | Title | Classification | What happened | Evidence |
|---|---|---|---|---|
| REG-ART-08 | Advanced search filter Is on campaign = Yes | NEEDS-REVIEW | Expected the result to exclude 238 Banan, but 238 is listed on both attempts (31 rows; 55, 71 and 259 are present). | [screenshot](../../artifacts/REG-ART-08-step2.png) |
| REG-ASD-02 | Current, Future and Historical tabs show their content | NEEDS-REVIEW | Expected Details on the Historical tab to show "No batch is selected", but the Historical tab now lists batches and auto-selects the newest, so Details shows that batch's content (same after reload). | [screenshot](../../artifacts/REG-ASD-02-step4.png) |

Notes:
- REG-ART-08: article 238 itself shows "On promotion campaign" with active local campaign **Test 238 (2026521)**, which also appears under Campaigns. The filter is working; the test's stable-data assumption looks outdated. Expected result not changed.
- REG-ASD-02: the nightly QuickExport batches now exist, so the "No batch is selected" wording may be outdated. It could also be a behaviour change (first batch auto-selected). Needs a human decision. Expected result not changed.

## Flaky (passed on retry)
- REG-ART-07: step 3, the first attempt ignored Article Name=Banan after Reset (about 3,350 unfiltered rows). This is the known quirk from `config/app.md`. The retry returned the 8 Banan rows. Screenshot of the first attempt: [screenshot](../../artifacts/REG-ART-07-step3.png)

## Auto-updated tests (please review)
None.

## Compared with previous run (regression-20261226-0009)
- New failures: **REG-ASD-02** (was PASS; see above).
- Still failing: REG-ART-08 (NEEDS-REVIEW both runs).
- Fixed: none.
- Still flaky: REG-ART-07 (same known quirk).

## Test data created
None. All 17 tests were read-only; no `AUTOQA-` records were created.

## Could not automate / needs a human
- Decide whether REG-ART-08 (campaign "Test 238" on article 238) and REG-ASD-02 (auto-selected historic batch) need test updates or are product issues.

## Run notes / things worth knowing
- **Near-miss, no effect:** in REG-ART-07 I clicked a guessed element ref in the Advanced search modal. It was **Save as selection**, not Search. The "Save search as selection" dialog opened with **Save** disabled and the Name empty. I closed it with its × and did not press Save, so no selection was created. The test was then continued with the correct Search button.
- Searching `238` in the quick search lists `2386711300003 ENTRECOTE BITP SCO` before `238 Banan`, so the exact match is not first. This does not affect any Expected line, but it differs from the known-quirk note.
- Opening an article URL directly right after login redirected to the dashboard, so navigation used the main menu and page reloads.
- Prices and label texts on article 238 changed again (not asserted).

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| REG-ART-01 | Quick search by name returns partial name matches | Articles | P1 | PASS | 20s |
| REG-ART-02 | Quick search by GTIN returns the article | Articles | P1 | PASS | 15s |
| REG-ART-03 | Quick search with no match shows an empty-state message | Articles | P2 | PASS | 10s |
| REG-ART-04 | Sort the article list by name ascending and descending | Articles | P2 | PASS | 75s |
| REG-ART-05 | Article details modal shows read-only basic and store info | Articles | P2 | PASS | 25s |
| REG-ART-06 | Advanced search filter by Article type = Deposit | Articles | P1 | PASS | 40s |
| REG-ART-07 | Advanced search applies a filter entered after Reset | Articles | P1 | PASS (flaky) | 110s |
| REG-ART-08 | Advanced search filter Is on campaign = Yes | Articles | P2 | FAIL (NEEDS-REVIEW) | 90s |
| REG-ASD-01 | Items with content switch shows or hides empty categories | Articles | P3 | PASS | 30s |
| REG-ASD-02 | Current, Future and Historical tabs show their content | Articles | P2 | FAIL (NEEDS-REVIEW) | 80s |
| REG-CMP-01 | Search campaigns by name, ID and with no match | Articles | P1 | PASS | 40s |
| REG-CMP-02 | Campaign status filter includes Expired campaigns | Articles | P2 | PASS | 60s |
| REG-CMP-03 | Open campaign details and filter its articles | Articles | P1 | PASS | 35s |
| REG-CMP-04 | Campaign overview tabs load | Articles | P2 | PASS | 35s |
| REG-HIE-01 | Search hierarchies by ID and with no match | Articles | P2 | PASS | 25s |
| REG-HIE-02 | Expand and collapse a hierarchy node | Articles | P3 | PASS | 20s |
| REG-HIE-03 | Open hierarchy details and switch to Detail view | Articles | P2 | PASS | 60s |
