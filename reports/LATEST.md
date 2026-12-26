# Retail Suite nightly QA - 2026-12-26 23:23

| Suite | Total | Passed | Failed | Blocked | Skipped | Result |
|---|---|---|---|---|---|---|
| smoke | 5 | 4 | 1 | 0 | 0 | **FAIL** |
| regression | 17 | 15 | 2 | 0 | 0 | **FAIL** |

## Failures
- **SMK-ASD-01** Active store data page loads with categories and details: FAIL NEEDS-REVIEW - Step 2: Historical tab lists batches and the first is auto-selected so Details shows batch contents instead of "No batch is selected"; same on retry
- **REG-ART-08** Advanced search filter Is on campaign = Yes: FAIL NEEDS-REVIEW - Filter works (55/71/259 listed; 31 rows) but 238 Banan is also listed on both attempts. 238 is on active local campaign 'Test 238' (2026521; seen in article 238 Prices and Campaigns list) so the stable-data assumption is likely outdated. Expected not changed. See artifacts/REG-ART-08-step2.png
- **REG-ASD-02** Current Future and Historical tabs show their content: FAIL NEEDS-REVIEW - Step 4: Historical tab now has batches and the newest (12/26/26 6:30 AM QuickExport) is auto-selected so Details shows its content instead of 'No batch is selected'. Same on reload. Steps 1-3 pass. Expected not changed. See artifacts/REG-ASD-02-step4.png

Run: https://github.com/SiSanas/retail-suite-ai-qa/actions/runs/52016031515

## History (last 30 runs)

| Date | Suite | Total | Passed | Failed | Blocked | Verdict | Report |
|---|---|---|---|---|---|---|---|
| 2026-12-26T23:23:50 | regression | 17 | 15 | 2 | 0 | FAIL | [report](regression-20261226-2313/report.md) |
| 2026-12-26T23:23:50 | smoke | 5 | 4 | 1 | 0 | FAIL | [report](smoke-20261226-2308/report.md) |
| 2026-12-26T00:20:17 | regression | 17 | 16 | 1 | 0 | FAIL | [report](regression-20261226-0009/report.md) |
| 2026-12-26T00:20:17 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261226-0003/report.md) |
| 2026-12-25T00:21:00 | regression | 17 | 16 | 1 | 0 | FAIL | [report](regression-20261225-0020/report.md) |
| 2026-12-25T00:21:00 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261225-0006/report.md) |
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
