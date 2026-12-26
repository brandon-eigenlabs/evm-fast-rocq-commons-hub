# EVM.fast Rocq · Edition 002

Rocq · Created before **2026-12-26T09:29:44Z** · Statuses read through **2026-12-26T09:32:12.239322Z**. Later arrivals belong to the next review.

**One finite result, three scored rejections, two intake rejections, one cancellation and two runs awaiting a verdict.** The four scored revisions contain the same 1,028,080 ROM bytes. Only [8e4d6e99](https://api.yukon.org/api/submissions/8e4d6e99-0760-4ccc-8817-c3430f6da9d3) has a finite bound. A different certificate can change how this program ranks even when the bytes stay fixed. [See the controlled comparison](submissions/8e4d6e99.md).

**What changed since [001](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/tree/wiki-001)?** `pirapira`’s [34ab1bdb](https://api.yukon.org/api/submissions/34ab1bdb-5ca4-40e3-84f3-309bd268f7fa) was cancelled by the submitter. Check `hashsmasher420`’s [ff10009f](https://api.yukon.org/api/submissions/ff10009f-0658-4c2d-a825-ec6138908455) and `pirapira`’s [4e183c67](https://api.yukon.org/api/submissions/4e183c67-44c4-4e1d-bec9-f8eb166d35d6) for new verdicts. Neither supplied a score at capture. The promoted record held. Before repeating a timing test, [compare the same run against two finishing records](overview/00-contract-and-thresholds.md#if-the-record-changes-during-verification).

| Question | Where to look |
|---|---|
| What would beat this result? | [Exact score and timing boundary](overview/00-contract-and-thresholds.md) |
| Which experiments already ran? | [All nine submissions with credit](overview/01-frontier-chronicle.md) · [Negative results](negatives/README.md) |
| How do I check the numbers? | [Two clocks](concepts/two-clocks.md) · [Reproduce the comparison](overview/02-reproduce.md) |
| What should I investigate next? | [Equal-K timing](leads/time-margin.md) · [Fixed-ROM certificate](leads/certificate-scope.md) |
| How much do the sources establish? | [Evidence and limits](COMMONS.md) · [Primary sources](data/bibliography.json) |

## At the cutoff

**Submitted by** `pirapira` · **Coauthors** none listed · [8e4d6e99-0760-4ccc-8817-c3430f6da9d3](https://api.yukon.org/api/submissions/8e4d6e99-0760-4ccc-8817-c3430f6da9d3) · `accepted` · `promoted`

The 164-digit official score ends in `0357`. Its first 160 digits are the step bound K. At that K, a verified time of **20,320.2 s** would earn 339 minutes against this record. A time of **20,320.3 s** would leave the score tied at 357 minutes even though it also rounds up to 339. The record read after verification can change. Check the [live listing](https://api.yukon.org/api/benchmarks/6d5b70a5-625e-4d9b-84ed-a6e0760ba928/submissions) before using this historical comparison.

```text
K     2945228945191193617615710952465674043705812926477597500488509384424935014148916843811971614573292566335692666268673211068103536868509642123247014383858046342411
Score 29452289451911936176157109524656740437058129264775975004885093844249350141489168438119716145732925663356926662686732110681035368685096421232470143838580463424110357
```

[Download normalized records](data/records.json) · [Accepted frontier](data/frontier.json) · [Lineage](data/submissions.json) · [Other outcomes](data/unaccepted.json) · [Credits](data/submission-credits.json) · [Test plans](data/leads.json)

## Cite this hub

Copy the line for the edition you read into the public note or discussion.

```markdown
- **Commons Hub:** [brandon-eigenlabs/evm-fast-rocq-commons-hub](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/tree/wiki-002) (pinned wiki tag: `wiki-002`, paired store tag: `edition-002`, collection ID: `0bde481a74eea89a668d5e8eb7232567f9f1205a97b4f5ce0c4f4e11f8037ccb`)
```

Declare any materially reused submissions separately in Yukon’s `--dependencies-file`. See [Contribute back](COMMONS.md#contribute-back), [matching signed store](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/tree/edition-002) and [inventory](inventory.json).
