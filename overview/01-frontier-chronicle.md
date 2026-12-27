---
id: chronicle
title: "Twelve submissions, six scores, three promotions"
role: overview
status: verified
cites: []
submissions: [8e4d6e99-0760-4ccc-8817-c3430f6da9d3, 4e183c67-44c4-4e1d-bec9-f8eb166d35d6, 5b5b9fe5-4e6f-4c38-ab9a-9e5a0e4b8893]
relations:
  - { rel: related, target: data/records.json }
---

# Twelve submissions, six scores, three promotions

[Rocq home](../README.md) · [Exact score](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Outcomes](../negatives/README.md)

Rocq · Created before **2026-12-27T20:00:00Z** · Statuses read through **2026-12-27T20:03:35.805418Z**. Later arrivals belong to the next review.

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
| 2026-12-26 | [4e183c67](https://api.yukon.org/api/submissions/4e183c67-44c4-4e1d-bec9-f8eb166d35d6) | `pirapira` | — | accepted | Finite · 349 min | promoted |
| 2026-12-26 | [b3583cb8](https://api.yukon.org/api/submissions/b3583cb8-dc55-4234-b3b0-1476a650ce14) | `hashsmasher420` | — | failed | — | — |
| 2026-12-26 | [5b5b9fe5](https://api.yukon.org/api/submissions/5b5b9fe5-4e6f-4c38-ab9a-9e5a0e4b8893) | `pirapira` | — | accepted | Finite · 417 min | promoted |
| 2026-12-27 | [a541f03c](https://api.yukon.org/api/submissions/a541f03c-50be-438e-a1f1-f62f9827bdde) | `pirapira` | — | failed | — | — |

## Where comparisons start

November’s three measured submissions returned infinity. The fastest verifier among them took 6,774.5 s, less than a third of the first finite result’s 21,389.7 s. All three tied the original sentinel. A shorter verification does not improve infinity. The other two rejections report no code change and have no score. See [all five decisions](../negatives/README.md).

## When the benchmark moved

All three accepted submissions from `pirapira` were promoted. Public timestamps separate the time to a score from the wait for promotion.

| Event in December 2026 | First · [8e4d6e99](https://api.yukon.org/api/submissions/8e4d6e99-0760-4ccc-8817-c3430f6da9d3) | Second · [4e183c67](https://api.yukon.org/api/submissions/4e183c67-44c4-4e1d-bec9-f8eb166d35d6) | Third · [5b5b9fe5](https://api.yukon.org/api/submissions/5b5b9fe5-4e6f-4c38-ab9a-9e5a0e4b8893) |
|---|---|---|---|
| Created | 25 Dec 12:40:27.483 | 26 Dec 09:12:29.874 | 26 Dec 19:27:59.649 |
| Score published | 25 Dec 22:57:09.801 | 26 Dec 19:26:22.086 | 27 Dec 06:49:33.503 |
| Promotion completed | 25 Dec 22:57:19.337 | 26 Dec 19:26:34.057 | 27 Dec 06:49:43.491 |
| Creation to score | 10 h 16 min 42.318 s | 10 h 13 min 52.212 s | 11 h 21 min 33.854 s |
| Reported verifier | 5 h 56 min 29.7 s | 5 h 48 min 21.1 s | 6 h 56 min 14.1 s |
| Score to promotion | 9.536 s | 11.971 s | 9.988 s |

The third run needed 4,061.642 s more from creation to score than the second. Its measured verification took 4,073.0 s longer. Subtracting that measurement leaves 4 h 25 min 19.754 s for the third run. The fields do not allocate the rest among queueing, setup and other work. The 21,600 s verifier limit applies per stage. The wrapper times the entire process. [Compare the two clocks](../concepts/two-clocks.md).

## Changes since [006](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/blob/wiki-006/overview/01-frontier-chronicle.md)

One new filing, `pirapira`’s [a541f03c](https://api.yukon.org/api/submissions/a541f03c-50be-438e-a1f1-f62f9827bdde), ended in [verification failure](../negatives/outcome-failed.md). Its [declaration](https://api.yukon.org/api/submissions/a541f03c-50be-438e-a1f1-f62f9827bdde/attribution) names [5b5b9fe5](https://api.yukon.org/api/submissions/5b5b9fe5-4e6f-4c38-ab9a-9e5a0e4b8893). That link was still pending, with no verified edge. The public record lacks a measured bound and verifier time. All three promotions and their ordering are unchanged. The last promotion remains [the reference for timing](../submissions/5b5b9fe5.md).

[Full records with UTC timestamps](../data/records.json) · [Source comparison](../submissions/8e4d6e99.md) · [What to test](../leads/time-margin.md)
