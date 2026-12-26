---
id: rocqscore
title: "EVM.fast Rocq scoring implementation"
role: paper-note
status: verified
cites: []
submissions: []
relations:
  - { rel: related, target: concepts/two-clocks.md }
  - { rel: related, target: https://github.com/Layr-Labs/evm.fast-rocq/blob/1d677fd189b2f0b9b5c2902911e75b2b5b218b0e/scripts/time_score.py }
---

# EVM.fast Rocq scoring implementation

[Rocq home](../README.md) · [Exact score](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Outcomes](../negatives/README.md)

Rocq · Created before **2026-12-26T14:00:00Z** · Statuses read through **2026-12-26T14:39:37.906590Z**. Later arrivals belong to the next review.

[Primary source](https://github.com/Layr-Labs/evm.fast-rocq/blob/1d677fd189b2f0b9b5c2902911e75b2b5b218b0e/scripts/time_score.py) · Layr-Labs, 2026 · Pinned benchmark source

**Locator** · scripts/time_score.py, lines 31–78 and main. See also scripts/run.py, lines 48–62 and 93–111.

A finite score packs the bound and the last four time digits into one integer. The official post-processing step consults the open record after verification.

**Use here** · Model the decision using unrounded K, reported seconds, the finishing record and a strict integer comparison.

**Limit** · The source shows the rule at this pin. It does not reveal a historical record lookup or an independently verified evaluator hash.

[Workflow order](https://github.com/Layr-Labs/evm.fast-rocq/blob/1d677fd189b2f0b9b5c2902911e75b2b5b218b0e/.github/workflows/benchmark.yml#L55-L61) · [Test the boundary](../leads/time-margin.md)

[Bibliography](../data/bibliography.json) · [BibTeX](../data/bibliography.bib) · [CSL](../data/bibliography.csl.json)
