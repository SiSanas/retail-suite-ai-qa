# Regression report — 2026-11-29 01:01
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~10:00 (estimated from browser timestamps)
**Totals:** 17 run · 15 passed · 1 failed · 1 flaky · 0 blocked · 0 skipped

(The 15 passed does not include the flaky test; REG-ART-07 is counted once, under flaky.)

## Failures
| ID | Title | Classification | What happened | Evidence |
|---|---|---|---|---|
| REG-ART-08 | Advanced search filter Is on campaign = Yes | ENVIRONMENT | Expected `238` Banan not to be in the "Is on campaign = Yes" list, but it was (also on retry), because 238 is on active local campaign 2026475 "test 66565" (ends 11/30/26). | [screenshot](../../artifacts/REG-ART-08-step2.png) |

Note: 55 DOMESTOS, 71 Test8 and 259 Vilka doningar were present as expected. The test's assumption that 238 is not on a campaign no longer holds; this will probably clear itself after the campaign ends on 11/30/26, or the Expected line needs a human decision. I did not change it.

## Flaky (passed on retry)
- REG-ART-07: the first search after Reset ignored Article Name = Banan (unfiltered list, first row 240 Oxfilé). The retry returned the 8-row Banan list. This is the known quirk, still intermittent. Evidence: [screenshot](../../artifacts/REG-ART-07-step3.png)

## Auto-updated tests (please review)
None.

## Compared with previous run (regression-20261128-0237)
- New failures: none
- Fixed: none
- Unchanged: REG-ART-08 still fails (ENVIRONMENT); REG-ART-07 still flaky.

## Test data created
None (read-only run). No `AUTOQA-` records were created.

## Could not automate / needs a human
- Decide what to do about REG-ART-08 (see the note above).
- The Active store data > Current tab shows labels to print (36). They were not touched.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| REG-ART-01 | Quick search by name returns partial name matches | Articles | P1 | PASS | 20s |
| REG-ART-02 | Quick search by GTIN returns the article | Articles | P1 | PASS | 15s |
| REG-ART-03 | Quick search with no match shows an empty-state message | Articles | P2 | PASS | 10s |
| REG-ART-04 | Sort the article list by name ascending and descending | Articles | P2 | PASS | 60s |
| REG-ART-05 | Article details modal shows read-only basic and store info | Articles | P2 | PASS | 40s |
| REG-ART-06 | Advanced search filter by Article type = Deposit | Articles | P1 | PASS | 45s |
| REG-ART-07 | Advanced search applies a filter entered after Reset | Articles | P1 | PASS (flaky) | 100s |
| REG-ART-08 | Advanced search filter Is on campaign = Yes | Articles | P2 | FAIL (ENVIRONMENT) | 100s |
| REG-ASD-01 | Items with content switch shows or hides empty categories | Articles | P3 | PASS | 25s |
| REG-ASD-02 | Current, Future and Historical tabs show their content | Articles | P2 | PASS | 30s |
| REG-CMP-01 | Search campaigns by name, ID and with no match | Articles | P1 | PASS | 30s |
| REG-CMP-02 | Campaign status filter includes Expired campaigns | Articles | P2 | PASS | 60s |
| REG-CMP-03 | Open campaign details and filter its articles | Articles | P1 | PASS | 40s |
| REG-CMP-04 | Campaign overview tabs load | Articles | P2 | PASS | 35s |
| REG-HIE-01 | Search hierarchies by ID and with no match | Articles | P2 | PASS | 30s |
| REG-HIE-02 | Expand and collapse a hierarchy node | Articles | P3 | PASS | 20s |
| REG-HIE-03 | Open hierarchy details and switch to Detail view | Articles | P2 | PASS | 50s |
