---
name: rights-research
description: "Look up composition ownership on web-only rights sources."
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [music-rights, ascap, bmi, songview, copyright-office, cprs, diligence]
    category: music-rights
    related_skills: [catalog-diligence, royalty-recovery, match-triage]
    requires_toolsets: [browser, web, file]
---

# Rights Research Skill

A reference for the manual, interactive lookups the `Publishing-music-company-`
pipeline deliberately does **not** automate: ASCAP ACE, the joint ASCAP+BMI
Songview database, BMI's own repertoire search, and the Copyright Office's
CPRS. These are `AccessTier.WEB_TOOL_ONLY` sources — no API, and in at least
one case (BMI) scraping is contractually prohibited — so this skill is a
lookup guide for the `browser`/`web` toolsets, not a connector. Findings feed
`catalog-diligence` memos and `royalty-recovery` claim drafts as diligence
prose; they are never ingested into the pipeline as `Work`/`Recording`
records (`Governor.may_persist(AccessTier.WEB_TOOL_ONLY)` is always `False`,
`governance.py`).

## When to Use

- Verifying a composition's registered writers/publishers, splits, or IPI
  before citing them in a diligence memo or an MLC claim draft
- Checking a work's registration date, claimant, or termination-right status
- Corroborating a catalog-diligence or royalty-recovery finding that the
  pipeline itself can't reach (no bulk feed, no API)

## Prerequisites

- `browser` toolset (`browser_navigate`) for the interactive, JS-driven
  search forms these portals use.
- `web` toolset (`web_search`) to find the current portal entry point when
  you don't already have it bookmarked — these sites' URLs and layouts move;
  don't hardcode one you haven't confirmed is live.
- No credentials or API keys — everything here is a public, unauthenticated
  web tool.

## Sources (verified access reality — `docs/02-data-sources-and-apis.md` in
the pipeline repo; do not re-derive these facts, they're already researched)

| Source | What it is | Access | Key limits |
|---|---|---|---|
| **Songview** | Joint ASCAP+BMI public repertory database (launched Dec 2020, 25M+ works; SESAC+GMR expansion announced Sept 2025, still phasing in) | Web only | BMI's terms explicitly prohibit copying/scraping/extraction; results cap at 1,000/query |
| **ASCAP ACE** | ASCAP's own weekly-updated repertory search | Web only | Per-search CSV export restricted to "evaluation purposes" — no commercial ingestion |
| **BMI Repertoire Search** | BMI's own catalog search (also surfaces via Songview) | Web only | Same scraping prohibition as Songview |
| **CPRS** (publicrecords.copyright.gov) | U.S. Copyright Office's modernized public records catalog (replaced the legacy system June 24, 2025) | Web only, Angular app | Internal endpoints are undocumented/unsupported — don't build on them; recent registrations (post the last bulk snapshot) only show up here |
| **Royalty Exchange listings** | Deal comps, Dollar Age, raw earnings spreadsheets | Web, registration required | No API/bulk feed; per-listing "theoretical IRR" is marketing — model off the raw spreadsheet, not the headline number |
| **SoundExchange ISRC Search** (isrc.soundexchange.com) | Authoritative US ISRC lookup (RIAA-designated since Jul 2020) | Public, keyless web tool | Master-side only; publisher earns $0 here — useful for ISRC corroboration, not ownership |

## What Each Source Is For

- **Composition ownership & splits** (writers, publishers, IPI, PRO
  affiliation, ISWC) → **Songview** first (joint, reconciled), **ACE** for
  ASCAP-specific detail, **BMI's repertoire search** for BMI-specific detail.
  A reconciliation checkmark means shares total 100% within ±0.06% — it is
  **not** proof of clean title; do chain-of-title diligence regardless.
- **Registration existence, dates, claimant, assignments, termination
  windows** → **CPRS**. It has no splits, no ISWCs, and no reliable
  work↔recording links — that's what Songview/the MLC bulk feed are for.
  CPRS is also the only place to catch a *recent* registration; the
  pipeline's bulk snapshot path (`data.copyright.gov`) is periodic, not live.
- **Deal comps / Dollar Age raw data** → **Royalty Exchange** listings (the
  downloadable earnings spreadsheet is the real diligence input).
- **Master-side ISRC corroboration** → **SoundExchange ISRC Search** (or the
  pipeline's live `MusicBrainz` connector, which is API-reachable and does
  not require manual lookup — prefer it when an ISRC-only check will do).

## Procedure

1. Identify what you actually need: ownership/splits (Songview/ACE/BMI),
   registration/chain-of-title (CPRS), deal comps (Royalty Exchange), or an
   ISRC (SoundExchange or, preferably, the `MusicBrainz` connector directly).
2. If you don't have a confirmed current URL for the portal, `web_search` for
   it rather than guessing — these portals have moved before (CPRS replaced
   the legacy Copyright Office catalog in June 2025).
3. Use `browser_navigate` to run the search interactively (title, ISWC,
   writer name, or IPI, depending on the portal's fields).
4. Record the finding as plain notes: what was searched, what came back
   (writers, publishers, IPI, ISWC, PRO affiliation, reconciliation status;
   or registration number/date/claimant/termination notice), the source, and
   the retrieval date — the same information a `Provenance` record would
   carry, but written as prose for a memo, not instantiated in the pipeline.
5. Hand the finding to whichever skill needs it: a valuation caveat or
   ownership confirmation goes into `catalog-diligence`'s memo; ownership
   evidence for an unmatched recording goes into `royalty-recovery`'s claim
   draft.

## Pitfalls

1. **Never bulk-scrape Songview, ACE, or BMI's repertoire search.** BMI's
   terms explicitly prohibit copying/scraping/extraction, and ACE's CSV
   export is evaluation-use only — one interactive lookup at a time, for a
   specific diligence question, is the only supported pattern.
2. **Don't feed a web-tool-only finding into the pipeline as a record.**
   `Governor.may_persist(AccessTier.WEB_TOOL_ONLY)` is always `False` — these
   findings are diligence prose, not `Work`/`Recording`/`Provenance` objects
   to construct and run through `Pipeline.ingest()`.
3. **A Songview reconciliation checkmark isn't clean title.** It means the
   *shares* sum to ~100%, not that ownership is undisputed — still check
   CPRS for competing claimants, assignments, and pending terminations.
4. **CPRS lags recent activity relative to nothing — it's the live source.**
   It's the pipeline's own bulk snapshot (`data.copyright.gov`) that lags;
   CPRS is where you catch what the last snapshot missed.
5. **SESAC/GMR coverage in Songview is still filling in** (announced Sept
   2025, phased rollout, 100%-owned works first) — treat non-ASCAP/BMI
   shares there as incomplete, not authoritative, for now.

## Verification

- [ ] Correct source picked for the question (ownership vs. registration vs.
      comps vs. ISRC — see "What Each Source Is For")
- [ ] Portal URL confirmed live via `web_search`, not assumed from memory
- [ ] Finding recorded as prose (source, query, result, retrieval date) —
      not constructed as a pipeline `Work`/`Recording`/`Provenance` object
- [ ] Chain-of-title checked independently of any reconciliation checkmark
- [ ] Finding routed to the skill that needs it (`catalog-diligence` or
      `royalty-recovery`)
