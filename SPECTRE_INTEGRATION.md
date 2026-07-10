# Spectre Command Agent Integration

This fork of hermes-agent is wrapped as the **execution plane** of Spectre
Command Agent (`spectrebanking/CEO-BOSS-MAN-`, branch
`claude/spectre-command-agent-v1-qbfexq`). Full design:
`docs/hermes_integration.md` in that repo.

The contract, from Hermes's side:

- Spectre invokes Hermes **only** via `hermes -z "PROMPT" --toolsets <allowlist>
  --usage-file <path>` as a subprocess, with a **dedicated `HERMES_HOME`**
  (`<spectre>/var/hermes_home`) — never a user's `~/.hermes`.
- Because `-z` sets `HERMES_YOLO_MODE=1`/`HERMES_ACCEPT_HOOKS=1` and bare
  headless contexts fail open on dangerous commands, Spectre compensates
  upstream: the toolset allowlist is mandatory (`terminal`, `delegation`,
  `messaging`, `cron`, `skills` are structurally stripped by its adapter),
  `approvals.deny` globs are provisioned into the dedicated HERMES_HOME, and
  `HERMES_DISABLE_LAZY_INSTALLS=1` + `HERMES_WRITE_SAFE_ROOT` are set per run.
- Delegations whose purpose is a high-risk act (send, spend, publish, contact,
  delete) are never sent here — Spectre drafts and queues them for human
  approval on its side.
- Do not build integrations on `mcp_serve.py`'s `permissions_list_open` /
  `permissions_respond` — they are stubs in v0.18.1. The real approval hooks
  are `tools.approval.register_gateway_notify` and the gateway API
  `POST /v1/runs/{run_id}/approval`.
- Keep `delegation.subagent_auto_approve` false in any Spectre-managed config.

No Hermes source changes are required for the wrap; this file exists so
contributors to this fork know the constraints an external governor relies on.
