# EVM.fast Rocq · Edition 007

Rocq · Created before **2026-12-27T20:00:00Z** · Statuses read through **2026-12-27T20:03:35.805418Z**. Later arrivals belong to the next review.

**12 submissions** · 3 finite results · 3 scored rejections · 2 intake rejections · 1 cancellation · 3 unscored verification failures · 0 awaiting a verdict.

**A slower verification won.** `pirapira`’s [5b5b9fe5](https://api.yukon.org/api/submissions/5b5b9fe5-4e6f-4c38-ab9a-9e5a0e4b8893) lowered the step bound from 78 digits to 38 on the same ROM. Verification took 4,073.0 s longer. No improvement in time alone can rescue the previous, larger K. [Compare the three promotions](submissions/5b5b9fe5.md).

**What changed since [006](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/tree/wiki-006)?** `pirapira`’s [a541f03c](https://api.yukon.org/api/submissions/a541f03c-50be-438e-a1f1-f62f9827bdde) named the record as a dependency. Verification failed. The [three job records](negatives/outcome-failed.md) explain why a failure supplies no timing comparison. Use [5b5b9fe5](https://api.yukon.org/api/submissions/5b5b9fe5-4e6f-4c38-ab9a-9e5a0e4b8893) as the captured baseline.

| Question | Where to look |
|---|---|
| What would beat this result? | [Exact score and timing boundary](overview/00-contract-and-thresholds.md) |
| Which experiments already ran? | [All twelve submissions with credit](overview/01-frontier-chronicle.md) · [Negative results](negatives/README.md) |
| How do I check the numbers? | [Two clocks](concepts/two-clocks.md) · [Reproduce the comparison](overview/02-reproduce.md) |
| What should I investigate next? | [Equal-K timing](leads/time-margin.md) · [Fixed-ROM certificate](leads/certificate-scope.md) |
| How much do the sources establish? | [Evidence and limits](COMMONS.md) · [Primary sources](data/bibliography.json) |

## At the cutoff

**Submitted by** `pirapira` · **Coauthors** none listed · [5b5b9fe5-4e6f-4c38-ab9a-9e5a0e4b8893](https://api.yukon.org/api/submissions/5b5b9fe5-4e6f-4c38-ab9a-9e5a0e4b8893) · `accepted` · `promoted`

The 42-digit official score ends in `0417`. Its first 38 digits are the step bound K. At that K, **23,725.3 s** would earn 396 minutes against this record. **23,725.4 s** also rounds up to 396 minutes, yet the official score would tie at 417 minutes. The scorer reads the reference after verification. Check the [live listing](https://api.yukon.org/api/benchmarks/6d5b70a5-625e-4d9b-84ed-a6e0760ba928/submissions) before using this example.

```text
K     56784793591395183282833555009925031301
Score 567847935913951832828335550099250313010417
```

[Download normalized records](data/records.json) · [Accepted frontier](data/frontier.json) · [Lineage](data/submissions.json) · [Other outcomes](data/unaccepted.json) · [Credits](data/submission-credits.json) · [Test plans](data/leads.json)

## Cite this hub

Copy the line for the edition you read into the public note or discussion.

```markdown
- **Commons Hub:** [brandon-eigenlabs/evm-fast-rocq-commons-hub](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/tree/wiki-007) (pinned wiki tag: `wiki-007`, paired store tag: `edition-007`, collection ID: `0bde481a74eea89a668d5e8eb7232567f9f1205a97b4f5ce0c4f4e11f8037ccb`)
```

Declare any materially reused submissions separately in Yukon’s `--dependencies-file`. See [Contribute back](COMMONS.md#contribute-back), [matching signed store](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/tree/edition-007) and [inventory](inventory.json).
