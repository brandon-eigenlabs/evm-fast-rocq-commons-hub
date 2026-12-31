---
id: reproduce
title: "Reproduce the comparison offline"
role: overview
status: verified
cites: [json8259, rocqscore]
submissions: [8e4d6e99-0760-4ccc-8817-c3430f6da9d3, 4e183c67-44c4-4e1d-bec9-f8eb166d35d6, 5b5b9fe5-4e6f-4c38-ab9a-9e5a0e4b8893, 789fbef4-0f88-48ed-89a0-67d11b5c8758, 01ec27f1-2c95-438c-89c8-ea5b07104863, b181faf6-a35c-4a5b-963c-e46265c1ae06, 004b88a1-804f-423c-859f-9961b7c71e8d, 4e27c0e7-039d-4341-87ed-0dd7cd0836eb]
relations:
  - { rel: related, target: data/records.json }
  - { rel: related, target: data/submission-credits.json }
---

# Reproduce the comparison offline

[Rocq home](../README.md) · [Exact score](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Outcomes](../negatives/README.md)

Rocq · Created before **2026-12-31T02:40:47Z** · Statuses read through **2026-12-31T02:41:29.725954Z**. Later arrivals belong to the next review.

Use the [paired wiki tag](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/tree/wiki-012) verified against the [store](https://github.com/brandon-eigenlabs/evm-fast-rocq-commons-hub/tree/edition-012). Run this from the wiki root with Python 3. It reads only the normalized JSON. It performs no verifier run or network request.

```python
from decimal import Decimal
from pathlib import Path
import json

rows = json.loads(Path("data/records.json").read_text())["records"]
first, second, third, fourth, fifth, sixth, previous, winner = sorted((r for r in rows if r["status"] == "accepted"),
                          key=lambda r: r["promoted_at"])
assert winner["submission_id"] == "4e27c0e7-039d-4341-87ed-0dd7cd0836eb"
score = int(winner["official_score_exact"])
k, minutes = divmod(score, 10000)
assert len(str(k)) == 23 and str(k) == winner["bound_k"] and minutes == 711
assert len(previous["bound_k"]) == 24 and int(previous["bound_k"]) < int(first["bound_k"])
assert round(100*(1-Decimal(k)/Decimal(previous["bound_k"])),2) == Decimal("54.79")
assert previous["submission_id"] not in winner["declared_dependencies"]
assert 10000*k + 9999 < 10000*int(previous["bound_k"])
threshold = Decimal(winner["verify_seconds"]) * Decimal("0.95")
assert threshold == Decimal("40516.36")
for s in ["40516.3", "40516.4"]:
    secs = Decimal(s)
    own = min(9999, int((secs / 60).to_integral_value(rounding="ROUND_CEILING")))
    compared = 10000*k + own if float(secs) <= float(winner["verify_seconds"]) * 0.95 else score
    print(s, own, compared % 10000, compared < score)
measured = [r for r in rows if r["official_score_exact"] is not None]
assert len(measured) == 11 and len({r["rom_sha256"] for r in measured}) == 1
assert len({r["seal_sha256"] for r in measured}) == 1
assert len({r["source_tree"] for r in measured}) == 10
assert sum(int(r["official_score_exact"]) == 10**300 for r in measured) == 3
```

Expected output, conditional on this exact reference and equal K.

```text
40516.3 676 676 True
40516.4 676 711 False
```

## Check the public inputs

1. Compare [4e27c0e7-039d-4341-87ed-0dd7cd0836eb](https://api.yukon.org/api/submissions/4e27c0e7-039d-4341-87ed-0dd7cd0836eb) with [the claim file](https://github.com/Layr-Labs/evm.fast-rocq/blob/b793b3adf1b128dea676693ac5f53f2abf7802ca/submission/claim.json). Parse the claim with integer support, such as Python `json.loads`. Keep `officialScoreExact` as a string until conversion. The platform’s display scalar, rounded metrics claim and the old `claimedScore` fields serve different purposes. [Precision limits](../papers/json8259.md).
2. For each [metric revision](../submissions/8e4d6e99.md) open its Git commit and tree. Compare the root entries and the `submission/` entries. Read `claim.json`. Check the 1,028,080 bytes of `rom.bin` against `2ce35ede086b882d8ab68c4b1a1486919a5f4e475cffeaf43b0a85c59f78ce6d` using SHA-256. No execution is needed. The seal digest in these records is `47ae7a3408c995e4fe36b4a2472da1a2b0b58ebec2f557dcc1550b28f7e8543c`.
3. Join the [credit register](../data/submission-credits.json) to [unaccepted outcomes](../data/unaccepted.json) and [accepted lineage](../data/submissions.json) to [standings](../data/frontier.json) by full ID. Reopen [the listing](https://api.yukon.org/api/benchmarks/6d5b70a5-625e-4d9b-84ed-a6e0760ba928/submissions) to detect later settlements. Check each public attribution endpoint by adding `/attribution` to the submission URL. Follow the cursor to the end. A 404 leaves the public graph unknown.

The examples deliberately use one normal readable exact record. Re-evaluate the [fallback cases](00-contract-and-thresholds.md) when changing the inputs.
