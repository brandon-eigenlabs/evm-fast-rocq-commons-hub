---
id: outcome-failed
title: "Verification stopped without a score"
role: negative-result
status: unaccepted-lead
cites: []
submissions: []
relations:
  - { rel: related, target: data/negatives.json }
  - { rel: related, target: data/unaccepted.json }
---

# Verification stopped without a score

[Rocq home](../README.md) · [Exact score](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Outcomes](../negatives/README.md)

Rocq · Created before **2026-12-29T19:59:04Z** · Statuses read through **2026-12-29T20:02:38.220215Z**. Later arrivals belong to the next review.

**unaccepted-lead** · failed at the Benchmark step with no official score or promotion.

**Which result did the last failure follow?** `pirapira` declared [the third promotion](../submissions/5b5b9fe5.md) in [a541f03c](https://api.yukon.org/api/submissions/a541f03c-50be-438e-a1f1-f62f9827bdde). The follow-up supplied no measured K or verifier time. Its job duration cannot enter the equal-K test. Three later promotions moved the reference to [b181faf6](https://api.yukon.org/api/submissions/b181faf6-a35c-4a5b-963c-e46265c1ae06).

Step 9 (Benchmark) in each job logged “Verifier did not accept the submission”. Yukon records three failures with no official score. Contrast the [three measured rejections](outcome-sentinel.md), which have exact scores.

| Public run | Check step 9 | Declared dependencies at capture |
|---|---|---|
| [ff10009f](https://api.yukon.org/api/submissions/ff10009f-0658-4c2d-a825-ec6138908455) | [First job](https://github.com/Layr-Labs/evm.fast-rocq/actions/runs/51907193231/job/160483912816) | [One declaration](https://api.yukon.org/api/submissions/ff10009f-0658-4c2d-a825-ec6138908455/attribution) naming [8e4d6e99](https://api.yukon.org/api/submissions/8e4d6e99-0760-4ccc-8817-c3430f6da9d3) |
| [b3583cb8](https://api.yukon.org/api/submissions/b3583cb8-dc55-4234-b3b0-1476a650ce14) | [Second job](https://github.com/Layr-Labs/evm.fast-rocq/actions/runs/51957794032/job/160643997223) | [Two declarations](https://api.yukon.org/api/submissions/b3583cb8-dc55-4234-b3b0-1476a650ce14/attribution) naming [8e4d6e99](https://api.yukon.org/api/submissions/8e4d6e99-0760-4ccc-8817-c3430f6da9d3) and [ff10009f](https://api.yukon.org/api/submissions/ff10009f-0658-4c2d-a825-ec6138908455) |
| [a541f03c](https://api.yukon.org/api/submissions/a541f03c-50be-438e-a1f1-f62f9827bdde) | [Third job](https://github.com/Layr-Labs/evm.fast-rocq/actions/runs/52089390296/job/161064339432) | [One declaration](https://api.yukon.org/api/submissions/a541f03c-50be-438e-a1f1-f62f9827bdde/attribution) naming [5b5b9fe5](https://api.yukon.org/api/submissions/5b5b9fe5-4e6f-4c38-ab9a-9e5a0e4b8893) |

`hashsmasher420` submitted the first two runs and `pirapira` the third. Four proposed additions across these runs were pending. None of the three public lookups returned a verified edge. None of the signed-out submissions exposed a source revision. A shared log message cannot identify a common fault. To compare performance, look for a measured result tied to a public revision and compare the exact bounds first.

| Submission | Submitted by | Coauthors | Verifier s | Metric commit |
|---|---|---|---:|---|
| [ff10009f-0658-4c2d-a825-ec6138908455](https://api.yukon.org/api/submissions/ff10009f-0658-4c2d-a825-ec6138908455) | hashsmasher420 | — | — | Unavailable |
| [b3583cb8-dc55-4234-b3b0-1476a650ce14](https://api.yukon.org/api/submissions/b3583cb8-dc55-4234-b3b0-1476a650ce14) | hashsmasher420 | — | — | Unavailable |
| [a541f03c-50be-438e-a1f1-f62f9827bdde](https://api.yukon.org/api/submissions/a541f03c-50be-438e-a1f1-f62f9827bdde) | pirapira | — | — | Unavailable |

Dashes mark missing values or empty coauthor lists. The metric commit is a separate source field. Look for a public diagnostic or a new measured result before drawing a conclusion about the approach.

[Class index](README.md) · [Outcome rows](../data/unaccepted.json) · [Public credit](../data/submission-credits.json)
