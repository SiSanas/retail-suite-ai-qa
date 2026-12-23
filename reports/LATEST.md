# Retail Suite nightly QA - 2026-12-24 00:37

| Suite | Total | Passed | Failed | Blocked | Skipped | Result |
|---|---|---|---|---|---|---|
| smoke | 5 | 5 | 0 | 0 | 0 | PASS |
| regression | 17 | 15 | 2 | 0 | 0 | **FAIL** |

## Failures
- **REG-ART-07** Advanced search applies a filter entered after Reset: FAIL PRODUCT-BUG - Step 1 first attempt returned No articles found (passed on retry after fresh load: only 238). Step 3: Article Name=Banan after Reset ignored (full unfiltered assortment) on first try and on retry. Known quirk; see artifacts/REG-ART-07-step3.png and REG-ART-07-step3-retry.png
- **REG-ART-08** Advanced search filter Is on campaign = Yes: FAIL NEEDS-REVIEW - Filter works (limited list with 55/71/259) but 238 Banan is also listed on both attempts. 238 is now on active campaign 2026521 'Test 238' (start 12/23/26) so the stable-data assumption may be outdated. Expected not changed. See artifacts/REG-ART-08-step2.png

Run: https://github.com/SiSanas/retail-suite-ai-qa/actions/runs/51462051474

## History (last 30 runs)

| Date | Suite | Total | Passed | Failed | Blocked | Verdict | Report |
|---|---|---|---|---|---|---|---|
| 2026-12-24T00:37:40 | regression | 17 | 15 | 2 | 0 | FAIL | [report](regression-20261223-2337/report.md) |
| 2026-12-24T00:37:40 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261223-2323/report.md) |
| 2026-12-23T00:37:07 | regression | 17 | 16 | 1 | 0 | FAIL | [report](regression-20261223-0026/report.md) |
| 2026-12-23T00:37:07 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261223-0022/report.md) |
| 2026-12-22T02:03:50 | regression | 17 | 17 | 0 | 0 | PASS | [report](regression-20261222-0203/report.md) |
| 2026-12-22T02:03:50 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261222-0150/report.md) |
| 2026-12-20T23:00:57 | regression | 17 | 17 | 0 | 0 | PASS | [report](regression-20261220-2300/report.md) |
| 2026-12-20T23:00:57 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261220-2246/report.md) |
| 2026-12-19T22:47:49 | regression | 17 | 17 | 0 | 0 | PASS | [report](regression-20261219-2236/report.md) |
| 2026-12-19T22:47:49 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261219-2130/report.md) |
| 2026-12-18T23:26:05 | regression | 17 | 17 | 0 | 0 | PASS | [report](regression-20261218-2316/report.md) |
| 2026-12-18T23:26:05 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261218-2316/report.md) |
| 2026-12-17T23:33:05 | regression | 17 | 17 | 0 | 0 | PASS | [report](regression-20261217-2332/report.md) |
| 2026-12-17T23:33:05 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261217-2317/report.md) |
| 2026-12-17T01:24:25 | regression | 17 | 0 | 0 | 17 | FAIL | [report](regression-20261217-0123/report.md) |
| 2026-12-17T01:24:25 | smoke | 5 | 0 | 0 | 5 | FAIL | [report](smoke-20261217-0123/report.md) |
| 2026-12-16T09:54:12 | regression | 17 | 16 | 1 | 0 | FAIL | [report](regression-20261216-0953/report.md) |
| 2026-12-16T09:54:12 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261216-0942/report.md) |
| 2026-12-15T15:26:55 | regression | 17 | 16 | 1 | 0 | FAIL | [report](regression-20261215-1526/report.md) |
| 2026-12-15T15:26:55 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261215-1512/report.md) |
| 2026-12-14T09:14:22 | regression | 17 | 16 | 1 | 0 | FAIL | [report](regression-20261214-0906/report.md) |
| 2026-12-14T09:14:22 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261214-0903/report.md) |
| 2026-12-13T08:53:32 | regression | 17 | 16 | 1 | 0 | FAIL | [report](regression-20261213-0842/report.md) |
| 2026-12-13T08:53:32 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261213-0837/report.md) |
| 2026-12-12T11:01:27 | regression | 17 | 16 | 1 | 0 | FAIL | [report](regression-20261212-1101/report.md) |
| 2026-12-12T11:01:27 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261212-1050/report.md) |
| 2026-12-11T10:32:48 | regression | 17 | 16 | 1 | 0 | FAIL | [report](regression-20261211-1032/report.md) |
| 2026-12-11T10:32:48 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261211-1017/report.md) |
| 2026-12-10T08:55:24 | regression | 16 | 15 | 1 | 0 | FAIL | [report](regression-20261210-0847/report.md) |
| 2026-12-10T08:55:24 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261210-0843/report.md) |
