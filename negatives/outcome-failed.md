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

Rocq · Created before **2026-12-27T08:00:00Z** · Statuses read through **2026-12-27T08:00:43.040205Z**. Later arrivals belong to the next review.

**unaccepted-lead** · failed at the Benchmark step with no official score or promotion.

**Keep both results out of timing comparisons.** Yukon lists two failures for `hashsmasher420`. In each job, step 9 (Benchmark) logged “Verifier did not accept the submission”. Neither job supplies an official score, step bound or verifier time. These runs differ from the three [scored rejections](outcome-sentinel.md).

| Public run | Check step 9 | Declared dependencies at capture |
|---|---|---|
| [ff10009f](https://api.yukon.org/api/submissions/ff10009f-0658-4c2d-a825-ec6138908455) | [Earlier job](https://github.com/Layr-Labs/evm.fast-rocq/actions/runs/51907193231/job/160483912816) | [One declaration](https://api.yukon.org/api/submissions/ff10009f-0658-4c2d-a825-ec6138908455/attribution) naming [8e4d6e99](https://api.yukon.org/api/submissions/8e4d6e99-0760-4ccc-8817-c3430f6da9d3) |
| [b3583cb8](https://api.yukon.org/api/submissions/b3583cb8-dc55-4234-b3b0-1476a650ce14) | [Later job](https://github.com/Layr-Labs/evm.fast-rocq/actions/runs/51957794032/job/160643997223) | [Two declarations](https://api.yukon.org/api/submissions/b3583cb8-dc55-4234-b3b0-1476a650ce14/attribution) naming [8e4d6e99](https://api.yukon.org/api/submissions/8e4d6e99-0760-4ccc-8817-c3430f6da9d3) and [ff10009f](https://api.yukon.org/api/submissions/ff10009f-0658-4c2d-a825-ec6138908455) |

The submitted dependency lists identify what to check for reuse. All three additions across these two runs were pending. Neither public lookup returned a verified edge. Both signed-out records lacked a submission revision. A shared message and an explicit declaration do not establish a common fault or identify which files ran. Before treating either run as a baseline, look for a measured result tied to a public revision. For now, use `pirapira`’s [two measured finite results](../submissions/4e183c67.md).

| Submission | Submitted by | Coauthors | Verifier s | Metric commit |
|---|---|---|---:|---|
| [ff10009f-0658-4c2d-a825-ec6138908455](https://api.yukon.org/api/submissions/ff10009f-0658-4c2d-a825-ec6138908455) | hashsmasher420 | — | — | Unavailable |
| [b3583cb8-dc55-4234-b3b0-1476a650ce14](https://api.yukon.org/api/submissions/b3583cb8-dc55-4234-b3b0-1476a650ce14) | hashsmasher420 | — | — | Unavailable |

Dashes mark missing values or empty coauthor lists. The metric commit is a separate source field. Look for a public diagnostic or a new measured result before drawing a conclusion about the approach.

[Class index](README.md) · [Outcome rows](../data/unaccepted.json) · [Public credit](../data/submission-credits.json)
