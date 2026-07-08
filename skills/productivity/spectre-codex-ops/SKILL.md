---
name: spectre-codex-ops
description: "Operate the Spectre Codex Notion workspace as a governed AI-first operating system (audit, queues, doctrine enforcement)."
version: 1.1.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [Notion, Operations, Governance, Executive-Assistant, Audit, Task-Queues]
    related_skills: [notion]
---

# Spectre Codex Operations

Run any Spectre Codex work through this doctrine before touching Notion.

**Core doctrine:** AI handles maximum execution. The human assistant handles only
real-world friction (calls, appointments, human-required account steps, vendor
coordination, document collection, verification support, status updates). Spectre
governs final approvals (legal, financial, government, banking, strategic,
reputation-sensitive).

## System of record

- Command Center: `Spectre Master Enterprise System — Command Center` (single source of truth).
- Control layer: `Vol 27 — Spectre Codex Agent Operating System` with six databases:
  Agent Roster, Agent Build Queue, Agent Run Log, Recursive Learning Log, Risk
  Register, Change Log.
- Assistant doctrine: `Vol 16 — Executive Assistant Operations System`.
- Prompts: `Agent Prompt Packet — Spectre Codex Execution` (includes the ASSISTANT
  WORK ORDER prompt for packaging assistant handoffs).

## Operating cycle (every run)

1. Read the mission; search before creating — never build a duplicate operating system.
2. Review the relevant Codex pages/databases; update existing records where possible.
3. Every gap becomes a Build Queue task with a lane in the Owner field:
   `AI (Claude Agents)` / `Human Assistant` / `Spectre` (Status `Needs Spectre`).
4. Assistant tasks must be handed off script-ready: script or talking points, facts to
   confirm, evidence to capture, escalation trigger, deadline.
5. Every risk goes to the Risk Register; every change to the Change Log.
6. Close a task only with evidence attached — closing the row is part of the task.
7. Log the run (Run Log) and at least one Recursive Learning entry; no run closes
   without one.
8. Report in SPECTRE WAR ROOM UPDATE format: Status / Completed / In progress /
   Blocked / Critical risks / Weak link / Decisions needed / Next 3 moves /
   Noise to cut / Final command.

## Hard boundaries

- No live secrets, passwords, SSNs, recovery codes, bank details, or sensitive identity
  data in Notion — password manager / restricted vault only; last-four references at most.
- The assistant never drafts from scratch, decides priorities, signs, moves money, or
  submits legal/government documents; it executes AI-generated queue rows and logs
  outcomes.
- No legal/tax/banking/compliance conclusions as final without evidence and the correct
  professional's review.
- Never invent facts, filings, statuses, dates, or ownership.

## Reference pack

The versioned doctrine, audit report, 100-task backlog, and 72-hour sprint live in the
`spectrebanking/ASSISTANT-Duke-Task` repo (`docs/` and `prompts/`).
