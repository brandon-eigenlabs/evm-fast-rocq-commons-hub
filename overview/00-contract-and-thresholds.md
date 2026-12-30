---
id: contract
title: "What would beat the captured record?"
role: overview
status: verified
cites: [rocqscore, json8259]
submissions: [8e4d6e99-0760-4ccc-8817-c3430f6da9d3, 4e183c67-44c4-4e1d-bec9-f8eb166d35d6, 5b5b9fe5-4e6f-4c38-ab9a-9e5a0e4b8893, 789fbef4-0f88-48ed-89a0-67d11b5c8758, 01ec27f1-2c95-438c-89c8-ea5b07104863, b181faf6-a35c-4a5b-963c-e46265c1ae06, 004b88a1-804f-423c-859f-9961b7c71e8d]
relations:
  - { rel: related, target: data/frontier.json }
  - { rel: related, target: concepts/two-clocks.md }
---

# What would beat the captured record?

[Rocq home](../README.md) · [Exact score](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Outcomes](../negatives/README.md)

Rocq · Created before **2026-12-30T14:04:57Z** · Statuses read through **2026-12-30T14:05:30.684429Z**. Later arrivals belong to the next review.

**Start with the exact string.** For the accepted result [004b88a1](https://api.yukon.org/api/submissions/004b88a1-804f-423c-859f-9961b7c71e8d), `divmod(int(officialScoreExact), 10000)` gives the 24-digit K and 675. Check K in the [promoted claim](https://github.com/Layr-Labs/evm.fast-rocq/blob/91088110fa8d7632101d23a37900a5c52551c10e/submission/claim.json). The display float and the rounded numeric metric in the listing cannot recover all those digits.

```text
K          164359738649767623334675
Exact      1643597386497676233346750675
Example    1643597386497676233346750641
```

The example holds K fixed and substitutes 641 minutes. Compare full integers before predicting an improvement. A smaller K always beats a larger finite K because the minute field is between 0 and 9,999. A one-step reduction wins even with 9,999 in the final field. A larger K cannot win on time.

## Same K, different seconds

The [official workflow](https://github.com/Layr-Labs/evm.fast-rocq/blob/91088110fa8d7632101d23a37900a5c52551c10e/.github/workflows/benchmark.yml#L55-L61) runs the [verifier wrapper](https://github.com/Layr-Labs/evm.fast-rocq/blob/91088110fa8d7632101d23a37900a5c52551c10e/scripts/run.py#L48-L62), then [reads the finishing record](https://github.com/Layr-Labs/evm.fast-rocq/blob/91088110fa8d7632101d23a37900a5c52551c10e/scripts/time_score.py#L91-L122). The wrapper reports wall seconds around the verifier process, rounded to tenths. The [tie test](https://github.com/Layr-Labs/evm.fast-rocq/blob/91088110fa8d7632101d23a37900a5c52551c10e/scripts/time_score.py#L53-L78) compares seconds before assigning the competing minutes. The recorded verifier time was **40,473.0 s**. Its 95% boundary is 38,449.35 s in decimal.

| Hypothetical verifier seconds | Own ceiling minutes | Meets time test | Official suffix against this record | Would improve the score |
|---:|---:|---|---|---|
| 38,449.3 | 641 | Yes | `0641` | Yes |
| 38,449.4 | 641 | No | `0675` | No |
| 39,000.0 | 650 | No | `0675` | No |
| 40,473.0 | 675 | No | `0675` | No |

A run at equal K must take at most 95% of the finishing record’s seconds to earn its own ceiling minutes. Otherwise it copies the readable record’s exact score. A strictly smaller integer is still required. For example, in a synthetic 50 s record, 47 s clears the time test but both encode one minute. A missing timing field cannot establish that speedup. A failed record lookup or malformed exact string uses 9,999. If a legacy record lacks the exact string, the scorer compares its metrics claim to K and uses 9,999 on a failed equal-K test. See [the implementation](https://github.com/Layr-Labs/evm.fast-rocq/blob/91088110fa8d7632101d23a37900a5c52551c10e/scripts/time_score.py#L31-L78) before applying this rule to another snapshot.

## If the record changes during verification

**One run, two possible outcomes.** Assume the same verified finite K throughout. Try 37,000.0 s in [the reader](https://brandon-eigenlabs.github.io/evm-fast-rocq-commons-hub/editions/011/#lab). It rounds up to 617 minutes. Change only the reference at the end of verification.

| Reference at finish | Last qualifying tenth | First missed tenth | Official suffix for 37,000.0 s |
|---|---:|---:|---|
| Recorded 40,473.0 s · 675 min | 38,449.3 | 38,449.4 | `0617` · improves |
| Hypothetical 38,449.3 s · 641 min | 36,526.8 | 36,526.9 | `0641` · copies and ties |

Against the hypothetical reference both boundary examples round up to 609 minutes. Only 36,526.8 passes. The [scorer](https://github.com/Layr-Labs/evm.fast-rocq/blob/91088110fa8d7632101d23a37900a5c52551c10e/scripts/time_score.py#L58-L78) compares reported seconds using binary64. Multiplying the official suffix by 60 need not recover those seconds.

**Why the old example expired.** The [010 example](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/blob/wiki-010/overview/00-contract-and-thresholds.md) used 35,589.6 s at a different 24-digit K. Compare the exact bounds. A shorter verification at the old K cannot catch the new score, even if both bounds have the same length.

**Before an optional rerun**, check that the target and inputs still match. If another timing sample could change the decision, identify the relevant boundary first. Repeating a local test cannot guarantee the finishing reference. Keep all required verification, packaging and attribution checks.

## Contract boundaries

- [Rocq](https://github.com/Layr-Labs/evm.fast-rocq/blob/91088110fa8d7632101d23a37900a5c52551c10e/benchmark.json) · `6d5b70a5-625e-4d9b-84ed-a6e0760ba928` · scalar, lower · open with no scheduled close at capture. Automatic promotion. No platform basis-point setting is specified. The scoring script supplies its own timing condition.
- Edit only `submission/`. The [package rules](https://github.com/Layr-Labs/evm.fast-rocq/blob/91088110fa8d7632101d23a37900a5c52551c10e/docs/SUBMISSIONS.md#L14-L48) bind the submitted ROM, claim and proof. For a finite K use an exact nonnegative integer below 10^295. Infinity is a separate literal represented in the official score by 10^300. Never decode that sentinel as a finite bound. The [wrapper](https://github.com/Layr-Labs/evm.fast-rocq/blob/91088110fa8d7632101d23a37900a5c52551c10e/scripts/run.py#L93-L111) writes `scripts/score.json` only on success.
- Official hardware is listed as 32 vCPUs and 128 GB RAM. Budget 112 GiB address space and 21,600 s **per verifier stage**. The [pinned wrapper](https://github.com/Layr-Labs/evm.fast-rocq/blob/91088110fa8d7632101d23a37900a5c52551c10e/scripts/run.py#L26-L28) overrides the shorter documented default. The [contract](https://github.com/Layr-Labs/evm.fast-rocq/blob/91088110fa8d7632101d23a37900a5c52551c10e/benchmark.json) lists a 23-hour job timeout. Neither limit predicts the time from creation to publication.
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
