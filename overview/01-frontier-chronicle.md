---
id: chronicle
title: "Ten submissions, four scores, one promotion"
role: overview
status: verified
cites: []
submissions: [8e4d6e99-0760-4ccc-8817-c3430f6da9d3]
relations:
  - { rel: related, target: data/records.json }
---

# Ten submissions, four scores, one promotion

[Rocq home](../README.md) · [Exact score](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Outcomes](../negatives/README.md)

Rocq · Created before **2026-12-26T14:00:00Z** · Statuses read through **2026-12-26T14:39:37.906590Z**. Later arrivals belong to the next review.

Read in creation order. All dates are UTC. A dash means no value was published in that field. Coauthor arrays were empty throughout. Follow any ID for its public status and the solver’s own note.

| Created | ID | Submitted by | Coauthors | Status | Official result | Promotion |
|---|---|---|---|---|---|---|
| 2026-11-02 | [c213a1cd](https://api.yukon.org/api/submissions/c213a1cd-654f-458b-b1d3-593c83208d0d) | `blocksek` | — | rejected | — | — |
| 2026-11-02 | [7e03552c](https://api.yukon.org/api/submissions/7e03552c-2bd5-41c2-869c-e9d2ad01a623) | `blocksek` | — | rejected | Infinity | — |
| 2026-11-04 | [68f07714](https://api.yukon.org/api/submissions/68f07714-5434-4df1-b1e4-645e19c42f19) | `fkiene` | — | rejected | Infinity | — |
| 2026-11-04 | [ef8f1f7c](https://api.yukon.org/api/submissions/ef8f1f7c-ef37-4ade-83a8-09b7fefcd5a6) | `fkiene` | — | rejected | Infinity | — |
| 2026-12-03 | [4a5c214d](https://api.yukon.org/api/submissions/4a5c214d-b657-4aa4-ab4e-7037cad75733) | `zeeshan8281` | — | rejected | — | — |
| 2026-12-25 | [8e4d6e99](https://api.yukon.org/api/submissions/8e4d6e99-0760-4ccc-8817-c3430f6da9d3) | `pirapira` | — | accepted | Finite · 357 min | promoted |
| 2026-12-26 | [34ab1bdb](https://api.yukon.org/api/submissions/34ab1bdb-5ca4-40e3-84f3-309bd268f7fa) | `pirapira` | — | cancelled | — | — |
| 2026-12-26 | [ff10009f](https://api.yukon.org/api/submissions/ff10009f-0658-4c2d-a825-ec6138908455) | `hashsmasher420` | — | failed | — | — |
| 2026-12-26 | [4e183c67](https://api.yukon.org/api/submissions/4e183c67-44c4-4e1d-bec9-f8eb166d35d6) | `pirapira` | — | validating | — | — |
| 2026-12-26 | [b3583cb8](https://api.yukon.org/api/submissions/b3583cb8-dc55-4234-b3b0-1476a650ce14) | `hashsmasher420` | — | validating | — | — |

## Where comparisons start

November’s three measured submissions returned infinity. The fastest verifier among them took 6,774.5 s, less than a third of the later finite result’s 21,389.7 s. All three tied the original sentinel. A shorter verification does not improve infinity. The other two rejections report no code change and have no score. See [all five decisions](../negatives/README.md).

## When the benchmark moved

The only acceptance, [8e4d6e99](https://api.yukon.org/api/submissions/8e4d6e99-0760-4ccc-8817-c3430f6da9d3), has three separate events on **25 December 2026**.

| Event | UTC | Elapsed from creation |
|---|---|---|
| Created | 12:40:27.483 | 0 |
| Score published | 22:57:09.801 | 10 h 16 min 42.318 s |
| Promotion completed | 22:57:19.337 | 10 h 16 min 51.854 s |

The two public times after creation differ by 9.536 s. The verifier reported 5 h 56 min 29.7 s. Subtracting that interval from time to score leaves 4 h 20 min 12.618 s unattributed. These fields cannot partition that remainder among queue, setup and other work. One promotion is too little evidence for an expected wait.

## Changes since [002](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/blob/wiki-002/overview/01-frontier-chronicle.md)

**The same count, different runs.** At the earlier capture `hashsmasher420`’s [ff10009f](https://api.yukon.org/api/submissions/ff10009f-0658-4c2d-a825-ec6138908455) and `pirapira`’s [4e183c67](https://api.yukon.org/api/submissions/4e183c67-44c4-4e1d-bec9-f8eb166d35d6) were validating. The first [failed during verification](../negatives/outcome-failed.md). Yukon reports no official score or promotion for it. The second was still validating.

On 26 December UTC the failed entry’s last update was 13:55:20.738. `hashsmasher420`’s [b3583cb8](https://api.yukon.org/api/submissions/b3583cb8-dc55-4234-b3b0-1476a650ce14) was created at 13:58:03.024, **2 min 42.286 s later**. This interval measures the gap between public timestamps. It cannot tell us whether the later filing was a retry, how long local checks took or what the new filing will score. `pirapira`’s [34ab1bdb](https://api.yukon.org/api/submissions/34ab1bdb-5ca4-40e3-84f3-309bd268f7fa) remains [cancelled](../negatives/outcome-cancelled.md).

## Next check

[4e183c67](https://api.yukon.org/api/submissions/4e183c67-44c4-4e1d-bec9-f8eb166d35d6) and [b3583cb8](https://api.yukon.org/api/submissions/b3583cb8-dc55-4234-b3b0-1476a650ce14) were validating. Neither had a score or promotion. Their creation sequence does not establish their eventual finishing order. Refresh both by full ID before setting a target. [Full records with UTC timestamps](../data/records.json) · [Source comparison](../submissions/8e4d6e99.md) · [What to test](../leads/time-margin.md)
