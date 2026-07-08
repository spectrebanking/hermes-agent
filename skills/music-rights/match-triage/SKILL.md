---
name: match-triage
description: "Triage the match-review queue and emit feedback verdicts."
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos]
metadata:
  hermes:
    tags: [music-rights, matching, review-queue, learning-loop, musicbrainz]
    category: music-rights
    related_skills: [catalog-diligence, royalty-recovery, rights-research]
    requires_toolsets: [terminal, file]
---

# Match Triage Skill

Works the sibling `Publishing-music-company-` pipeline's human-review match
queue — `Matcher` results too fuzzy to auto-accept but too plausible to
reject — gathers corroborating evidence, and emits `MatchFeedback` JSON for a
human to confirm before it ever touches the pipeline's learning loop. Hermes
proposes; a human's verdict is the only thing that becomes ground truth.

## When to Use

- A `catalog-diligence` or ingest run reported `matches.review > 0`
- "Work through the match queue" / "which matches need a human look?"
- Recurring triage of a growing catalog's incoming recordings

## Prerequisites

- The `Publishing-music-company-` repo on disk; run with `PYTHONPATH=src`
  from its root (stdlib only).
- `Work` and `Recording` lists already assembled (see `catalog-diligence` for
  how to build a `CatalogAsset` from statements) — or a `RunReport` from a
  prior `Pipeline.run()`.
- Optional `MB_CONTACT` env var for MusicBrainz corroboration lookups.

## Getting the Queue (real code)

`Matcher.match(works, recordings)` (`matching.py`) blocks candidates by
`title_key`, scores each pair, and returns every non-`"reject"` result —
`"reject"`-scored pairs (below `review_threshold`, default `0.60`) are
**silently dropped** and never appear in the returned list or in
`RunReport.matches`. If you need to sanity-check why a known-correct pair
scored low, call `Matcher().score(work, rec)` directly instead of `match()`.

```python
from pipeline import Matcher
results = Matcher().match(catalog.works, catalog.recordings)
queue = [m for m in results if m.decision == "review"]
```

Or, if you already have a `RunReport` from `catalog-diligence`:
`queue = [m for m in report.matches if m.decision == "review"]`.

Default thresholds (`MatchModel`, `matching.py`): `accept_threshold=0.80`,
`review_threshold=0.60`, weights `w_title=0.55`, `w_artist_writer=0.30`,
`w_duration=0.15` — a score in `[0.60, 0.80)` is the queue.

## Gathering Corroborating Evidence

For each `MatchResult` in the queue, look up the recording (and, if useful,
search by the work's title/writer) against MusicBrainz:

```python
from pipeline.connectors.base import ConnectorConfig
from pipeline.connectors.musicbrainz import MusicBrainzConnector

mb = MusicBrainzConnector(ConnectorConfig(secrets={"MB_CONTACT": "ops@yourdomain.com"}))
hits = list(mb.fetch(isrc=m.recording.isrc)) if m.recording.isrc else \
       list(mb.fetch(q=f"{m.work.title} {m.recording.artist}", limit=5))
```

`fetch()`'s only two query shapes are `isrc=` and `q=` (+ optional `limit=`,
default 25) — there is no batch or fuzzy-match parameter beyond that
(`connectors/musicbrainz.py`). Pace calls yourself at roughly 1/sec; nothing
in the pipeline auto-throttles despite the connector declaring
`rate_limit_qps` — that field is contract, not enforcement. Use `web_search`
for anything MusicBrainz doesn't resolve (an obscure writer credit, a cover
vs. original question).

## Emitting `MatchFeedback`

`MatchFeedback` (`pipeline/learning.py`) is:

```python
@dataclass
class MatchFeedback:
    score: float
    features: dict[str, float]   # {"title":.., "artist_writer":.., "duration":..}
    accepted_by_model: bool
    confirmed_by_human: bool     # ground truth — never set this yourself
```

`MatchResult.reasons` (`matching.py`) holds the component scores as strings —
but note the real format is `"title~0.95"`, `"artist~writer~0.30"` (the
label itself contains a tilde, from `f"artist~writer~{aw:.2f}"`), and
`"duration~0.50"` — not `"artist_writer~..."` and not a dict. Split on the
*last* `~` and turn the remaining tildes in the label into underscores so the
key lands on `artist_writer`, matching what `update_matching()` actually
looks up:

```python
import json

def to_feedback(m, confirmed_by_human: bool) -> dict:
    features = {}
    for reason in m.reasons:
        if "~" not in reason:
            continue  # e.g. "exact ISWC match" / "ISRC already linked to work" — auto-decision
        label, _, val = reason.rpartition("~")
        try:
            features[label.replace("~", "_")] = float(val)
        except ValueError:
            continue
    return {
        "score": m.score,
        "features": features,
        "accepted_by_model": m.decision == "auto",   # False for every review-queue item, by definition
        "confirmed_by_human": confirmed_by_human,
    }

verdicts = [to_feedback(m, confirmed_by_human=None) for m in queue]  # human fills in confirmed_by_human
print(json.dumps(verdicts, indent=2))
```

Emit this JSON with **your proposed** `confirmed_by_human` left as a
placeholder (or a clearly-labeled recommendation, e.g. `"confirmed_by_human":
null, "hermes_recommendation": true, "reasons": [...]`) — never fill in
`confirmed_by_human` yourself and call it done. That field is the human's
verdict by contract; Hermes's job stops at a well-evidenced recommendation.

Applying the feedback (`LearningLoop.run_cycle(matches=[...])`,
`pipeline/learning.py`) is a separate, human-gated step — this skill does
not call it.

## Quick Reference

| Need | Real call |
|---|---|
| Get the queue | `Matcher().match(works, recordings)` filtered `decision == "review"` |
| Re-score one pair | `Matcher().score(work, recording)` |
| Corroborate by ISRC | `MusicBrainzConnector(cfg).fetch(isrc="...")` |
| Corroborate by text | `MusicBrainzConnector(cfg).fetch(q="...", limit=5)` |
| Feedback shape | `MatchFeedback(score, features, accepted_by_model, confirmed_by_human)` |
| Apply feedback (human-run, not this skill) | `LearningLoop(ModelState()).run_cycle(matches=[...])` |

## Pitfalls

1. **Rejected pairs are invisible by default.** `Matcher.match()` drops
   everything below `review_threshold` before you ever see it — don't
   assume an empty queue means every recording is matched; check `reject`-
   tier pairs explicitly with `.score()` if you suspect one was missed.
2. **`features` isn't handed to you as a dict.** You must parse
   `MatchResult.reasons` strings to rebuild it in the shape
   `update_matching()` expects (`title`, `artist_writer`, `duration` keys) —
   don't invent different key names.
3. **`accepted_by_model` is always `False` for this queue.** By construction,
   anything in the `review` queue was *not* auto-accepted — set it from
   `m.decision == "auto"` rather than hardcoding, so the same helper still
   works if you ever spot-check `auto` decisions too.
4. **Never fabricate `confirmed_by_human`.** It's the one field in this
   whole skill that must come from an actual person's review — a script
   that fills it with the model's own guess corrupts the learning loop's
   ground truth.
5. **No auto-throttle on MusicBrainz.** Same note as `royalty-recovery` —
   pace yourself, don't loop `fetch()` in a tight loop over a large queue.

## Verification

- [ ] Queue derived from `decision == "review"` only (not `auto`, not silently-dropped `reject`)
- [ ] Every queued match has at least one corroboration attempt (MusicBrainz
      hit, or explicitly noted as "no MusicBrainz match found")
- [ ] `features` dict populated from real `reasons` strings, not invented
- [ ] `confirmed_by_human` left for the human — Hermes's recommendation is
      labeled separately, not written into that field
- [ ] `LearningLoop.run_cycle()` is not called by this skill
