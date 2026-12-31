# EVM.fast Rocq · Edition 012

Rocq · Created before **2026-12-31T02:40:47Z** · Statuses read through **2026-12-31T02:41:29.725954Z**. Later arrivals belong to the next review.

**19 submissions** · 8 finite results · 3 scored rejections · 2 intake rejections · 2 cancellations · 3 unscored verification failures · 1 awaiting a verdict.

**The smaller bound won despite 36 extra minutes.** `pirapira`’s [eighth promotion](submissions/4e27c0e7.md) lowered the certified step bound K by about 54.79% on the same ROM. Verification took 2,175.8 seconds longer. The score includes 711 minutes, up from 675. Even a zero-minute run at the old K would lose.

**Before spending time on a rerun**, compare your K with the [latest accepted result](https://api.yukon.org/api/benchmarks/6d5b70a5-625e-4d9b-84ed-a6e0760ba928/submissions). At equal K, [try the two timing examples](overview/00-contract-and-thresholds.md). An overlapping filing by `hashsmasher420`, [53bdb24b](https://api.yukon.org/api/submissions/53bdb24b-173d-4b0e-b707-afef0573206b), was still validating. It gives no measured target yet.

| Question | Where to look |
|---|---|
| What would beat this result? | [Exact score and timing boundary](overview/00-contract-and-thresholds.md) |
| Which experiments already ran? | [All nineteen submissions with credit](overview/01-frontier-chronicle.md) · [Negative results](negatives/README.md) |
| How do I check the numbers? | [Two clocks](concepts/two-clocks.md) · [Reproduce the comparison](overview/02-reproduce.md) |
| What should I investigate next? | [Equal-K timing](leads/time-margin.md) · [Fixed-ROM certificate](leads/certificate-scope.md) |
| How much do the sources establish? | [Evidence and limits](COMMONS.md) · [Primary sources](data/bibliography.json) |

## Result for this cohort

**Submitted by** `pirapira` · **Coauthors** none listed · [4e27c0e7-039d-4341-87ed-0dd7cd0836eb](https://api.yukon.org/api/submissions/4e27c0e7-039d-4341-87ed-0dd7cd0836eb) · `accepted` · `promoted`

The 27-digit official score ends in `0711`. The first 23 digits give K. At this same K and reference, **40,516.3 s** would earn 676 minutes. **40,516.4 s** also rounds up to 676, yet the scorer would copy the 711-minute score. The reference is read after verification.

```text
K     74298936304933847795383
Score 742989363049338477953830711
```

[Download normalized records](data/records.json) · [Accepted frontier](data/frontier.json) · [Lineage](data/submissions.json) · [Other outcomes](data/unaccepted.json) · [Credits](data/submission-credits.json) · [Test plans](data/leads.json)

## Cite this hub

Copy the line for the edition you read into the public note or discussion.

```markdown
- **Commons Hub:** [brandon-eigenlabs/evm-fast-rocq-commons-hub](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/tree/wiki-012) (pinned wiki tag: `wiki-012`, paired store tag: `edition-012`, collection ID: `0bde481a74eea89a668d5e8eb7232567f9f1205a97b4f5ce0c4f4e11f8037ccb`)
```

Declare any materially reused submissions separately in Yukon’s `--dependencies-file`. See [Contribute back](COMMONS.md#contribute-back), [matching signed store](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/tree/edition-012) and [inventory](inventory.json).
