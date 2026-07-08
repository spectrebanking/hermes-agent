---
name: royalty-recovery
description: "Find unmatched recordings and draft MLC claim documentation."
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos]
metadata:
  hermes:
    tags: [music-rights, royalties, mlc, black-box, governance, claims]
    category: music-rights
    related_skills: [catalog-diligence, match-triage, rights-research]
    requires_toolsets: [terminal, file]
---

# Royalty Recovery Skill

Finds recordings in a catalog whose composition isn't matched in the sibling
`Publishing-music-company-` pipeline's governance layer — the mechanism
behind "black-box" mechanical royalties — and drafts MLC claim documentation
for a human to file. Hermes never files a claim: the pipeline has no write
path to the MLC, and the safety rail is deliberate on top of that anyway.

## When to Use

- "What royalties are we not collecting on this catalog?"
- After a `catalog-diligence` run flagged `ORPHAN_RECORDING` warnings
- Periodic (e.g. weekly, per a `cronjob`) sweep of an owned catalog for
  newly-unmatched recordings

## Prerequisites

- The `Publishing-music-company-` repo on disk; run everything with
  `PYTHONPATH=src` from its root (pure stdlib, no install needed for this).
- A `CatalogAsset` already governed once (see `catalog-diligence` for how to
  build one from statements) — this skill reads the same object.
- Optional: `MB_CONTACT` env var set (a contact email) if you want to
  corroborate a candidate recording against MusicBrainz before drafting a
  claim — see step 3.

## How It Works (the real signal)

`Governor._check_orphans` (called inside `review_catalog`, `governance.py`)
flags every `Recording` whose `work_iswc` doesn't match any `Work.iswc`
already in the same catalog:

```python
# governance.py, _check_orphans — this is the actual check, not paraphrased
iswcs = {normalize_iswc(w.iswc) for w in asset.works if w.iswc}
for r in asset.recordings:
    n = normalize_iswc(r.work_iswc) if r.work_iswc else None
    if n and n not in iswcs:
        # Issue("ORPHAN_RECORDING", Severity.WARN, f"Recording<{r.title!r}>",
        #       "links to an ISWC not present in this catalog "
        #       "(unmatched -> potential black-box royalties)")
```

It's a `Severity.WARN`, not `ERROR` — it does **not** block valuation, which
is exactly why it's easy to miss: a catalog can "pass" governance while
quietly leaking mechanicals on one of its own recordings.

Run it directly:

```python
from pipeline import Governor
report = Governor().review_catalog(catalog)
orphans = [i for i in report.issues if i.code == "ORPHAN_RECORDING"]
for issue in orphans:
    print(issue.entity, "-", issue.message)
```

Each `issue.entity` is the string `f"Recording<{r.title!r}>"` — to get back
to the actual `Recording` object (its `isrc`, `artist`, `work_iswc`), match
on title against `catalog.recordings`, or (better) walk
`catalog.recordings` directly and re-run the same `normalize_iswc(...) not
in {iswcs}` check yourself so you keep the object, not just its label.

## Corroborate Before Drafting

Don't draft a claim off a title match alone. Cross-check the orphan
recording against MusicBrainz for its ISRC and any linked work ISWC it
already carries there:

```python
from pipeline.connectors.base import ConnectorConfig
from pipeline.connectors.musicbrainz import MusicBrainzConnector

mb = MusicBrainzConnector(ConnectorConfig(secrets={"MB_CONTACT": "ops@yourdomain.com"}))
for candidate in mb.fetch(isrc=rec.isrc) if rec.isrc else mb.fetch(q=f"{rec.title} {rec.artist}", limit=5):
    print(candidate.title, candidate.artist, candidate.isrc, candidate.external_ids.get("mbid"))
```

`fetch()` takes `isrc=` (exact lookup) or `q=` (free-text search, `limit=`
default 25) — there is no other query shape (`connectors/musicbrainz.py`).
Pace calls yourself (~1/sec, per the connector's own docstring) — nothing in
`Pipeline.ingest()` or the connector auto-throttles despite
`rate_limit_qps` being declared on the class; it's contract, not enforcement.

For ownership evidence beyond MusicBrainz (does *this catalog's* publisher
actually hold the composition?), use the `rights-research` skill (Songview /
ACE / CPRS) — those are web-tool-only and belong in the claim packet's prose,
never fed back into the pipeline as ingested records.

## Draft, Don't File

There is no MLC write API to call. `pipeline/connectors/mlc.py`'s
`MLCConnector.fetch()` is a stub — its body is `return; yield` — and even a
live member connection would be **read-only lookups**; the pipeline's own
docs (`docs/02-data-sources-and-apis.md`) are explicit that registration and
claiming happen via the **MLC Portal UI, bulk CSV, or a CWR file**, never a
public write endpoint. So "draft a claim" means: fill out
`templates/mlc-claim-draft.md` with everything a human needs to act — it
does not mean generating a CWR file or calling anything that submits.

Fill the template from the real model fields so nothing is invented:

- `work.title`, `work.iswc` (or "unregistered — needs CWR" if `None`)
- `work.writers` / `work.publishers` — each `OwnershipShare.party.name`,
  `.party.ipi`, `.share_pct`, `.territory`
- The orphaned `Recording`: `title`, `artist`, `isrc`, `work_iswc`,
  `external_ids` (e.g. MusicBrainz `mbid` from the corroboration step)
- Evidence collected (MusicBrainz match, Songview/ACE/CPRS lookups) with
  source + retrieval date, mirroring the pipeline's own `Provenance` shape
  even though this document itself is never ingested

## Quick Reference

| Need | Real call |
|---|---|
| Find orphans | `Governor().review_catalog(catalog).issues` filtered `code == "ORPHAN_RECORDING"` |
| Corroborate by ISRC | `MusicBrainzConnector(cfg).fetch(isrc="...")` |
| Corroborate by text | `MusicBrainzConnector(cfg).fetch(q="title artist", limit=5)` |
| MLC write path | none in this pipeline — Portal UI / bulk CSV / CWR, human-executed |

## Pitfalls

1. **`ORPHAN_RECORDING` is a warning, not a gate.** It never appears in
   `report.governance.errors`, so a catalog can pass governance and still
   have unmatched recordings — always check `report.governance.issues` for
   `WARN`-level `ORPHAN_RECORDING`, not just `.passed`.
2. **The entity string isn't the object.** `issue.entity` is a formatted
   label (`Recording<'Title'>`), not a reference — re-derive the orphan set
   from `catalog.recordings` directly if you need the actual `Recording`
   (its `isrc`, `artist`) to draft a claim.
3. **No auto-throttle on MusicBrainz.** Loop calls to `fetch()` yourself at
   roughly 1/sec; hammering it risks a 403 for lacking a considerate
   `MB_CONTACT` and pace, not because the pipeline protects you.
4. **The MLC connector cannot help here.** It's a stub gated on
   `MLC_API_KEY` (`AccessTier.MEMBER_API`) that yields nothing — don't write
   code that assumes it will fetch or file anything.
5. **Never treat a drafted claim as filed.** The deliverable is a document
   for a human to review and carry into the Portal/CWR process — no code
   path in this skill or the pipeline submits anything to the MLC.

## Verification

- [ ] Orphan set derived from `catalog.recordings` (object, not just the
      issue's label string)
- [ ] Each candidate corroborated against MusicBrainz (or noted as
      "no MusicBrainz match found")
- [ ] `templates/mlc-claim-draft.md` filled from real `Work`/`Recording`
      fields, with `None` identifiers marked as missing rather than guessed
- [ ] Draft handed to a human — nothing submitted, registered, or filed
