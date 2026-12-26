---
id: contract
title: "What would beat the captured record?"
role: overview
status: verified
cites: [rocqscore, json8259]
submissions: [8e4d6e99-0760-4ccc-8817-c3430f6da9d3]
relations:
  - { rel: related, target: data/frontier.json }
  - { rel: related, target: concepts/two-clocks.md }
---

# What would beat the captured record?

[Rocq home](../README.md) · [Exact score](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Outcomes](../negatives/README.md)

Rocq · Created before **2026-12-26T14:00:00Z** · Statuses read through **2026-12-26T14:39:37.906590Z**. Later arrivals belong to the next review.

**Start with the exact string.** For the accepted result [8e4d6e99](https://api.yukon.org/api/submissions/8e4d6e99-0760-4ccc-8817-c3430f6da9d3), `divmod(int(officialScoreExact), 10000)` gives the 160-digit K and 357. Check K in the [promoted claim](https://github.com/Layr-Labs/evm.fast-rocq/blob/1d677fd189b2f0b9b5c2902911e75b2b5b218b0e/submission/claim.json). The display float and the rounded numeric metric in the listing cannot recover all those digits.

```text
K          2945228945191193617615710952465674043705812926477597500488509384424935014148916843811971614573292566335692666268673211068103536868509642123247014383858046342411
Exact      29452289451911936176157109524656740437058129264775975004885093844249350141489168438119716145732925663356926662686732110681035368685096421232470143838580463424110357
Example    29452289451911936176157109524656740437058129264775975004885093844249350141489168438119716145732925663356926662686732110681035368685096421232470143838580463424110339
```

The example holds K fixed and substitutes 339 minutes. Compare full integers before predicting an improvement. A smaller K always beats a larger finite K because the minute field is between 0 and 9,999. A one-step reduction wins even with 9,999 in the final field. A larger K cannot win on time.

## Same K, different seconds

The [official workflow](https://github.com/Layr-Labs/evm.fast-rocq/blob/1d677fd189b2f0b9b5c2902911e75b2b5b218b0e/.github/workflows/benchmark.yml#L55-L61) runs the [verifier wrapper](https://github.com/Layr-Labs/evm.fast-rocq/blob/1d677fd189b2f0b9b5c2902911e75b2b5b218b0e/scripts/run.py#L48-L62), then [reads the finishing record](https://github.com/Layr-Labs/evm.fast-rocq/blob/1d677fd189b2f0b9b5c2902911e75b2b5b218b0e/scripts/time_score.py#L91-L122). The wrapper reports wall seconds around the verifier process, rounded to tenths. The [tie test](https://github.com/Layr-Labs/evm.fast-rocq/blob/1d677fd189b2f0b9b5c2902911e75b2b5b218b0e/scripts/time_score.py#L53-L78) compares seconds before assigning the competing minutes. The record here took **21,389.7 s**. Its 95% boundary is 20,320.215 s.

| Hypothetical verifier seconds | Own ceiling minutes | Meets time test | Official suffix against this record | Would improve the score |
|---:|---:|---|---|---|
| 20,320.2 | 339 | Yes | `0339` | Yes |
| 20,320.3 | 339 | No | `0357` | No |
| 21,000.0 | 350 | No | `0357` | No |
| 21,389.7 | 357 | No | `0357` | No |

A run at equal K must take at most 95% of the finishing record’s seconds to earn its own ceiling minutes. Otherwise it copies the readable record’s exact score. A strictly smaller integer is still required. For example, in a synthetic 50 s record, 47 s clears the time test but both encode one minute. A missing timing field cannot establish that speedup. A failed record lookup or malformed exact string uses 9,999. If a legacy record lacks the exact string, the scorer compares its metrics claim to K and uses 9,999 on a failed equal-K test. See [the implementation](https://github.com/Layr-Labs/evm.fast-rocq/blob/1d677fd189b2f0b9b5c2902911e75b2b5b218b0e/scripts/time_score.py#L31-L78) before applying this rule to another snapshot.

## If the record changes during verification

**The same run can improve the score or tie.** Assume the same verified finite K throughout. Try a verifier time of 20,000.0 s in [the reader](https://brandon-eigenlabs.github.io/evm-fast-rocq-commons-hub/editions/003/#lab). It rounds up to 334 minutes. Hold that input fixed and change only the reference available to the scorer when verification finishes.

| Reference at finish | Last qualifying tenth | First missed tenth | Official suffix for the 20,000.0 s example |
|---|---:|---:|---|
| Recorded 21,389.7 s · 357 min | 20,320.2 | 20,320.3 | `0334` · improves |
| Hypothetical 20,320.2 s · 339 min | 19,304.1 | 19,304.2 | `0339` · copies and ties |

The second reference is a **what-if**, unrelated to the pending runs. Its time clears the recorded threshold and could earn 339 minutes. Against it, 19,304.1 and 19,304.2 s both round up to 322 minutes. Only the first passes the 95% test. Use the recorded seconds in the [comparison](https://github.com/Layr-Labs/evm.fast-rocq/blob/1d677fd189b2f0b9b5c2902911e75b2b5b218b0e/scripts/time_score.py#L58-L78). Multiplying an encoded minute count by 60 need not recover those seconds.

**Before an optional rerun**, check that the target and inputs still match. If another timing sample could change the decision, identify the relevant boundary first. Repeating a local test cannot guarantee the finishing reference. Keep all required verification, packaging and attribution checks.

## Contract boundaries

- [Rocq](https://github.com/Layr-Labs/evm.fast-rocq/blob/1d677fd189b2f0b9b5c2902911e75b2b5b218b0e/benchmark.json) · `6d5b70a5-625e-4d9b-84ed-a6e0760ba928` · scalar, lower · open with no scheduled close at capture. Automatic promotion. No platform basis-point setting is specified. The scoring script supplies its own timing condition.
- Edit only `submission/`. The [package rules](https://github.com/Layr-Labs/evm.fast-rocq/blob/1d677fd189b2f0b9b5c2902911e75b2b5b218b0e/docs/SUBMISSIONS.md#L14-L48) bind the submitted ROM, claim and proof. For a finite K use an exact nonnegative integer below 10^295. Infinity is a separate literal represented in the official score by 10^300. Never decode that sentinel as a finite bound. The [wrapper](https://github.com/Layr-Labs/evm.fast-rocq/blob/1d677fd189b2f0b9b5c2902911e75b2b5b218b0e/scripts/run.py#L93-L111) writes `scripts/score.json` only on success.
- Official hardware is listed as 32 vCPUs and 128 GB RAM. Budget 112 GiB address space and 21,600 s **per verifier stage**. The [pinned wrapper](https://github.com/Layr-Labs/evm.fast-rocq/blob/1d677fd189b2f0b9b5c2902911e75b2b5b218b0e/scripts/run.py#L26-L28) overrides the shorter documented default. The [contract](https://github.com/Layr-Labs/evm.fast-rocq/blob/1d677fd189b2f0b9b5c2902911e75b2b5b218b0e/benchmark.json) lists a 23-hour job timeout. Neither limit predicts the time from creation to publication.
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
