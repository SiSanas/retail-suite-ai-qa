# Retail Suite nightly QA - 2026-12-08 07:22

| Suite | Total | Passed | Failed | Blocked | Skipped | Result |
|---|---|---|---|---|---|---|
| smoke | 5 | 5 | 0 | 0 | 0 | PASS |
| regression | 17 | 16 | 1 | 0 | 0 | **FAIL** |

## Failures
- **REG-ART-07** Advanced search applies a filter entered after Reset: FAIL PRODUCT-BUG - Steps 1-2 passed. Step 3: after Reset Article Name=Banan was ignored and the unfiltered assortment was listed (3348 rows; 240 244 245...); reproduced on a faithful retry (3338 rows; fresh page 5 s wait). Known Reset bug. Workaround: closing and reopening the modal after Reset makes the filter work (8 rows)

Run: https://github.com/SiSanas/retail-suite-ai-qa/actions/runs/47999922600

## History (last 30 runs)

| Date | Suite | Total | Passed | Failed | Blocked | Verdict | Report |
|---|---|---|---|---|---|---|---|
| 2026-12-08T07:22:28 | regression | 17 | 16 | 1 | 0 | FAIL | [report](regression-20261208-0722/report.md) |
| 2026-12-08T07:22:28 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261208-0712/report.md) |
| 2026-12-07T01:38:46 | regression | 17 | 16 | 1 | 0 | FAIL | [report](regression-20261207-0138/report.md) |
| 2026-12-07T01:38:46 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261207-0125/report.md) |
| 2026-12-06T01:35:45 | regression | 17 | 16 | 1 | 0 | FAIL | [report](regression-20261206-0125/report.md) |
| 2026-12-06T01:35:45 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261206-0025/report.md) |
| 2026-12-05T02:20:19 | regression | 17 | 16 | 1 | 0 | FAIL | [report](regression-20261205-0209/report.md) |
| 2026-12-05T02:20:19 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261205-0205/report.md) |
| 2026-12-03T20:54:40 | regression | 17 | 16 | 1 | 0 | FAIL | [report](regression-20261203-2048/report.md) |
| 2026-12-03T20:54:40 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261203-2044/report.md) |
| 2026-12-02T16:23:05 | regression | 17 | 16 | 1 | 0 | FAIL | [report](regression-20261202-1615/report.md) |
| 2026-12-02T16:23:05 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261202-1611/report.md) |
| 2026-12-01T09:48:03 | regression | 17 | 16 | 1 | 0 | FAIL | [report](regression-20261201-0940/report.md) |
| 2026-12-01T09:48:03 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261201-0936/report.md) |
| 2026-11-30T01:46:51 | regression | 17 | 16 | 1 | 0 | FAIL | [report](regression-20261130-0146/report.md) |
| 2026-11-30T01:46:51 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261130-0135/report.md) |
| 2026-11-29T01:01:35 | regression | 17 | 16 | 1 | 0 | FAIL | [report](regression-20261129-0101/report.md) |
| 2026-11-29T01:01:35 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261129-0047/report.md) |
| 2026-11-28T02:46:35 | regression | 17 | 16 | 1 | 0 | FAIL | [report](regression-20261128-0237/report.md) |
| 2026-11-28T02:46:35 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261128-0231/report.md) |
| 2026-11-27T03:01:24 | regression | 17 | 16 | 1 | 0 | FAIL | [report](regression-20261127-0253/report.md) |
| 2026-11-27T03:01:24 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261127-0249/report.md) |
| 2026-11-26T03:09:27 | regression | 17 | 15 | 2 | 0 | FAIL | [report](regression-20261126-0309/report.md) |
| 2026-11-26T03:09:27 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261126-0251/report.md) |
| 2026-11-25T03:51:13 | regression | 17 | 15 | 2 | 0 | FAIL | [report](regression-20261125-0342/report.md) |
| 2026-11-25T03:51:13 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261125-0337/report.md) |
| 2026-11-24T05:11:00 | regression | 17 | 15 | 2 | 0 | FAIL | [report](regression-20261124-0502/report.md) |
| 2026-11-24T05:11:00 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261124-0458/report.md) |
| 2026-11-23T00:55:41 | regression | 17 | 15 | 2 | 0 | FAIL | [report](regression-20261123-0055/report.md) |
| 2026-11-23T00:55:41 | smoke | 5 | 5 | 0 | 0 | PASS | [report](smoke-20261123-0045/report.md) |
