# Smoke report — 2026-12-08 07:12
**Verdict:** GO
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~03:30
**Totals:** 5 run · 5 passed · 0 failed · 1 flaky · 0 blocked · 0 skipped

## Failures
None.

## Flaky (passed on retry)
| ID | What happened |
|---|---|
| SMK-ART-01 (step 3) | Right after clicking the `238 Banan` row, the Prices section showed only "Empty" (GTIN still "Loading..."). After a 3 s wait the "Active price" column appeared with Sales price 21.00. Looks like slow loading, not a behaviour change. [screenshot](../../artifacts/SMK-ART-01-step3.png) |

## Auto-updated tests (please review)
None.

## Compared with previous run (smoke-20261207-0125)
- New failures: none
- Fixed: none (previous run was 5/5 PASS)
- Note: SMK-ART-01 was a clean PASS last time and is flaky this time (slow Prices load).

## Test data created
None (read-only run).

## Could not automate / needs a human
Nothing. Note: the Bash tool was denied for reading test cases in bulk, so they were read with the file reader instead; this did not affect results.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| SMK-ART-01 | Search the stable article by ID and open its details | Articles | P1 | PASS (flaky) | 95s |
| SMK-ART-02 | Advanced search opens and finds an article by Article Id | Articles | P1 | PASS | 35s |
| SMK-ASD-01 | Active store data page loads with categories and details | Articles | P2 | PASS | 20s |
| SMK-CMP-01 | Campaigns list loads and finds the stable campaign | Articles | P1 | PASS | 25s |
| SMK-HIE-01 | Hierarchies tree loads and search shows the path to a node | Articles | P2 | PASS | 20s |
