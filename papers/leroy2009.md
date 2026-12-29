---
id: leroy2009
title: "Formal verification of a realistic compiler"
role: paper-note
status: verified
cites: []
submissions: []
relations:
  - { rel: related, target: concepts/two-clocks.md }
  - { rel: related, target: https://xavierleroy.org/publi/compcert-CACM.pdf }
---

# Formal verification of a realistic compiler

[Rocq home](../README.md) · [Exact score](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Outcomes](../negatives/README.md)

Rocq · Created before **2026-12-29T19:59:04Z** · Statuses read through **2026-12-29T20:02:38.220215Z**. Later arrivals belong to the next review.

[Primary source](https://xavierleroy.org/publi/compcert-CACM.pdf) · [DOI](https://doi.org/10.1145/1538788.1538814) · Xavier Leroy, 2009 · Communications of the ACM 52(7), 107–115

**Locator** · Author manuscript, abstract and opening discussion of semantic preservation.

A compiler correctness result connects program behavior under specified source and target semantics. The result depends on that precise connection.

**Use here** · For a fixed ROM, name the certificate proposition and assumptions before inferring what a changed proof establishes.

**Limit** · The paper studies CompCert, Clight and PowerPC. It supplies neither a proof for this guest nor a quantitative K or a cross-assistant correspondence.

[Scope of the comparison](../leads/certificate-scope.md) · [Documented fidelity limits](https://github.com/Layr-Labs/evm.fast-rocq/blob/798185d0a6976b62286f6c314407de9d8bbb1df6/docs/SUBMISSIONS.md#L207-L218)

[Bibliography](../data/bibliography.json) · [BibTeX](../data/bibliography.bib) · [CSL](../data/bibliography.csl.json)
