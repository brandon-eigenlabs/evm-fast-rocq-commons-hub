# EVM.fast Rocq · Edition 005

Rocq · Created before **2026-12-27T02:00:00Z** · Statuses read through **2026-12-27T02:03:22.901471Z**. Later arrivals belong to the next review.

**11 submissions** · 2 finite results · 3 scored rejections · 2 intake rejections · 1 cancellation · 2 unscored verification failures · 1 awaiting a verdict.

**Use the new K before comparing times.** `pirapira`’s [4e183c67](https://api.yukon.org/api/submissions/4e183c67-44c4-4e1d-bec9-f8eb166d35d6) lowered the accepted step bound from 160 digits to 78 on the same ROM. This improvement survives even if the entire time advantage disappears. [Compare both promotions](submissions/4e183c67.md).

**What changed since [004](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/tree/wiki-004)?** `hashsmasher420`’s [b3583cb8](https://api.yukon.org/api/submissions/b3583cb8-dc55-4234-b3b0-1476a650ce14) failed without an official score. It declared two dependencies, one of them an earlier failed submission. [Check the jobs and the declarations](negatives/outcome-failed.md) before drawing a conclusion about reuse. `pirapira`’s [5b5b9fe5](https://api.yukon.org/api/submissions/5b5b9fe5-4e6f-4c38-ab9a-9e5a0e4b8893) was still validating. The finite record and equal-K target stand at this cutoff.

| Question | Where to look |
|---|---|
| What would beat this result? | [Exact score and timing boundary](overview/00-contract-and-thresholds.md) |
| Which experiments already ran? | [All eleven submissions with credit](overview/01-frontier-chronicle.md) · [Negative results](negatives/README.md) |
| How do I check the numbers? | [Two clocks](concepts/two-clocks.md) · [Reproduce the comparison](overview/02-reproduce.md) |
| What should I investigate next? | [Equal-K timing](leads/time-margin.md) · [Fixed-ROM certificate](leads/certificate-scope.md) |
| How much do the sources establish? | [Evidence and limits](COMMONS.md) · [Primary sources](data/bibliography.json) |

## At the cutoff

**Submitted by** `pirapira` · **Coauthors** none listed · [4e183c67-44c4-4e1d-bec9-f8eb166d35d6](https://api.yukon.org/api/submissions/4e183c67-44c4-4e1d-bec9-f8eb166d35d6) · `accepted` · `promoted`

The 82-digit official score ends in `0349`. Its first 78 digits are the step bound K. At that K, a time of **19,856.0 s** would earn 331 minutes against this record. **19,856.1 s** also rounds up to 331 minutes, yet the official score would tie at 349 minutes. The scorer reads the reference after verification. Check the [live listing](https://api.yukon.org/api/benchmarks/6d5b70a5-625e-4d9b-84ed-a6e0760ba928/submissions) before using this example.

```text
K     433854861707463676059644974521773923472112732329274914808416160717202998109061
Score 4338548617074636760596449745217739234721127323292749148084161607172029981090610349
```

[Download normalized records](data/records.json) · [Accepted frontier](data/frontier.json) · [Lineage](data/submissions.json) · [Other outcomes](data/unaccepted.json) · [Credits](data/submission-credits.json) · [Test plans](data/leads.json)

## Cite this hub

Copy the line for the edition you read into the public note or discussion.

```markdown
- **Commons Hub:** [brandon-eigenlabs/evm-fast-rocq-commons-hub](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/tree/wiki-005) (pinned wiki tag: `wiki-005`, paired store tag: `edition-005`, collection ID: `0bde481a74eea89a668d5e8eb7232567f9f1205a97b4f5ce0c4f4e11f8037ccb`)
```

Declare any materially reused submissions separately in Yukon’s `--dependencies-file`. See [Contribute back](COMMONS.md#contribute-back), [matching signed store](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/tree/edition-005) and [inventory](inventory.json).
