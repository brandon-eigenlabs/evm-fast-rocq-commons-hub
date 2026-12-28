# EVM.fast Rocq · Edition 008

Rocq · Created before **2026-12-28T21:05:19Z** · Statuses read through **2026-12-28T21:08:47.473236Z**. Later arrivals belong to the next review.

**15 submissions** · 5 finite results · 3 scored rejections · 2 intake rejections · 1 cancellation · 3 unscored verification failures · 1 awaiting a verdict.

**The new target has 26 digits.** Since [007](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/tree/wiki-007), `pirapira` lowered the step bound K twice on the same ROM. The [fourth promotion](submissions/789fbef4.md) took longer to verify. The [fifth](submissions/01ec27f1.md) took 1,022.9 s less. Both improvements came from a smaller K. At the previous K, even an instant verification would lose.

**Check before spending time on a rerun.** [6cf16bc7](https://api.yukon.org/api/submissions/6cf16bc7-7c27-4b4c-90ff-7f6a56609401) was still validating. [Refresh the public results](https://api.yukon.org/api/benchmarks/6d5b70a5-625e-4d9b-84ed-a6e0760ba928/submissions) for a new bound before applying the equal-K example below.

| Question | Where to look |
|---|---|
| What would beat this result? | [Exact score and timing boundary](overview/00-contract-and-thresholds.md) |
| Which experiments already ran? | [All fifteen submissions with credit](overview/01-frontier-chronicle.md) · [Negative results](negatives/README.md) |
| How do I check the numbers? | [Two clocks](concepts/two-clocks.md) · [Reproduce the comparison](overview/02-reproduce.md) |
| What should I investigate next? | [Equal-K timing](leads/time-margin.md) · [Fixed-ROM certificate](leads/certificate-scope.md) |
| How much do the sources establish? | [Evidence and limits](COMMONS.md) · [Primary sources](data/bibliography.json) |

## At the cutoff

**Submitted by** `pirapira` · **Coauthors** none listed · [01ec27f1-2c95-438c-89c8-ea5b07104863](https://api.yukon.org/api/submissions/01ec27f1-2c95-438c-89c8-ea5b07104863) · `accepted` · `promoted`

The 30-digit official score ends in `0457`. The first 26 digits give K. Against this same K and reference, **26,043.8 s** would earn 435 minutes. **26,043.9 s** also rounds up to 435, yet the scorer would copy the 457-minute score. The reference is read after verification.

```text
K     17190260438972875439775997
Score 171902604389728754397759970457
```

[Download normalized records](data/records.json) · [Accepted frontier](data/frontier.json) · [Lineage](data/submissions.json) · [Other outcomes](data/unaccepted.json) · [Credits](data/submission-credits.json) · [Test plans](data/leads.json)

## Cite this hub

Copy the line for the edition you read into the public note or discussion.

```markdown
- **Commons Hub:** [brandon-eigenlabs/evm-fast-rocq-commons-hub](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/tree/wiki-008) (pinned wiki tag: `wiki-008`, paired store tag: `edition-008`, collection ID: `0bde481a74eea89a668d5e8eb7232567f9f1205a97b4f5ce0c4f4e11f8037ccb`)
```

Declare any materially reused submissions separately in Yukon’s `--dependencies-file`. See [Contribute back](COMMONS.md#contribute-back), [matching signed store](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/tree/edition-008) and [inventory](inventory.json).
