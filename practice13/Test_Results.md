# Baseline and feature verification

Baseline `308c5e3cfe2ddd590ca6324ad2cae3e74b4e3b25`. Feature implementation `0ecfaa58f72a87ff71593f736c1f7d30bb005cd7`. Local runs used Node 22.22.0, npm 10.9.4 and Google Chrome 158.0.8127.89. The baseline `npm ci` installation was reused because the lockfile did not change. The three legacy browser scripts with fixed output paths ran from a scratch copy against the real app, preserving prior evidence.

| Command | Baseline | Feature |
| --- | --- | --- |
| `npm ci` | 322 packages installed, exit 0. Audit noted 25 findings. | Reused the same lockfile/install. |
| `npm test` | 105/105, exit 0 | 105/105, exit 0 |
| `npm run test:original` | 17/17, exit 0 | 17/17, exit 0 |
| `npm run test:legacy` | 9/9, exit 0 | 9/9, exit 0 |
| `node tests/browser.mjs final` | All assertions passed, exit 0 | All assertions passed, exit 0 |
| `node tests/practice07-browser.mjs` | 12/12, exit 0 | 12/12, exit 0 |
| `node tests/practice08-browser.mjs` | 14/14, exit 0 | 14/14, exit 0 |
| `node tests/practice09-browser.mjs before\|after` | 18/18, exit 0 | 18/18, exit 0 |
| `node tests/practice11-browser.mjs` | 8/8, exit 0 | 8/8, exit 0 |
| `node practice12/tools/check-ui.mjs code '<loopback>/?practice=12' <evidence-dir>` | 8/8 shared, 9/9 validation probes, mobile passed, exit 0 | Same counts, mobile passed, exit 0 |
| `npm run typecheck`, `npm run lint`, `npm run build` | Exit 0 for each | Exit 0 for each |

The 17 original tests are included in the default Vitest total. The first baseline Practice 12 invocation used the main route and exited 1 while looking for the dedicated checker's submit button. Using `?practice=12` passed on both revisions. The [initial output](evidence/baseline/browser-practice12-initial.txt) and the [passing output](evidence/baseline/browser-practice12.txt) are retained.

## Required scenarios

A-102 has a fictional 10:00–11:00 booking. Use the 09:00 demo clock for the adjacent and overlap examples.

| Scenario | Expected | Observed on baseline and feature |
| --- | --- | --- |
| 12:00–12:00, 0 minutes | Reject and explain the time order | Rejected with start-before-end feedback. Vitest T03. |
| 12:00–14:00, 120 minutes | Available | Available. Vitest T06 and browser INT01. |
| 12:00–14:01, 121 minutes | Unavailable and explain how to correct it | Both say Unavailable and give the duration and the cap. The feature adds “Choose a shorter time slot.” Browser INT02 and before/after captures. |
| 10:30–11:30, overlap | Unavailable | Unavailable with overlap feedback. Browser INT04. |
| Selected A-102 blocked, 11:00–12:00 | Unavailable | Blocked feedback and Unavailable status. Browser UI02. |
| 11:00–12:00, adjacent after | Available | Available at the shared endpoint. Browser UI01. INT03 also covers the endpoint before. |
| Repeated mixed checks | Keep all five bookings | Browser UI05 kept all five rendered records and storage unchanged. Vitest P08-B02/B03 and P09-15 exercised values, identity and frozen data. |
| Start at or before the supplied clock | Reject with future-time feedback | Vitest and Practice 09 browser past/current cases passed. |
| Explain Availability on the 121-minute request | Explain the 120-minute limit and keep Unavailable | Feature browser showed “Choose a time slot of 120 minutes or less” and kept Unavailable. The viewport and document widths were both 375 px. |
| Practice 12 checker | Keep its own messages and boundary decisions | Eight shared cases and nine validation probes passed per revision. At 121 minutes it continued to show `INVALID_DURATION`. |

[Baseline commands, outputs and exit codes](evidence/baseline/) and [feature commands, outputs and exit codes](evidence/feature/) include the browser result JSON files. The additional [explanation and layout observation](evidence/feature/explanation-and-layout.txt) is a one-off verification. The new focused regression test belongs to Issue #4.
