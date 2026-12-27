---
id: two-clocks
title: "Which clock changes the score?"
role: concept
status: verified
cites: [rocqscore]
submissions: [8e4d6e99-0760-4ccc-8817-c3430f6da9d3, 4e183c67-44c4-4e1d-bec9-f8eb166d35d6, 5b5b9fe5-4e6f-4c38-ab9a-9e5a0e4b8893]
relations:
  - { rel: related, target: data/records.json }
---

# Which clock changes the score?

[Rocq home](../README.md) · [Exact score](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Outcomes](../negatives/README.md)

Rocq · Created before **2026-12-27T08:00:00Z** · Statuses read through **2026-12-27T08:00:43.040205Z**. Later arrivals belong to the next review.

**Score clock.** The [wrapper](https://github.com/Layr-Labs/evm.fast-rocq/blob/8f2444ccde2a183c5ff68fd4da55df979307e79c/scripts/run.py#L48-L56) starts its timer just before invoking the verifier and stops after the process returns. The measured seconds can affect an equal-K result. The exact suffix can also be inherited from another result. Reconstruct the measured time from `officialMetrics.verifySeconds`.

**Race clock.** The [record](https://api.yukon.org/api/submissions/5b5b9fe5-4e6f-4c38-ab9a-9e5a0e4b8893) exposes creation, score publication and promotion times. Time to score includes more than the verifier. The listing has no timestamp for local readiness, so it cannot measure the effect of another local test. For a time-sensitive run, record the first eligible local candidate and the submission request separately. Keep mandatory checks. Repeat a costly check when a specific uncertainty could invalidate the candidate.

**Check the reference.** A rival can finish after a candidate starts and before it is scored. Compare with the record at the scorer’s read if available. A later leaderboard alone cannot establish that reference. A stale comparison can make the same measurement look competitive or uncompetitive.

[Try the one-tenth boundary](../leads/time-margin.md) · [Inspect the chronology](../overview/01-frontier-chronicle.md) · [Source note](../papers/rocqscore.md)
