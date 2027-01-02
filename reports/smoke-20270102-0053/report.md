# Smoke report — 2027-01-02 00:53
**Verdict:** REVIEW
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~04:00
**Totals:** 5 run · 4 passed · 1 failed · 0 flaky · 0 blocked · 0 skipped

## Failures
| ID | Title | Classification | What happened | Evidence |
|---|---|---|---|---|
| SMK-ASD-01 | Active store data page loads with categories and details | NEEDS-REVIEW | Step 2: expected the Details panel to say "No batch is selected" on the Historical tab, but it showed the contents of the newest historic batch (12/30/26 QuickExport, 1 article); same after retry. | [screenshot](../../artifacts/SMK-ASD-01-step2.png) |

Note: a historic batch now exists in the test data, and the app appears to auto-select the newest one. This may be a data change rather than a regression, so a human should decide whether the Expected text needs updating. Not healed, because Expected results are never changed to make a test pass.

## Flaky (passed on retry)
None.

## Auto-updated tests (please review)
None.

## Compared with previous run (smoke-20270101-0051)
- New failures: none
- Fixed: none (SMK-ASD-01 failed the same way in the previous run)

## Test data created
None (read-only run).

## Could not automate / needs a human
- SMK-ASD-01 expectation vs. current data (see above).
- The open main-menu drop-down covered the page (Search button, list rows); worked around by submitting with Enter and dismissing the overlay.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| SMK-ART-01 | Search the stable article by ID and open its details | Articles | P1 | PASS | 90s |
| SMK-ART-02 | Advanced search opens and finds an article by Article Id | Articles | P1 | PASS | 30s |
| SMK-ASD-01 | Active store data page loads with categories and details | Articles | P2 | FAIL (NEEDS-REVIEW) | 40s |
| SMK-CMP-01 | Campaigns list loads and finds the stable campaign | Articles | P1 | PASS | 25s |
| SMK-HIE-01 | Hierarchies tree loads and search shows the path to a node | Articles | P2 | PASS | 25s |
