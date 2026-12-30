# Smoke report — 2026-12-30 00:47
**Verdict:** REVIEW
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~05:00
**Totals:** 5 run · 4 passed · 1 failed · 0 flaky · 0 blocked · 0 skipped

## Failures
| ID | Title | Classification | What happened | Evidence |
|---|---|---|---|---|
| SMK-ASD-01 | Active store data page loads with categories and details | NEEDS-REVIEW | Step 2 expected the Details panel to say "No batch is selected" on the Historical tab, but the newest batch (12/29/26 12:26 PM) is auto-selected and its contents (Articles 1, Campaigns 0) are shown; same after retry. | [screenshot](../../artifacts/SMK-ASD-01-step2.png) |

## Flaky (passed on retry)
None.

## Auto-updated tests (please review)
None. The Expected result was not changed. A human should decide whether auto-selecting the newest batch is intended (then update the test) or a regression.

## Compared with previous run (smoke-20261229-0259)
- New failures: none
- Fixed: none (SMK-ASD-01 still fails the same way)

## Test data created
None (read-only run).

## Could not automate / needs a human
- Decide whether SMK-ASD-01 step 2 should be updated (see above).
- Note: direct navigation to `#/articles/article` by URL redirected to Home; tests must go through the menu.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| SMK-ART-01 | Search the stable article by ID and open its details | Articles | P1 | PASS | 110s |
| SMK-ART-02 | Advanced search opens and finds an article by Article Id | Articles | P1 | PASS | 50s |
| SMK-ASD-01 | Active store data page loads with categories and details | Articles | P2 | FAIL (NEEDS-REVIEW) | 60s |
| SMK-CMP-01 | Campaigns list loads and finds the stable campaign | Articles | P1 | PASS | 35s |
| SMK-HIE-01 | Hierarchies tree loads and search shows the path to a node | Articles | P2 | PASS | 30s |
