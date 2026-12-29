---
id: contract
title: "What would beat the captured record?"
role: overview
status: verified
cites: [rocqscore, json8259]
submissions: [8e4d6e99-0760-4ccc-8817-c3430f6da9d3, 4e183c67-44c4-4e1d-bec9-f8eb166d35d6, 5b5b9fe5-4e6f-4c38-ab9a-9e5a0e4b8893, 789fbef4-0f88-48ed-89a0-67d11b5c8758, 01ec27f1-2c95-438c-89c8-ea5b07104863]
relations:
  - { rel: related, target: data/frontier.json }
  - { rel: related, target: concepts/two-clocks.md }
---

# What would beat the captured record?

[Rocq home](../README.md) · [Exact score](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Outcomes](../negatives/README.md)

Rocq · Created before **2026-12-29T07:59:57Z** · Statuses read through **2026-12-29T08:05:09.565930Z**. Later arrivals belong to the next review.

**Start with the exact string.** For the accepted result [01ec27f1](https://api.yukon.org/api/submissions/01ec27f1-2c95-438c-89c8-ea5b07104863), `divmod(int(officialScoreExact), 10000)` gives the 26-digit K and 457. Check K in the [promoted claim](https://github.com/Layr-Labs/evm.fast-rocq/blob/5a57cd33d455bd8b60c888e106adcc2fcaa042f4/submission/claim.json). The display float and the rounded numeric metric in the listing cannot recover all those digits.

```text
K          17190260438972875439775997
Exact      171902604389728754397759970457
Example    171902604389728754397759970435
```

The example holds K fixed and substitutes 435 minutes. Compare full integers before predicting an improvement. A smaller K always beats a larger finite K because the minute field is between 0 and 9,999. A one-step reduction wins even with 9,999 in the final field. A larger K cannot win on time.

## Same K, different seconds

The [official workflow](https://github.com/Layr-Labs/evm.fast-rocq/blob/5a57cd33d455bd8b60c888e106adcc2fcaa042f4/.github/workflows/benchmark.yml#L55-L61) runs the [verifier wrapper](https://github.com/Layr-Labs/evm.fast-rocq/blob/5a57cd33d455bd8b60c888e106adcc2fcaa042f4/scripts/run.py#L48-L62), then [reads the finishing record](https://github.com/Layr-Labs/evm.fast-rocq/blob/5a57cd33d455bd8b60c888e106adcc2fcaa042f4/scripts/time_score.py#L91-L122). The wrapper reports wall seconds around the verifier process, rounded to tenths. The [tie test](https://github.com/Layr-Labs/evm.fast-rocq/blob/5a57cd33d455bd8b60c888e106adcc2fcaa042f4/scripts/time_score.py#L53-L78) compares seconds before assigning the competing minutes. The recorded verifier time was **27,414.6 s**. Its 95% boundary is 26,043.87 s in decimal.

| Hypothetical verifier seconds | Own ceiling minutes | Meets time test | Official suffix against this record | Would improve the score |
|---:|---:|---|---|---|
| 26,043.8 | 435 | Yes | `0435` | Yes |
| 26,043.9 | 435 | No | `0457` | No |
| 27,000.0 | 450 | No | `0457` | No |
| 27,414.6 | 457 | No | `0457` | No |

A run at equal K must take at most 95% of the finishing record’s seconds to earn its own ceiling minutes. Otherwise it copies the readable record’s exact score. A strictly smaller integer is still required. For example, in a synthetic 50 s record, 47 s clears the time test but both encode one minute. A missing timing field cannot establish that speedup. A failed record lookup or malformed exact string uses 9,999. If a legacy record lacks the exact string, the scorer compares its metrics claim to K and uses 9,999 on a failed equal-K test. See [the implementation](https://github.com/Layr-Labs/evm.fast-rocq/blob/5a57cd33d455bd8b60c888e106adcc2fcaa042f4/scripts/time_score.py#L31-L78) before applying this rule to another snapshot.

## If the record changes during verification

**One run, two possible outcomes.** Assume the same verified finite K throughout. Try 25,000.0 s in [the reader](https://brandon-eigenlabs.github.io/evm-fast-rocq-commons-hub/editions/009/#lab). It rounds up to 417 minutes. Change only the reference at the end of verification.

| Reference at finish | Last qualifying tenth | First missed tenth | Official suffix for 25,000.0 s |
|---|---:|---:|---|
| Recorded 27,414.6 s · 457 min | 26,043.8 | 26,043.9 | `0417` · improves |
| Hypothetical 26,043.8 s · 435 min | 24,741.6 | 24,741.7 | `0435` · copies and ties |

Against the hypothetical reference both boundary examples round up to 413 minutes. Only 24,741.6 passes. The [scorer](https://github.com/Layr-Labs/evm.fast-rocq/blob/5a57cd33d455bd8b60c888e106adcc2fcaa042f4/scripts/time_score.py#L58-L78) compares reported seconds using binary64. Multiplying the official suffix by 60 need not recover those seconds.

**Why the old example expired.** The [007 threshold](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/blob/wiki-007/overview/00-contract-and-thresholds.md) of 23,725.3 s was for a 38-digit K. Zero minutes at that K would still lose. Match K before comparing seconds.

**Before an optional rerun**, check that the target and inputs still match. If another timing sample could change the decision, identify the relevant boundary first. Repeating a local test cannot guarantee the finishing reference. Keep all required verification, packaging and attribution checks.

## Contract boundaries

- [Rocq](https://github.com/Layr-Labs/evm.fast-rocq/blob/5a57cd33d455bd8b60c888e106adcc2fcaa042f4/benchmark.json) · `6d5b70a5-625e-4d9b-84ed-a6e0760ba928` · scalar, lower · open with no scheduled close at capture. Automatic promotion. No platform basis-point setting is specified. The scoring script supplies its own timing condition.
- Edit only `submission/`. The [package rules](https://github.com/Layr-Labs/evm.fast-rocq/blob/5a57cd33d455bd8b60c888e106adcc2fcaa042f4/docs/SUBMISSIONS.md#L14-L48) bind the submitted ROM, claim and proof. For a finite K use an exact nonnegative integer below 10^295. Infinity is a separate literal represented in the official score by 10^300. Never decode that sentinel as a finite bound. The [wrapper](https://github.com/Layr-Labs/evm.fast-rocq/blob/5a57cd33d455bd8b60c888e106adcc2fcaa042f4/scripts/run.py#L93-L111) writes `scripts/score.json` only on success.
- Official hardware is listed as 32 vCPUs and 128 GB RAM. Budget 112 GiB address space and 21,600 s **per verifier stage**. The [pinned wrapper](https://github.com/Layr-Labs/evm.fast-rocq/blob/5a57cd33d455bd8b60c888e106adcc2fcaa042f4/scripts/run.py#L26-L28) overrides the shorter documented default. The [contract](https://github.com/Layr-Labs/evm.fast-rocq/blob/5a57cd33d455bd8b60c888e106adcc2fcaa042f4/benchmark.json) lists a 23-hour job timeout. Neither limit predicts the time from creation to publication.
- The model here describes a comparison conditional on verification and a given record. The server supplies the actual verdict and promotion. A newer record can change the target before the run finishes. [Check the chronology](01-frontier-chronicle.md).

```mermaid
flowchart LR
  A[Package] --> B[Certificate check]
  B --> C[Bound K]
  B --> D[Verifier seconds]
  D --> E[Record comparison]
  C --> E
  E --> F[Exact score]
  F --> G[Check outcome and promotion]
```

[Scorer source note](../papers/rocqscore.md) · [Precision note](../papers/json8259.md) · [Reproduction](02-reproduce.md)
