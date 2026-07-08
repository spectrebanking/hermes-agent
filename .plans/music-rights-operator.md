# Music-Rights Operator: Skill Pack + Pipeline Plugin for Hermes Agent

## Motivation

A music-rights acquisition & publishing operation is a data business wearing a
music costume: the money comes from (1) valuing catalogs more accurately than
the market and (2) collecting every royalty a catalog is owed — unmatched
("black-box") mechanical royalties leak by default unless someone continuously
matches works to recordings and files claims. Both jobs are recurring,
tool-driven, judgment-assisted loops. That is exactly the shape of work Hermes
already does well: scheduled automations, subagent delegation, cross-session
memory, skill self-improvement, and gateway delivery to Telegram/Slack.

The pipeline itself lives in a separate repo
(`spectrebanking/Publishing-music-company-`, branch
`claude/music-rights-data-pipeline-3aryt1`): a zero-dependency Python package
with connectors (MusicBrainz live; Spotify/YouTube/MLC/Copyright Office wired
behind credentials), identifier normalization (ISWC/ISRC/IPI), work↔recording
matching with a human-review queue, a five-control governance layer, a
valuation engine (NPS multiple / DCF / Dollar Age), and a versioned
recursive-learning loop (`LearningLoop.run_cycle()`).

Hermes is the *operator* of that machine, not the machine. Per the Footprint
Ladder in AGENTS.md, this lands as **CLI + skills, with one thin service-gated
plugin** — zero new core tools, zero mutation of past context, nothing added to
the per-call tool schema beyond one gated toolset.

## What It Enables

```
┌─────────────────────────────┐          ┌──────────────────────────────────┐
│ Hermes Agent                │          │ music-rights pipeline (sibling   │
│                             │          │ repo, installed as a package)    │
│  cron: nightly run ─────────┼── RPC ──►│  ingest → match → govern → value │
│  skill: catalog-diligence   │  (CLI /  │        │                         │
│  skill: royalty-recovery    │  python) │        ▼                         │
│  skill: deal-alerts         │◄─ JSON ──│  RunReport + review queue        │
│  memory: sellers, comps,    │          │  ModelState vN (learning loop)   │
│          source reliability │          └──────────────────────────────────┘
│  gateway: Telegram/Slack ◄──┼── "3 matches need review; catalog X models
└─────────────────────────────┘    at $127k vs $250k ask; 2 works unclaimed"
```

Concretely, an operator (human owner + Hermes) gets:

1. **Nightly pipeline runs** via the built-in cron scheduler: ingest new
   statements/enrichment, re-run matching and governance, deliver a delta
   report to the owner's platform of choice.
2. **Match-queue triage**: the pipeline quarantines fuzzy work↔recording
   matches into a `review` band; Hermes walks the queue, gathers evidence
   (MusicBrainz/ISRC lookups, web search), proposes confirm/reject with
   reasons, and the human's verdicts feed `MatchFeedback` back into the
   learning loop — the loop that makes next month's queue smaller.
3. **Black-box royalty recovery**: for owned works with unmatched recordings,
   Hermes drafts MLC claim submissions and tracks them across sessions.
4. **Deal diligence on demand**: "value this catalog" → subagent runs the
   valuation engine over the seller's statements, checks split integrity,
   drafts a diligence memo with the low/base/high range and red flags.
5. **A deepening operation memory**: seller quirks, source reliability,
   comparable-sale multiples observed, claim outcomes — Hermes's agent-curated
   memory is the institutional knowledge layer the learning loop can't hold.

## Design

### Footprint (the whole point)

| Piece | Ladder rung | Core surface added |
|---|---|---|
| `skills/music-rights/` skill pack | CLI command + skill | none |
| `plugins/music_rights/` (optional) | service-gated plugin | one toolset, gated by `check_fn` (pipeline package importable + config present); tools stay listed in `hermes tools`, dispatch blocked until configured |
| Scheduled runs | existing cron scheduler | none |
| Notifications | existing gateway delivery | none |

No new model tools in the core schema. No system-prompt changes. Prompt caching
is untouched: skills load on demand, the plugin toolset is stable across a
conversation.

### Skill pack layout (agentskills.io format, mirrors `skills/research/`)

```
skills/music-rights/
├── DESCRIPTION.md                 # category description
├── catalog-diligence/SKILL.md     # value a catalog from statements; memo template
├── royalty-recovery/SKILL.md      # find unmatched works; draft MLC claims
├── match-triage/SKILL.md          # work the review queue; emit MatchFeedback JSON
└── rights-research/SKILL.md       # source-by-source lookup guide (Songview, ACE,
                                   #   CPRS, MLC public search) — web tools, not APIs
```

Each SKILL.md carries the standard frontmatter (`requires_toolsets: [terminal,
files]`) and teaches the agent to drive the pipeline via its CLI/RPC — the
"write a Python script that calls tools, collapse the pipeline into one turn"
pattern the README already advertises.

### Plugin (only if/when tool-shaped access earns its keep)

`plugins/music_rights/` follows the `plugins/spotify/` standalone pattern:
`plugin.yaml`, `tools.py` with 3 tools (`rights_pipeline_run`,
`rights_match_queue`, `rights_value_catalog`), each handler gated by
`_check_pipeline_available()`. Skills-first is the default; the plugin exists
for tight loops where shelling out per call is wasteful.

### The two learning loops, kept distinct

- The **pipeline's** loop (in the sibling repo) tunes *parameters* — match
  weights, valuation multiples, governance thresholds — with versioned,
  auditable `ModelState`.
- **Hermes's** loop tunes *procedure* — skills self-improve during use, memory
  accumulates deal context, and repeated diligence tasks crystallize into new
  skills autonomously.

Hermes never mutates pipeline model state directly; it submits feedback records
(`MatchFeedback`, `ValuationFeedback`, `GovernanceFeedback`) through the
pipeline's API so every model change stays inside the pipeline's audit trail.

### Safety rails

- Human decision points are contractual: skills draft claims/memos/offers; the
  owner sends them. No skill files a claim or commits money autonomously.
- Governance gates in the pipeline (access-tier licence enforcement, split
  integrity, provenance) apply to everything Hermes ingests on its behalf.
- All learned-state changes are versioned; a bad cycle is a one-line rollback.

## Non-Goals

- No music-rights code in the Hermes core; the pipeline stays a separate
  installable package.
- No new always-on model tools; the plugin toolset is service-gated.
- No scraping of web-tool-only sources (ASCAP ACE, Songview) into persistent
  storage — those are interactive-diligence surfaces, enforced by the
  pipeline's governance tier and respected by the skills.

## Rollout

1. Skill pack (`skills/music-rights/`) with the four skills above — pure docs,
   zero code risk, immediately useful with the pipeline repo checked out.
2. Cron job templates (nightly run + weekly learning-cycle summary) in the
   skill docs, using the existing scheduler UX.
3. Plugin, only after the skills prove which calls are hot enough to warrant
   tool-shaped access.
