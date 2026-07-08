# Catalog Diligence Memo — {{ catalog_name }}

**Prepared by:** Hermes (draft — human review required before any offer is made)
**Date:** {{ date }}
**Seller / source of statements:** {{ seller }}

## Summary

| | |
|---|---|
| Asking price | {{ asking_price or "not provided" }} |
| Model valuation (low / base / high) | {{ low }} / {{ base }} / {{ high }} |
| Implied multiple (base / NPS LTM) | {{ implied_multiple }}x |
| NPS (trailing 12 months) | {{ nps_ltm }} |
| Dollar Age | {{ dollar_age_years }} years |
| Governance quality score | {{ quality_score }} ({{ "PASSED" if passed else "BLOCKED" }}) |
| Match queue | {{ matches_auto }} auto / {{ matches_review }} need review / {{ matches_total }} total |
| Signal vs. ask | {{ "undervalued (buy signal)" if base > asking_price else "rich vs. model" }} |

## Method & Assumptions

Valued with `Publishing-music-company-`'s `Valuator` (NPS-multiple + DCF,
averaged; Dollar Age adjusts the multiple). Inputs used:

- Base multiple: {{ base_multiple }}x
- Discount rate: {{ discount_rate }}
- Annual decay: {{ annual_decay }}
- Horizon: {{ horizon_years }} years
- (defaults unless a recalibrated `ModelState` was cited: {{ model_state_version or "n/a" }})

## Governance Flags

{{ list of Issue(code, severity, entity, message) from report.governance.issues,
   grouped by severity — call out ORPHAN_RECORDING and SPLIT_IMBALANCE explicitly }}

## Royalty Recovery Notes

{{ any ORPHAN_RECORDING flags — cross-reference the royalty-recovery skill;
   note whether an MLC claim draft has already been prepared for these }}

## Match Queue

{{ count and highlights of decision == "review" matches; note whether
   match-triage has already been run on this catalog }}

## Rights-Research Corroboration

{{ any manual Songview / ACE / CPRS lookups performed and what they confirmed
   or contradicted — these are diligence input only, never pipeline-ingested }}

## Recommendation

{{ Hermes's draft take: e.g. "model supports the ask" / "model is $X below
   ask — negotiate or pass" / "governance blocked — cannot value until X is
   fixed". This is a draft for the human's decision, not an offer. }}
