# Regression report — 2026-11-30 01:46
**Environment:** http://rsposmainproxy/retailsuite/store/# (store LIVS)   **Duration:** ~10:30
**Totals:** 17 run · 15 passed · 1 failed · 1 flaky · 0 blocked · 0 skipped

## Failures
| ID | Title | Classification | What happened | Evidence |
|---|---|---|---|---|
| REG-ART-08 | Advanced search filter Is on campaign = Yes | ENVIRONMENT | Expected 238 Banan not in the list, but it is listed (27 rows) because it is on active local campaign 2026475 "test 66565" (ends 11/30/26); same on retry. | [screenshot](../../artifacts/REG-ART-08-step2.png) |

## Flaky (passed on retry)
- **REG-ART-07** (two retries, one per step):
  - Step 1: first search returned "No articles found". The Advanced search modal still had Article type = Deposit from REG-ART-06, so this was test-order state leakage, not a product defect. After clearing Article type, only `238 Banan` was listed. Evidence: [screenshot](../../artifacts/REG-ART-07-step1.png).
  - Step 3: after Reset, the first Article Name = Banan search was ignored (3,342 unfiltered rows, first row 240 Oxfilé). The retry returned the 8 Banan rows with 238 first. This is the known Reset behaviour (config/app.md), still intermittent. Evidence: [screenshot](../../artifacts/REG-ART-07-step3.png).

## Auto-updated tests (please review)
None.

## Compared with previous run (regression-20261129-0101)
- New failures: none.
- Fixed: none.
- Unchanged: REG-ART-08 still fails as ENVIRONMENT. REG-ART-07 is flaky again.

## Test data created
None. This run was read-only. The Campaigns status filter and the "Items with content" switch were restored to their original state.

## Could not automate / needs a human
- REG-ART-08 expects 238 Banan to be off any campaign, but its local campaign 2026475 runs until 11/30/26 (today). Re-check after the campaign ends, or decide whether the test should use another "not on campaign" article.
- REG-ART-07 step 1 depends on a clean Advanced search modal. After REG-ART-06 the modal keeps its previous filters until the page is reloaded. Consider adding a reload step.
- A real F5 reload didn't take effect in this browser session. "Reload" steps were done by navigating to the base URL and reopening Articles, which gave a fresh Advanced search form.
- Minor count drift, not failures: REG-ART-06 returned 11 rows (10 on 2026-11-14) and REG-ART-08 returned 27 rows (30 on 2026-11-14). Both assertions were "limited list".
- Durations are approximate (taken from step timestamps).

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| REG-ART-01 | Quick search by name returns partial name matches | Articles | P1 | PASS | ~15s |
| REG-ART-02 | Quick search by GTIN returns the article | Articles | P1 | PASS | ~8s |
| REG-ART-03 | Quick search with no match shows an empty-state message | Articles | P2 | PASS | ~8s |
| REG-ART-04 | Sort the article list by name ascending and descending | Articles | P2 | PASS | ~55s |
| REG-ART-05 | Article details modal shows read-only basic and store info | Articles | P2 | PASS | ~25s |
| REG-ART-06 | Advanced search filter by Article type = Deposit | Articles | P1 | PASS | ~60s |
| REG-ART-07 | Advanced search applies a filter entered after Reset | Articles | P1 | PASS (flaky) | ~130s |
| REG-ART-08 | Advanced search filter Is on campaign = Yes | Articles | P2 | FAIL (ENVIRONMENT) | ~60s |
| REG-ASD-01 | Items with content switch shows or hides empty categories | Articles | P3 | PASS | ~35s |
| REG-ASD-02 | Current, Future and Historical tabs show their content | Articles | P2 | PASS | ~25s |
| REG-CMP-01 | Search campaigns by name, ID and with no match | Articles | P1 | PASS | ~25s |
| REG-CMP-02 | Campaign status filter includes Expired campaigns | Articles | P2 | PASS | ~40s |
| REG-CMP-03 | Open campaign details and filter its articles | Articles | P1 | PASS | ~40s |
| REG-CMP-04 | Campaign overview tabs load | Articles | P2 | PASS | ~25s |
| REG-HIE-01 | Search hierarchies by ID and with no match | Articles | P2 | PASS | ~25s |
| REG-HIE-02 | Expand and collapse a hierarchy node | Articles | P3 | PASS | ~35s |
| REG-HIE-03 | Open hierarchy details and switch to Detail view | Articles | P2 | PASS | ~55s |
