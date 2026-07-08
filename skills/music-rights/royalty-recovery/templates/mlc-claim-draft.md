# MLC Claim Draft — {{ recording_title }}

**Status:** DRAFT ONLY — not filed. A human must carry this into the MLC
Portal UI, a bulk CSV upload, or a CWR submission; this pipeline has no
write path to the MLC.

**Prepared by:** Hermes
**Date:** {{ date }}
**Source catalog:** {{ catalog_name }}

## Why this recording is flagged

`ORPHAN_RECORDING` (`governance.py`): this recording's `work_iswc`
({{ work_iswc or "none on file" }}) does not match any `Work.iswc` already
registered in this catalog — a signal of a potential unmatched ("black-box")
mechanical royalty.

## Recording (unmatched)

| Field | Value |
|---|---|
| Title | {{ recording.title }} |
| Artist | {{ recording.artist }} |
| ISRC | {{ recording.isrc or "unknown" }} |
| Linked work ISWC (as claimed by the recording) | {{ recording.work_iswc or "none" }} |
| MusicBrainz MBID (if corroborated) | {{ recording.external_ids.mbid or "not found" }} |

## Composition believed to be owed the royalty

| Field | Value |
|---|---|
| Title | {{ work.title }} |
| ISWC | {{ work.iswc or "UNREGISTERED — needs CWR before it can be claimed" }} |
| Writers | {{ for each OwnershipShare in work.writers: party.name, party.ipi, share_pct, territory }} |
| Publishers | {{ for each OwnershipShare in work.publishers: party.name, party.ipi, share_pct, territory }} |

## Evidence Collected

| Source | What it showed | Retrieved |
|---|---|---|
| MusicBrainz | {{ match found / no match — title, artist, isrc, mbid }} | {{ date }} |
| Songview / ACE (see `rights-research` skill) | {{ reconciled shares? IPI/ISWC shown? }} | {{ date }} |
| CPRS (publicrecords.copyright.gov) | {{ registration found? claimant? date? }} | {{ date }} |

## Recommended Next Step (human-executed)

{{ e.g. "Register the work via CWR (no ISWC yet) then file the claim through
   the MLC Portal" / "Work is already registered — file a claim linking ISRC
   {{ recording.isrc }} via the Portal UI" }}
