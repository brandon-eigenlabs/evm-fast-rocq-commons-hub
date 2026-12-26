---
id: certificate-scope
title: "Can the same ROM support a tighter bound?"
role: lead
status: proof-obligation
cites: [leroy2009, rocqscore]
submissions: [8e4d6e99-0760-4ccc-8817-c3430f6da9d3]
relations:
  - { rel: related, target: data/leads.json }
---

# Can the same ROM support a tighter bound?

[Rocq home](../README.md) · [Exact score](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Outcomes](../negatives/README.md)

Rocq · Created before **2026-12-26T09:29:44Z** · Statuses read through **2026-12-26T09:32:12.239322Z**. Later arrivals belong to the next review.

**proof-obligation** · A tighter finite claim may be worth investigating without changing the ROM if the corresponding proof obligation can be identified.

## Try this

Read the accepted claim, the certificate type and the earlier infinity packages. Write the exact proposition that would need to change and name every unchanged program and model assumption. Separate a proof about check time from one about guest steps.

[Certificate requirements](https://github.com/Layr-Labs/evm.fast-rocq/blob/1d677fd189b2f0b9b5c2902911e75b2b5b218b0e/docs/SUBMISSIONS.md#L14-L48) and [scope limits](https://github.com/Layr-Labs/evm.fast-rocq/blob/1d677fd189b2f0b9b5c2902911e75b2b5b218b0e/docs/SUBMISSIONS.md#L207-L218) delimit the test. Check the source identity before drawing any conclusion from verifier duration. [Background on proof scope](../papers/leroy2009.md).

**Budget and evidence** · Start with a 30-minute source comparison. A new claim requires the complete fixed certificate and an official verdict under the same track rules.

**Stop when** · the proposed change only speeds up verification, the ROM or model assumptions differ, or the candidate lacks a justified bound. Record which obligation remains open.

## What would change the recommendation

The observation that the same ROM received both infinity and a finite bound does not prove that any smaller K is attainable. The number of helper modules cannot identify the cause. Revisit with a precise tighter claim or a newly released measured package.

[Starting case](../submissions/8e4d6e99.md) · [All leads](../data/leads.json) · [Report a finding](../COMMONS.md#contribute-back)
