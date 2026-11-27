# Management connector (MCP)

A small MCP server inside the bridge folder lets the person who owns the assistant manage it from their own Claude —
no admin panel to build, no developer in the loop for day-to-day tuning.

## Transport and access

- MCP Streamable HTTP (JSON-RPC over POST, no SSE), protocol version negotiation, tools with JSON-Schema inputs.
- Works in claude.ai / Claude Desktop (custom connector) and Claude Code (`claude mcp add --transport http …` or a
  project `.mcp.json`).
- Access options:
  - pre-issued OAuth clients (no dynamic registration; discovery documents served by the same script, with two exact
    rewrite rules on the site root when the host's root already serves another app's `.well-known`);
  - a secret link `…/mcp.php?key=…` — "whoever added the connector by this link is admin", the simplest option for a
    team account where members cannot add connectors themselves.

## Tools by role

| Area | Tools | Role |
|---|---|---|
| Knowledge base / prompt | list, read (or one section), edit exact fragment, write, history, diff, restore | editor, admin |
| Conversations | summary for a period, list, full transcript, full chat history from the platform, export (json / md / csv, paginated) | reader+ (ids and texts unmasked for admin) |
| Operations | status, settings get / set / history / restore, logs, lead reset (queued, executed by cron) | admin |
| Files | list, read, write, history, restore (bridge folder only; PHP syntax check, JSON validation, versions) | admin |

## Guard rails

- Knowledge-base validation: UTF-8, size limits, required sections, refuses a large accidental cut without
  confirmation, refuses new payment details; an invalid file on disk is never sent to the model — the last valid
  version is used instead.
- Settings: only white-listed keys, clamped to the owner's bounds; the owner's kill switch always wins.
- Optimistic locking (`base_sha256`) so two editors never overwrite each other silently.
- Network-free sandbox; anything that needs the platform API with side effects (e.g. removing tags on reset) is queued
  and executed by the cron worker.

## A typical review loop

> "Analyse the assistant's conversations for the last 3 days, find the 5–10 most important problems and propose exact
> edits to the knowledge base: quote → new wording → why. Change nothing until I approve each edit."

Claude reads summaries and transcripts, proposes edits, the owner approves, Claude applies them with `kb_edit` and a
comment; the bridge uses the new version from the next message.
