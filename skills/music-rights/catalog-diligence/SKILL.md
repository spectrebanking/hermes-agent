---
name: catalog-diligence
description: "Value a catalog and draft an acquisition diligence memo."
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos]
metadata:
  hermes:
    tags: [music-rights, valuation, diligence, catalog, publishing, acquisitions]
    category: music-rights
    related_skills: [royalty-recovery, match-triage, rights-research]
    requires_toolsets: [terminal, file]
---

# Catalog Diligence Skill

Runs the sibling `Publishing-music-company-` pipeline's valuation and governance
stages over a target catalog and drafts a diligence memo with a low/base/high
range, the implied multiple, Dollar Age, and any red flags. Hermes never
commits money or sends the memo — it drafts the number for a human to decide on.

## When to Use

- "Value this catalog" / "what should we pay for X's songs?"
- A seller has sent royalty statements and you need a defensible offer range
- You need to sanity-check an asking price against the pipeline's model
- Before drafting an LOI or moving to closing-grade diligence

## Prerequisites

- The `Publishing-music-company-` pipeline repo checked out somewhere on disk
  (commonly a sibling directory next to `hermes-agent`). If you don't know the
  path, use `search_files` for a directory containing `src/pipeline/orchestrator.py`
  before asking the user.
- Python 3.9+. The core pipeline (models, matching, governance, valuation,
  learning) is pure stdlib — no `pip install` needed for diligence work. Live
  connectors (`pip install -e ".[live]"`) are not required here: valuation runs
  against a `CatalogAsset` you assemble from whatever statements the seller
  provided, not a live ingest.
- All pipeline commands run with `PYTHONPATH=src` from inside that repo's root
  (its own package is `pipeline`, importable only that way — there is no
  `pip install`d entry point).

## How to Run

Import surface (`src/pipeline/__init__.py`):

```python
from pipeline import Pipeline, ConnectorRegistry, Governor, Valuator, Matcher
from pipeline.models import (CatalogAsset, Work, Recording, RoyaltyLine, Party,
                             PartyRole, OwnershipShare, Provenance, DataSource,
                             RightType)
```

### 1. Build the `CatalogAsset` from the seller's data

There is no file-format loader in the pipeline — you build the object
directly, the same way `examples/demo_pipeline.py` does, but from the real
statements (`read_file` a CSV/spreadsheet export, or transcribe from a PDF).
Only fill in identifiers you actually have; leave the rest `None` and let
governance flag it (see Pitfalls) rather than inventing an ISWC/ISRC/IPI.

```python
import datetime as _dt
from decimal import Decimal
from pipeline.models import (CatalogAsset, Work, Recording, RoyaltyLine, Party,
                             PartyRole, OwnershipShare, Provenance, DataSource,
                             RightType)

prov = Provenance(source=DataSource.MANUAL, source_record_id="seller-statement-2026-06",
                  retrieved_at=_dt.datetime.utcnow(), confidence=1.0)
writer = Party("Jane Songsmith", PartyRole.SONGWRITER, ipi="00000000265", provenance=prov)
pub = Party("Seller Publishing LLC", PartyRole.PUBLISHER, provenance=prov)

work = Work(title="Midnight Ledger", iswc="T0345246801",
            writers=[OwnershipShare(writer, RightType.PERFORMANCE, Decimal("100"), provenance=prov)],
            publishers=[OwnershipShare(pub, RightType.MECHANICAL, Decimal("100"), provenance=prov)],
            provenance=[prov])
rec = Recording(title="Midnight Ledger", artist="Jane Songsmith", isrc="USRC12400001",
                work_iswc="T0345246801", provenance=[prov])

royalties = [
    RoyaltyLine(RightType.MECHANICAL, DataSource.MLC, _dt.date(2025, 6, 1), _dt.date(2025, 6, 30),
                Decimal("980"), work_iswc="T0345246801", provenance=prov),
    # ... one RoyaltyLine per statement period/right-type row
]

catalog = CatalogAsset(name="Target Catalog", works=[work], recordings=[rec],
                        royalties=royalties, asking_price=Decimal("250000"))
```

### 2. Run the pipeline and print the report

```bash
PYTHONPATH=src python3 -c "
import json
from pipeline import Pipeline, Governor, Matcher, Valuator
from pipeline.connectors.base import ConnectorRegistry
# ... build 'catalog' as above (or exec a script that builds it) ...
report = Pipeline(ConnectorRegistry(), Governor(), Matcher(), Valuator()).run(catalog=catalog)
print(json.dumps(report.summary(), indent=2))
"
```

In practice, write the catalog-building code and the `Pipeline(...).run(...)`
call into one script (via `write_file`) and execute it with `terminal` — don't
try to cram the whole catalog into a one-line `-c` string once it has more
than a couple of works.

### 3. Read the `RunReport.summary()` shape

```json
{
  "stages": [{"stage": "govern", "in": 2, "out": 2, "notes": ["quality=0.850", "errors=0"]}],
  "governance": {"records_checked": 2, "issues": {"warn": 1}, "quality_score": 0.85, "passed": true},
  "matches": {"auto": 1, "review": 0, "total": 1},
  "valuation": {
    "nps_ltm": "11760", "method_values": {"nps_multiple": "141120", "dcf": "94081"},
    "range": {"low": "94081", "base": "117601", "high": "141120"},
    "dollar_age_years": "0.51", "implied_multiple": "10.00", "notes": []
  }
}
```

**Governance gates valuation entirely** (`Pipeline.run`, `orchestrator.py`):
if `report.governance.passed` is `False` (any `Severity.ERROR` issue),
`report.valuation` is `None` and the `value` stage is marked
`"blocked: governance errors present"`. Fix the flagged records
(`report.governance.errors` — a list of `Issue(code, severity, entity, message)`)
and re-run before you have a number to put in the memo.

## Quick Reference

| Need | Real call |
|---|---|
| Full run | `Pipeline(ConnectorRegistry(), Governor(), Matcher(), Valuator()).run(catalog=catalog)` -> `RunReport` |
| Governance only | `Governor().review_catalog(catalog)` -> `GovernanceReport` |
| Valuation only (governance must already pass) | `Valuator().value(catalog)` -> `Valuation` |
| Dollar Age alone | `Valuator().dollar_age(catalog.royalties)` -> years or `None` |
| NPS (LTM) | `catalog.net_publisher_share_ltm()` |
| Report as dict | `report.summary()` / `valuation.as_dict()` / `governance.summary()` |

`Valuation` fields (`pipeline/valuation.py`): `nps_ltm`, `method_values`
(`{"nps_multiple": ..., "dcf": ...}`), `low`, `base`, `high`,
`dollar_age_years`, `implied_multiple`, `notes`. `base` is the midpoint of the
NPS-multiple and DCF methods, not a third independent estimate.

Default `ValuationInputs` (`pipeline/valuation.py`) — cite these in the memo
so the number is reproducible: `base_multiple=12`, `discount_rate=0.11`,
`annual_decay=0.12`, `horizon_years=20`, `dollar_age_pivot=3.0` years,
`dollar_age_sensitivity=0.6` multiple-points per year. If the target operation
has run its own `LearningLoop` and persisted a newer `ModelState`, use that
state's `valuation` inputs instead of the defaults and say so in the memo.

## Procedure

1. Locate the pipeline repo and confirm `PYTHONPATH=src` resolves `pipeline`.
2. Build `CatalogAsset` from the seller's actual statements — real identifiers
   where you have them, `None` where you don't.
3. Run `Pipeline(...).run(catalog=catalog)`.
4. If `report.governance.passed` is `False`: list every `report.governance.errors`
   entry (code + entity + message) for the human, fix what's fixable from the
   source data, and re-run. Don't force a valuation past a governance block.
5. Once governance passes, read `report.valuation` and `report.matches`
   (`auto` / `review` / `total` counts — non-zero `review` means some
   recordings aren't confidently tied to a work yet; see the `match-triage`
   skill before treating the catalog's revenue base as fully resolved).
6. Note every `WARN`-level issue even though it didn't block the run —
   `ORPHAN_RECORDING` in particular (a recording's `work_iswc` isn't among
   the catalog's own works) is a black-box-royalty flag worth its own line
   in the memo; see the `royalty-recovery` skill.
7. Draft the memo from `templates/diligence-memo.md`: range, implied
   multiple, Dollar Age, quality score, flags, and — if `catalog.asking_price`
   is set — the buy/pass signal (`base` vs. `asking_price`).
8. Hand the memo to the human. Nothing here sends an offer or commits money.

## Pitfalls

1. **One bad record blocks the whole valuation.** Governance is catalog-wide:
   a single `SPLIT_IMBALANCE` or `NO_PROVENANCE` error anywhere sets
   `report.governance.passed = False` and `report.valuation` stays `None` for
   every work in the run, not just the offending one. For a large catalog,
   fix-and-rerun in batches rather than treating one flag as blocking
   everything you already trust.
2. **Don't fabricate identifiers to silence warnings.** A missing ISWC/ISRC
   is `Severity.WARN` (`ISWC_MISSING`/`ISRC_MISSING`), not an error — it's
   honest signal, not a defect to paper over. Only real, verified identifiers
   should ever be entered (cross-check via the `rights-research` skill).
3. **`quality_score()` penalizes warnings too** (`weight = {info: 0, warn:
   0.25, error: 1.0}` in `governance.py`), so a "passed" run (no errors) can
   still have a mediocre score from missing identifiers — report the score,
   not just pass/fail.
4. **Decimal, not float.** Every monetary/percentage field in `models.py` and
   `valuation.py` is `Decimal`. Build catalogs with `Decimal("...")` string
   construction to avoid float-precision drift in the split/valuation math.
5. **Web-tool-only lookups (Songview/ACE/CPRS) are diligence input, not
   pipeline input.** `Governor.may_persist(AccessTier.WEB_TOOL_ONLY)` is
   always `False` — findings from those sources belong in the memo's prose,
   not instantiated as `Work`/`Recording` records. See `rights-research`.
6. **`base` is a blend, not a bid.** It's the average of the NPS-multiple and
   DCF methods with no market-comp adjustment beyond Dollar Age's effect on
   the multiple — state the method and inputs in the memo so a human reader
   can second-guess the assumptions, not just the output number.

## Verification

- [ ] `report.governance.passed` is `True` before quoting a valuation
- [ ] Memo states `low`/`base`/`high`, `implied_multiple`, `dollar_age_years`,
      and the `ValuationInputs` used (defaults or a cited `ModelState` version)
- [ ] Every `WARN`/`ERROR` issue is either resolved or explicitly called out
      in the memo (especially `ORPHAN_RECORDING` and `SPLIT_IMBALANCE`)
- [ ] `matches.review` count is reconciled or handed to `match-triage`
- [ ] Memo makes no offer and commits no money — it is a draft for the human
