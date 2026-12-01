# Smoke report — 2026-12-01 09:36
**Verdict:** GO
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~03:00
**Totals:** 5 run · 5 passed · 0 failed · 0 flaky · 0 blocked · 0 skipped

## Failures
None.

## Flaky (passed on retry)
None.

## Auto-updated tests (please review)
None.

## Compared with previous run (smoke-20261130-0135)
- New failures: none
- Fixed: none (all 5 passed in both runs)

## Test data created
None (read-only run).

## Could not automate / needs a human
Nothing. Notes on how the run went:
- Login worked with the injected credentials; the store was set to LIVS via the drop-down filter as required.
- SMK-ART-01: the first click on the `238 Banan` row was blocked by the open Articles drop-down (known quirk). It passed after moving the mouse off the menu, so it is not counted as a retry.
- SMK-ART-02: the Advanced search modal closed itself after Search (a known variant).
- Some steps were checked by reading the page text rather than a visible snapshot (for example the "Basic info" heading is reported as hidden by Playwright even though its content was present). The values were still observed on the page.
- A screenshot `artifacts/SMK-ART-01-step3.png` was taken for step 3 as evidence, not because of a failure.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| SMK-ART-01 | Search the stable article by ID and open its details | Articles | P1 | PASS | 95s |
| SMK-ART-02 | Advanced search opens and finds an article by Article Id | Articles | P1 | PASS | 20s |
| SMK-ASD-01 | Active store data page loads with categories and details | Articles | P2 | PASS | 15s |
| SMK-CMP-01 | Campaigns list loads and finds the stable campaign | Articles | P1 | PASS | 15s |
| SMK-HIE-01 | Hierarchies tree loads and search shows the path to a node | Articles | P2 | PASS | 10s |
