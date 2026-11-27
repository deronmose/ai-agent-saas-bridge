# Architecture

## Components

| Module | Role |
|---|---|
| `hook.php` | Signed HTTP entry for the funnel's actions (`offer_shown`, `payment_failed`, …). Validates a shared secret header, normalises the body (also recovers broken JSON produced by template variables), stores the event, answers fast. |
| webhook relay | A few lines added to the platform's **existing** webhook receiver: forwards order / payment events to the bridge with a 2–3 s timeout inside `try/catch`, behind a kill switch. The original consumer and its URL stay untouched. |
| `state` | One JSON file per lead + a global file (cursors, de-dupe ids, orphan events). Atomic write (`tmp` + `rename`) under `flock`. Files start with a PHP exit guard so they never render over HTTP. |
| `inbox` | Reads new lead messages (read-only mirror DB of the chat tool, or the platform's chat-history API), de-duplicates, groups a burst with a debounce window. |
| `brain` | Builds the model request: owner prompt (verbatim, cached 1 h), integration appendix, context block, transcript, task. Strict JSON output schema. Language detection for the reply language. |
| output guard | Pure function over the model's messages: length, lines, code, leaked instructions / secrets, foreign links, mixed UA/RU, unknown wallets / IBANs. One re-ask on a failure. |
| `sender` | Per-lead outbox: messages → payment button (subscribe the lead to a pre-built block) → custom fields → tags → hand-over block → manager comment. Each successful step is saved, a retry resumes where it stopped. |
| `tick.php` | Cron entry, several 15-second passes per minute under a lock: timers, inbox, model turns, outbox retries, admin requests. Also CLI / HTTP admin actions (reset a lead, re-queue unanswered messages). |
| `health.php` | Secret-protected JSON: config, secrets present, DB / API reachability, last tick, channel names matched against the chat mirror, knowledge base validity, budget. |
| `mcp.php` + `kb*.php` | Management connector (MCP server) for the sales lead's Claude — see [management-connector.md](management-connector.md). |

## Why this shape

- **Shared hosting only.** No long-running workers, so everything is driven by cron + short HTTP requests. A lease per
  lead prevents two passes from writing to the same lead.
- **No changes to the platform.** Everything the platform must do is expressed with its own visual blocks
  (pause, filter, video note, HTTP action, "subscribe to block" buttons). The bridge only uses the public API.
- **The platform decides *when*, the bridge decides *what*.** Timing and simple conditions are visible in the funnel
  editor where the sales team already works; conversation logic and safety stay in tested code.
- **Events over polling, polling as a fallback.** Webhooks are fast but can be batched or lost; the bridge also re-reads
  a small window of recent messages so nothing is skipped when rows arrive out of order.

## Data flow of one reply

```mermaid
sequenceDiagram
    participant L as Lead (messenger)
    participant P as Platform
    participant I as Inbox
    participant B as Brain
    participant LLM as Claude
    participant S as Sender
    L->>P: "how much is the yearly plan?"
    P-->>I: message row (mirror / API)
    I->>I: debounce 20 s, group burst
    I->>B: pending messages
    B->>LLM: cached prompt + context + transcript + task
    LLM-->>B: {messages, button, fields, tags, handoff}
    B->>B: output guard, button policy, empty-answer check
    B->>S: outbox
    S->>P: send-message, subscribe-to-button-block, tags, fields
    P-->>L: answer (+ payment button only if asked)
```

## Configuration layers

`config.json` (defaults, documented) < `config.local.php` (owner: secrets, channels, limits, kill switch)
< settings written by the admin role (white-listed keys, clamped to the owner's bounds at load time).
A corrupt settings file is ignored with one error line — it can never stop the cron.

## Testing approach

- Fake platform HTTP transport (records every call), fake model client (queue of answers or a responder function),
  fake clock (advance minutes / days), SQLite instead of the chat mirror.
- Scenario tests per requirement ("lead writes 10 messages in 50 s → one model call, one answer"), regression tests for
  every live incident, and scope tests that scan the connector's code for forbidden calls.
- The real endpoint is also exercised through `php-cgi` to catch SAPI / PATH_INFO problems.
