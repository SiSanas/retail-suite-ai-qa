# Smoke report — 2027-01-01 00:51
**Verdict:** REVIEW
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~08:00
**Totals:** 5 run · 4 passed · 1 failed · 0 flaky · 0 blocked · 0 skipped

## Failures
| ID | Title | Classification | What happened | Evidence |
|---|---|---|---|---|
| SMK-ASD-01 | Active store data page loads with categories and details | NEEDS-REVIEW | Step 2: expected the Details panel to say "No batch is selected" on the Historical tab, but it showed the newest batch's content ("Articles (type of article changes) 1", "Campaigns 0"); same after one retry. | [screenshot](../../artifacts/SMK-ASD-01-step2.png) |

## Flaky (passed on retry)
None.

## Auto-updated tests (please review)
None. The Expected result was not changed. Someone should decide whether auto-selecting the latest historic batch is intended. If it is, the test's Expected text needs a human edit.

## Compared with previous run (smoke-20261231-0050)
- New failures: none
- Fixed: none (SMK-ASD-01 fails the same way as in the previous run)

## Test data created
None (read-only run).

## Could not automate / needs a human
- SMK-ASD-01: is the auto-selected batch in the Historical tab a deliberate change?
- Observations, not failures: the Home dashboard's Jasper "Report" widgets logged server errors (visualize.js "There was an error on the server") and `assets/jasper/overrides_custom.css` returned 404. No test checks these.
- Open drop-down menu overlay intercepted clicks until the mouse was moved off the menu (a known quirk). Search was submitted with Enter, and the mouse was moved away with a script, to work around it.
- Playwright's hover/click and `browser_wait_for` sometimes returned page state that lagged behind the real page. Every check was confirmed against a fresh snapshot or page text.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| SMK-ART-01 | Search the stable article by ID and open its details | Articles | P1 | PASS | 150s |
| SMK-ART-02 | Advanced search opens and finds an article by Article Id | Articles | P1 | PASS | 70s |
| SMK-ASD-01 | Active store data page loads with categories and details | Articles | P2 | FAIL (NEEDS-REVIEW) | 110s |
| SMK-CMP-01 | Campaigns list loads and finds the stable campaign | Articles | P1 | PASS | 50s |
| SMK-HIE-01 | Hierarchies tree loads and search shows the path to a node | Articles | P2 | PASS | 40s |
