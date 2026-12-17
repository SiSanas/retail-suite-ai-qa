# Smoke report — 2026-12-17 23:17
**Verdict:** GO
**Environment:** http://rsposmainproxy/retailsuite/store/#   **Duration:** ~03:30
**Totals:** 5 run · 5 passed · 0 failed · 0 flaky · 0 blocked · 0 skipped

## Failures
None.

## Flaky (passed on retry)
None.

## Auto-updated tests (please review)
None.

## Compared with previous run (smoke-20261217-0123)
- New failures: none
- Fixed: all 5 tests (previous run was BLOCKED, ENVIRONMENT: Base URL returned HTTP 404)

## Test data created
None (read-only run).

## Could not automate / needs a human
- Housekeeping: `artifacts/SMK-ART-01-step3.png` is a stray screenshot of a passing step (the shell `rm` was not permitted). It can be deleted. The `artifacts/evidence-SMK-*` screenshots are evidence for passing steps, not failures.
- Run notes: login succeeded with the store set to LIVS. The open menu drop-down covered rows in SMK-ART-01 (known quirk), so I hovered the menu overlay before clicking. A hidden duplicate "Basic info" heading made a `wait_for` time out. The details were visible on screen and the step passed without a retry.
- Direct URL navigation to `#/articles/article` stayed on the dashboard, so I used the menu instead.

## All results
| ID | Title | Module | Priority | Status | Duration |
|---|---|---|---|---|---|
| SMK-ART-01 | Search the stable article by ID and open its details | Articles | P1 | PASS | 30s |
| SMK-ART-02 | Advanced search opens and finds an article by Article Id | Articles | P1 | PASS | 25s |
| SMK-ASD-01 | Active store data page loads with categories and details | Articles | P2 | PASS | 20s |
| SMK-CMP-01 | Campaigns list loads and finds the stable campaign | Articles | P1 | PASS | 20s |
| SMK-HIE-01 | Hierarchies tree loads and search shows the path to a node | Articles | P2 | PASS | 15s |
