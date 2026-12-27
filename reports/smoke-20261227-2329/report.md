# Smoke report — 2026-12-27 23:29
**Verdict:** REVIEW
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~04:00
**Totals:** 5 run · 4 passed · 1 failed · 0 flaky · 0 blocked · 0 skipped

## Failures
| ID | Title | Classification | What happened | Evidence |
|---|---|---|---|---|
| SMK-ASD-01 | Active store data page loads with categories and details | NEEDS-REVIEW | Step 2 expected Details to say "No batch is selected" on Historical, but batches exist and the first one is auto-selected (Details showed "Articles (type of article changes)" and "Campaigns"); same after a retry. | [screenshot](../../artifacts/SMK-ASD-01-step2.png) |

Likely data-driven (batches now exist) or a UI change; a human should decide whether the Expected line needs a "batches exist" branch. Expected result not edited.

## Flaky (passed on retry)
None.
## Auto-updated tests (please review)
None.
## Compared with previous run (smoke-20261226-2308)
- New failures: none (SMK-ASD-01 failed the same way last run)
- Fixed: none
## Test data created
None (read-only).
## Could not automate / needs a human
Decision on the SMK-ASD-01 expectation. Note: the open main menu overlaps the page; I moved the mouse off it before clicking rows (known quirk).
## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| SMK-ART-01 | Search the stable article by ID and open its details | Articles | P1 | PASS | 60s |
| SMK-ART-02 | Advanced search finds an article by Article Id | Articles | P1 | PASS | 50s |
| SMK-ASD-01 | Active store data page loads | Articles | P2 | FAIL (NEEDS-REVIEW) | 50s |
| SMK-CMP-01 | Campaigns list loads and finds the stable campaign | Articles | P1 | PASS | 30s |
| SMK-HIE-01 | Hierarchies tree search | Articles | P2 | PASS | 30s |
