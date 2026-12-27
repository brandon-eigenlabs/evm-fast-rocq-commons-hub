---
id: reproduce
title: "Reproduce the comparison offline"
role: overview
status: verified
cites: [json8259, rocqscore]
submissions: [8e4d6e99-0760-4ccc-8817-c3430f6da9d3, 4e183c67-44c4-4e1d-bec9-f8eb166d35d6, 5b5b9fe5-4e6f-4c38-ab9a-9e5a0e4b8893]
relations:
  - { rel: related, target: data/records.json }
  - { rel: related, target: data/submission-credits.json }
---

# Reproduce the comparison offline

[Rocq home](../README.md) · [Exact score](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Outcomes](../negatives/README.md)

Rocq · Created before **2026-12-27T20:00:00Z** · Statuses read through **2026-12-27T20:03:35.805418Z**. Later arrivals belong to the next review.

Use the [paired wiki tag](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/tree/wiki-007) verified against the [store](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/tree/edition-007). Run this from the wiki root with Python 3. It reads only the normalized JSON. It performs no verifier run or network request.

```python
from decimal import Decimal
from pathlib import Path
import json

rows = json.loads(Path("data/records.json").read_text())["records"]
first, previous, winner = sorted((r for r in rows if r["status"] == "accepted"),
                          key=lambda r: r["promoted_at"])
assert winner["submission_id"] == "5b5b9fe5-4e6f-4c38-ab9a-9e5a0e4b8893"
score = int(winner["official_score_exact"])
k, minutes = divmod(score, 10000)
assert len(str(k)) == 38 and str(k) == winner["bound_k"] and minutes == 417
assert int(previous["bound_k"]) < int(first["bound_k"])
assert 10000*k + 9999 < 10000*int(previous["bound_k"])
threshold = Decimal(winner["verify_seconds"]) * Decimal("0.95")
assert threshold == Decimal("23725.395")
for s in ["23725.3", "23725.4"]:
    secs = Decimal(s)
    own = min(9999, int((secs / 60).to_integral_value(rounding="ROUND_CEILING")))
    compared = 10000*k + own if float(secs) <= float(winner["verify_seconds"]) * 0.95 else score
    print(s, own, compared % 10000, compared < score)
measured = [r for r in rows if r["official_score_exact"] is not None]
assert len(measured) == 6 and len({r["rom_sha256"] for r in measured}) == 1
assert len({r["seal_sha256"] for r in measured}) == 1
assert len({r["source_tree"] for r in measured}) == 5
assert sum(int(r["official_score_exact"]) == 10**300 for r in measured) == 3
```

Expected output, conditional on this exact reference and equal K.

```text
23725.3 396 396 True
23725.4 396 417 False
```

## Check the public inputs

1. Compare [5b5b9fe5-4e6f-4c38-ab9a-9e5a0e4b8893](https://api.yukon.org/api/submissions/5b5b9fe5-4e6f-4c38-ab9a-9e5a0e4b8893) with [the claim file](https://github.com/Layr-Labs/evm.fast-rocq/blob/8f2444ccde2a183c5ff68fd4da55df979307e79c/submission/claim.json). Parse the claim with integer support, such as Python `json.loads`. Keep `officialScoreExact` as a string until conversion. The platform’s display scalar, rounded metrics claim and the old `claimedScore` fields serve different purposes. [Precision limits](../papers/json8259.md).
2. For each [metric revision](../submissions/8e4d6e99.md) open its Git commit and tree. Compare the root entries and the `submission/` entries. Read `claim.json`. Check the 1,028,080 bytes of `rom.bin` against `2ce35ede086b882d8ab68c4b1a1486919a5f4e475cffeaf43b0a85c59f78ce6d` using SHA-256. No execution is needed. The seal digest in these records is `47ae7a3408c995e4fe36b4a2472da1a2b0b58ebec2f557dcc1550b28f7e8543c`.
3. Join the [credit register](../data/submission-credits.json) to [unaccepted outcomes](../data/unaccepted.json) and [accepted lineage](../data/submissions.json) to [standings](../data/frontier.json) by full ID. Reopen [the listing](https://api.yukon.org/api/benchmarks/6d5b70a5-625e-4d9b-84ed-a6e0760ba928/submissions) to detect later settlements. Check each public attribution endpoint by adding `/attribution` to the submission URL. Follow the cursor to the end. A 404 leaves the public graph unknown.

The examples deliberately use one normal readable exact record. Re-evaluate the [fallback cases](00-contract-and-thresholds.md) when changing the inputs.
