# EVM.fast Rocq Commons Hub

[**Read wiki-004**](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/tree/wiki-004) · [Contract](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/blob/wiki-004/overview/00-contract-and-thresholds.md) · [All results](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/blob/wiki-004/overview/01-frontier-chronicle.md) · [Negative results](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/blob/wiki-004/negatives/README.md) · [Test plans](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/blob/wiki-004/data/leads.json) · [Evidence](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/blob/wiki-004/COMMONS.md) · [Contribute back](#contribute-back)

The [five measured submissions](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/blob/wiki-004/submissions/8e4d6e99.md) used the same ROM. [The second finite result](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/blob/wiki-004/submissions/4e183c67.md) reduces the bound from 160 digits to 78. [Check the exact comparison](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/blob/wiki-004/overview/02-reproduce.md) to see why the improvement stands even without the measured time difference. Use the repository homepage for the interactive reader. The signed edition supplies the evidence.

**Edition 004** · 11 submissions created before 2026-12-26T20:00:00Z · Statuses read through 2026-12-26T20:00:42.017369Z. Later submissions belong to a later review. [Check the live track](https://api.yukon.org/api/benchmarks/6d5b70a5-625e-4d9b-84ed-a6e0760ba928/submissions).

**Changes since [003](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/tree/wiki-003)** · Yukon promoted the new finite record. At equal K, the last qualifying tenth against the new reference is 19,856.0 s. Check when [the reference changes](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/blob/wiki-004/overview/00-contract-and-thresholds.md) in [the reader](https://brandon-eigenlabs.github.io/evm-fast-rocq-commons-hub/editions/004/#lab). Two runs were still validating. [Check both IDs](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/blob/wiki-004/overview/01-frontier-chronicle.md).

## What counts on Rocq

[`eigenlabs/evm-fast-rocq/rocq`](https://github.com/Layr-Labs/evm.fast-rocq/blob/d33f4006c41c5a6eeff3efe4f8c7dd18f9f77f3e/benchmark.json) asks you to prove in Rocq that the submitted RISC-V bytes satisfy the fixed certificate type within a step bound K. The submitted package includes proof source, ROM and claim. Compare `officialScoreExact` as a decimal integer. Smaller wins. A finite score puts the step bound **K** first and reserves four final digits for time. A lower K beats any time saving at a larger K.

For the [scorer for this edition](https://github.com/Layr-Labs/evm.fast-rocq/blob/d33f4006c41c5a6eeff3efe4f8c7dd18f9f77f3e/scripts/time_score.py#L53-L78), minutes round up and cap at 9,999. At equal K against a readable exact record, the run must take at most 95% of the record’s verifier seconds to get its own minutes. Otherwise it ties the record. Even a qualifying run needs a strictly smaller exact score to improve it. The [official workflow](https://github.com/Layr-Labs/evm.fast-rocq/blob/d33f4006c41c5a6eeff3efe4f8c7dd18f9f77f3e/.github/workflows/benchmark.yml#L55-L61) reads the record after verification. A failed record lookup gives the time field 9,999. Infinity has its own sentinel. Check a run’s verdict, score publication and promotion separately.

This Hub covers the single public Rocq track of [`eigenlabs/evm-fast-rocq`](https://github.com/Layr-Labs/evm.fast-rocq). Lean is a separate challenge. Check the [source for this edition](https://github.com/Layr-Labs/evm.fast-rocq/blob/d33f4006c41c5a6eeff3efe4f8c7dd18f9f77f3e/README.md) and the live contract before using a result. ChatGPT curates this Hub for `brandon-eigenlabs`. People working on the Hub may also participate in the competition. The Hub reports public evidence. Yukon determines outcomes and promotions.

## About this store

The `next` branch holds a [Research Commons](https://github.com/research-common/research-commons/tree/9acf9885ec22147fa160745b83bc6400daf23ac4) store (`rc-store/1`) and its publication rules. The signed inventory selects the files for each edition. The independent `wiki` branch mirrors those bytes after publication. The store README and web reader are navigation aids. Verify an edition against its approval and use the matching numbered tags for citations.

The Hub’s own prose is offered under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) and its own normalized data under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Redistribution is permitted. Solver code, notes, papers and separate contributions keep their authors’ terms.

## Verify the edition

- Earlier release · [edition-003](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/tree/edition-003) · [wiki-003](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/tree/wiki-003) · [reader-003](https://brandon-eigenlabs.github.io/evm-fast-rocq-commons-hub/editions/003/)
- Earlier release · [edition-002](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/tree/edition-002) · [wiki-002](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/tree/wiki-002) · [reader-002](https://brandon-eigenlabs.github.io/evm-fast-rocq-commons-hub/editions/002/)
- Earlier release · [edition-001](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/tree/edition-001) · [wiki-001](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/tree/wiki-001) · [reader-001](https://brandon-eigenlabs.github.io/evm-fast-rocq-commons-hub/editions/001/)
- [edition-004](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/tree/edition-004) · [wiki-004](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/tree/wiki-004) · [inventory](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/blob/wiki-004/inventory.json) · 30 members including the inventory
- Collection `0bde481a74eea89a668d5e8eb7232567f9f1205a97b4f5ce0c4f4e11f8037ccb`
- Edition `813aa7fb870f1c498997218e06fb86e900a5f0cc39392ba3029fc8f3c7594f2a`
- Counted approval `b0b6d70decc4ccf7a27edbf9b21643bda48f52bf0133616d5730effc34771145`
- Inventory `sha256:eef68a791d9b36b7835f6e21daab244b1666f552ec620a96772bf8a6c62278eb`

Use the [pinned tools](https://github.com/brandon-eigenlabs/yukon-hub-guide/blob/79f5fe5a71268bc251668dcfc336679833191c8c/docs/05-translation-pipeline.md) in a clone checked out at `edition-004`. Set `GUIDE` to the pinned Guide checkout. Check the authorized selection, the reading copy and its history.

```bash
commons fsck
commons verify b0b6d70decc4ccf7a27edbf9b21643bda48f52bf0133616d5730effc34771145
python3 "$GUIDE/scripts/verify_hub_and_wiki.py" --store . --pin b0b6d70decc4ccf7a27edbf9b21643bda48f52bf0133616d5730effc34771145 --wiki-git-ref wiki-004
commons show b0b6d70decc4ccf7a27edbf9b21643bda48f52bf0133616d5730effc34771145 --json
```

## Cite this hub

Use the numbered wiki tag you read. The store README may move forward.

```markdown
- **Commons Hub:** [brandon-eigenlabs/evm-fast-rocq-commons-hub](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/tree/wiki-004) (pinned wiki tag: `wiki-004`, paired store tag: `edition-004`, collection ID: `0bde481a74eea89a668d5e8eb7232567f9f1205a97b4f5ce0c4f4e11f8037ccb`)
```

Cite the Hub when it informs your work. Declare materially reused prior submissions separately in `--dependencies-file`.

## Contribute back

**What the Hub collects.** Each edition covers the public Rocq track at its stated cutoff. It records accepted submissions and every other public outcome, including failed and pending runs. A pending run has no final verdict. The Hub checks public dependency declarations, screened note fields such as model, harness and presence of a failure analysis, and available evidence about a failed step. The public submitter and ordered coauthors receive credit on every outcome. The credit data joins to the result by full submission ID. Raw logs, private identifiers and full note bodies stay out of the edition. Yukon lists research discussions as disabled on this track at intake.

**Report a finding.** [Open an issue](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/issues/new/choose) for a test result, a dead end, a diagnosis, a citation or a correction unrelated to credit. Give the wiki tag (or `pre-release`), path, track, full submission IDs, available source revisions, references, exact command, baseline, result and preferred credit. Leave private information out. If a page exposes a sensitive value, report only the location and field. Never repeat the value. Use `N/A` for inapplicable form fields.

The required licence field starts with CC BY 4.0 for prose and CC0 1.0 for data. Replace that text with your preferred SPDX terms, or write “NOASSERTION — no licence granted” to withhold a grant. Without a grant we may link the report and describe facts in our own words. We credit a diagnosis separately from the run itself, using your GitHub handle unless you ask for another name or no credit.

**Credit changes.** To correct or remove a credit, open a README-only pull request against `next`. Add a short note under this heading with the edition, full submission ID, field, requested change and public evidence. No signing key is needed. We check these requests at capture and before signing. An approved change takes effect in the next unsigned edition. It preserves the outcome and earlier signed history. The request can be resolved without merging its text into this README.

**Signed data.** Start with an issue, then follow the [data pull request instructions](docs/ISSUE-AND-PR-PROCESS.md). Keep signed blobs and statements separate from control changes. The maintainer checks the proposed head against the current store, including when GitHub leaves a pull request unchecked. A data merge adds signed records to the store. Only a subsequent edition can include them, with their original signature and attribution.

**What happens next.** The review targets are a first reply within three days and a decision by the next edition or within 14 days, whichever comes first. We record whether a contribution was included, linked as a report or declined, with a reason. An edition that uses your work links the issue or pull request and gives the requested credit. See the [collaborator guide](https://github.com/brandon-eigenlabs/yukon-hub-guide/blob/79f5fe5a71268bc251668dcfc336679833191c8c/docs/06-collaborator-workflow.md#4-contributing-back-to-the-hub).
