# Smoke report — 2026-12-31 00:50
**Verdict:** REVIEW
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~03:00 (approx.)
**Totals:** 5 run · 4 passed · 1 failed · 0 flaky · 0 blocked · 0 skipped

## Failures
| ID | Title | Classification | What happened | Evidence |
|---|---|---|---|---|
| SMK-ASD-01 | Active store data page loads with categories and details | NEEDS-REVIEW | Step 2 expected the Details panel to say "No batch is selected" on the Historical tab, but the newest batch was auto-selected and its contents were shown (same after retry); the grid and columns were as expected. | [screenshot](../../artifacts/SMK-ASD-01-step2.png) |

## Flaky (passed on retry)
None.

## Auto-updated tests (please review)
None. (SMK-ASD-01 was not healed: the Expected result would have to change, which is not allowed.)

## Compared with previous run (smoke-20261230-0047)
- New failures: none
- Fixed: none (SMK-ASD-01 still fails the same way)

## Test data created
None (read-only run).

## Could not automate / needs a human
- SMK-ASD-01: decide whether auto-selecting the newest historic batch is intended. If yes, update the Expected result by hand; if not, it is a product bug.
- Note: opening the Articles drop-down leaves an overlay that blocks clicks on page content; hovering the overlay closes it (known quirk).

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| SMK-ART-01 | Search the stable article by ID and open its details | Articles | P1 | PASS | 70s |
| SMK-ART-02 | Advanced search opens and finds an article by Article Id | Articles | P1 | PASS | 25s |
| SMK-ASD-01 | Active store data page loads with categories and details | Articles | P2 | FAIL (NEEDS-REVIEW) | 30s |
| SMK-CMP-01 | Campaigns list loads and finds the stable campaign | Articles | P1 | PASS | 20s |
| SMK-HIE-01 | Hierarchies tree loads and search shows the path to a node | Articles | P2 | PASS | 20s |
