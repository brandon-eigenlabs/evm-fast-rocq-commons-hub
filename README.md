# EVM.fast Rocq · Edition 011

Rocq · Created before **2026-12-30T14:04:57Z** · Statuses read through **2026-12-30T14:05:30.684429Z**. Later arrivals belong to the next review.

**18 submissions** · 7 finite results · 3 scored rejections · 2 intake rejections · 2 cancellations · 3 unscored verification failures · 1 awaiting a verdict.

**Two 24-digit bounds, different scores.** `pirapira`’s [seventh promotion](submissions/004b88a1.md) cut the certified step bound K by about 75.58% on the same ROM. Verification took 3,010.2 seconds longer. The score includes 675 minutes, up from 625. Even a zero-minute run at the old K would lose.

**Before spending time on a rerun**, compare your K with the [latest accepted result](https://api.yukon.org/api/benchmarks/6d5b70a5-625e-4d9b-84ed-a6e0760ba928/submissions). At equal K, [try the two timing examples](overview/00-contract-and-thresholds.md). The next filing by `pirapira`, [4e27c0e7](https://api.yukon.org/api/submissions/4e27c0e7-039d-4341-87ed-0dd7cd0836eb), was still validating. It gives no measured target yet.

| Question | Where to look |
|---|---|
| What would beat this result? | [Exact score and timing boundary](overview/00-contract-and-thresholds.md) |
| Which experiments already ran? | [All eighteen submissions with credit](overview/01-frontier-chronicle.md) · [Negative results](negatives/README.md) |
| How do I check the numbers? | [Two clocks](concepts/two-clocks.md) · [Reproduce the comparison](overview/02-reproduce.md) |
| What should I investigate next? | [Equal-K timing](leads/time-margin.md) · [Fixed-ROM certificate](leads/certificate-scope.md) |
| How much do the sources establish? | [Evidence and limits](COMMONS.md) · [Primary sources](data/bibliography.json) |

## Result for this cohort

**Submitted by** `pirapira` · **Coauthors** none listed · [004b88a1-804f-423c-859f-9961b7c71e8d](https://api.yukon.org/api/submissions/004b88a1-804f-423c-859f-9961b7c71e8d) · `accepted` · `promoted`

The 28-digit official score ends in `0675`. The first 24 digits give K. Against this same K and reference, **38,449.3 s** would earn 641 minutes. **38,449.4 s** also rounds up to 641, yet the scorer would copy the 675-minute score. The reference is read after verification.

```text
K     164359738649767623334675
Score 1643597386497676233346750675
```

[Download normalized records](data/records.json) · [Accepted frontier](data/frontier.json) · [Lineage](data/submissions.json) · [Other outcomes](data/unaccepted.json) · [Credits](data/submission-credits.json) · [Test plans](data/leads.json)

## Cite this hub

Copy the line for the edition you read into the public note or discussion.

```markdown
- **Commons Hub:** [brandon-eigenlabs/evm-fast-rocq-commons-hub](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/tree/wiki-011) (pinned wiki tag: `wiki-011`, paired store tag: `edition-011`, collection ID: `0bde481a74eea89a668d5e8eb7232567f9f1205a97b4f5ce0c4f4e11f8037ccb`)
```

Declare any materially reused submissions separately in Yukon’s `--dependencies-file`. See [Contribute back](COMMONS.md#contribute-back), [matching signed store](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/tree/edition-011) and [inventory](inventory.json).
