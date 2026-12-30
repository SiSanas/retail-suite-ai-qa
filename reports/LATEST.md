# Retail Suite nightly QA - 2026-12-30 01:00

| Suite | Total | Passed | Failed | Blocked | Skipped | Result |
|---|---|---|---|---|---|---|
| smoke | 5 | 4 | 1 | 0 | 0 | **FAIL** |
| regression | 17 | 14 | 3 | 0 | 0 | **FAIL** |

## Failures
- **SMK-ASD-01** Active store data page loads with categories and details: FAIL NEEDS-REVIEW - Historical tab: newest batch auto-selected so Details did not say "No batch is selected"; same after retry
- **REG-ART-07** Advanced search applies a filter entered after Reset: FAIL PRODUCT-BUG - Step 3: Article Name=Banan after Reset returned the unfiltered assortment (paged list starting 10087 Recipe Article Test 2) instead of ~8 rows; reproduced on retry. Known quirk. See artifacts/REG-ART-07-step3.png
- **REG-ART-08** Advanced search filter Is on campaign = Yes: FAIL NEEDS-REVIEW - Filter works (55/71/259 listed) but 238 Banan is also listed on both attempts. 238 is on active local campaign 'Test 238' (2026521) so the stable-data assumption is likely outdated. Expected not changed. See artifacts/REG-ART-08-step2.png
- **REG-ASD-02** Current Future and Historical tabs show their content: FAIL NEEDS-REVIEW - Step 4: Historical tab has batches and Details shows first batch data (Articles 1 / Campaigns 0) instead of 'No batch is selected' (also after reload). Steps 1-3 pass. Expected not changed. See artifacts/REG-ASD-02-step4.png

Run: https://github.com/SiSanas/retail-suite-ai-qa/actions/runs/52639967105

## History (last 30 runs)

| Date | Suite | Total | Passed | Failed | Blocked | Verdict | Report |
|---|---|---|---|---|---|---|---|
| 2026-12-30T01:00:30 | regression | 17 | 14 | 3 | 0 | FAIL | [report](regression-20261230-0052/report.md) |
| 2026-12-30T01:00:30 | smoke | 5 | 4 | 1 | 0 | FAIL | [report](smoke-20261230-0047/report.md) |
| 2026-12-29T03:17:46 | regression | 17 | 14 | 3 | 0 | FAIL | [report](regression-20261229-0317/report.md) |
| 2026-12-29T03:17:46 | smoke | 5 | 4 | 1 | 0 | FAIL | [report](smoke-20261229-0259/report.md) |
| 2026-12-27T23:41:09 | regression | 17 | 15 | 2 | 0 | FAIL | [report](regression-20261227-2340/report.md) |
| 2026-12-27T23:41:09 | smoke | 5 | 4 | 1 | 0 | FAIL | [report](smoke-20261227-2329/report.md) |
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
