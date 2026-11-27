# AI Sales Agent ⇄ SaaS Platform Bridge

A case study and a reusable method: how to connect an LLM agent (Claude) to a third-party SaaS messaging / CRM platform
**without access to the platform's code** — only with ordinary shared hosting, the platform's public REST API, its
outgoing webhooks and its visual automation editor.

The agent follows up leads who looked at an offer but did not pay, holds a real conversation in their messenger
(Telegram, WhatsApp, …), handles objections, sends a payment button when the lead asks for it, and hands the dialog to a
human manager when needed. It runs 24/7, costs about one cent per reply, and is managed day to day by a non-technical
sales lead through their own Claude.

> The client and the platform are intentionally not named. Identifiers, domains, prices and prompts are omitted.
> Everything here describes the method and the engineering, not the client's business.

---

## The problem

A sales funnel showed paid offers in a messenger bot. Most leads opened the offer and left. The only follow-up was one
templated reminder. The business wanted an assistant that:

- writes to the lead a few minutes after they did not pay, in the lead's language, like a person from the team;
- reacts to what really happened: *did not click pay*, *clicked but did not pay*, *payment failed*, *paid* (then stops);
- answers questions and objections using the sales playbook — and never invents prices, discounts or promises;
- never spams (one answer to a burst of messages, quiet when the lead is silent long enough, daily caps);
- hands over to a manager with a short summary when a human is needed;
- can be tuned by the sales team without a developer.

Constraints: no access to the platform's backend, no Docker / containers, only FTP-deployed PHP on shared hosting,
a fixed model budget per day, and the owner's system prompt must be used **verbatim**.

## What kind of AI system is this

- **Not RAG.** No embeddings or vector database: the whole curated sales playbook is in the system prompt on every call,
  made cheap by prompt caching (cache-augmented generation). The model always sees every rule, price and objection script.
- **An agent in the workflow sense, not an autonomous tool loop.** The model returns structured JSON (messages, button,
  CRM fields, tags, hand-over); deterministic code validates it and executes it through the platform API.
- **Tool use via MCP on the management side.** The owner's own Claude manages the assistant through MCP tools.

Full breakdown with the stack by layer: [docs/technology.md](docs/technology.md)

## The idea in one picture

```mermaid
flowchart LR
    subgraph SaaS platform
        T[Visual automation<br/>funnel] -- "HTTP action:<br/>lead + event" --> H
        W[Outgoing webhooks<br/>ORDER / SALE / messages] --> R
        API[(Public REST API<br/>people, chats, tags,<br/>send message, subscribe to block)]
    end
    subgraph Shared hosting - our bridge
        H[hook.php<br/>signed entry] --> S[(State store<br/>per lead)]
        R[webhook relay<br/>existing endpoint, +forward] --> S
        C[cron tick<br/>every minute] --> S
        C --> B[brain<br/>context + model call]
        B --> G[output guard]
        G --> SND[sender<br/>outbox, retries]
        SND --> API
        M[mcp.php<br/>management connector] --> S
    end
    B <--> LLM[(Claude API)]
    Mgr[Sales lead's Claude] -- MCP --> M
```

The platform does what it is good at — **when** something happens (offer shown, 15-minute pause, "paid?" filter,
video note from a manager). The bridge does **what to say** — the conversation, the statuses, the safety rules.

## How it works

1. **Trigger from the funnel.** The platform's visual editor already supports "send HTTP request" actions. A block after
   the offer pauses 15 minutes, checks a "paid" condition, sends a short video note from a real manager, and then POSTs
   `{event, person, account, lang, source}` with a shared secret header to the bridge.
2. **State per lead.** The bridge keeps a small JSON state per lead (status, plan, language, touches, history, timers),
   written atomically on disk. No database is required.
3. **Statuses from events, not guesses.** Order / payment events come from the platform's outgoing webhook. That webhook
   was already used by another internal tool, so instead of changing its URL the existing receiver got a few lines that
   forward the relevant events to the bridge — fire-and-forget, with a short timeout, so the original consumer is never
   affected.
4. **Incoming messages.** Lead replies are read from the platform (webhook mirror + chat history API). A debounce window
   collects a burst of messages into one answer.
5. **The brain.** Each model call gets: the owner's prompt (verbatim, cached), an integration appendix (our rules),
   structured context (status, plan, language, saved fields, transcript) and a task (first touch, silence nudge, reply…).
   The model answers in a strict JSON schema: messages, optional button, fields to save, tags, hand-off flag.
6. **Output guard.** Every message is checked before sending: length, line count, code, leaked internals or secrets,
   foreign links, mixed languages, payment details that are not whitelisted. A failed draft gets one re-ask; a second
   failure sends nothing and is counted.
7. **Sender.** An outbox per lead delivers messages, buttons (by subscribing the lead to a pre-built platform block),
   tags, custom fields and a manager comment — step by step, resumable after a failure, never duplicated.
8. **Cron.** A minute cron runs several short passes: due touches, silence nudges, date reminders ("I'll pay on Friday"),
   outbox retries, admin requests.

Details: [docs/architecture.md](docs/architecture.md) · [docs/lead-lifecycle.md](docs/lead-lifecycle.md)

## Safety and cost

- Secrets live only in one server-side config file; everything else is safe to put in an archive.
- Channel allow-list in the API client itself (fail-closed), kill switch, daily model budget, per-lead caps,
  a global pause on model-API errors so a billing problem never turns into hundreds of failed handovers.
- Prompt-injection policy in the appendix plus code-level guards (the model cannot be talked into code, poems,
  revealing its instructions or changing the wallet / account it sends).
- The payment button is never attached to messages the agent starts itself; in replies only when the lead asks.
- Model cost with prompt caching: ≈ $0.01 per reply, ≈ $0.15 per cache rewrite.

Details: [docs/security.md](docs/security.md)

## Handing it over: a management connector

The sales lead runs the assistant through **their own Claude** (claude.ai, Desktop or Claude Code) via an MCP server
that lives inside the bridge folder:

- edit the knowledge base / prompt with versions, diff and one-click rollback, with validation that can't break the bot;
- read full conversations and the full chat history from the platform, export them to a file, ask Claude for
  "the 5–10 most important fixes" and approve them one by one;
- switch the assistant on/off, choose channels, set budget and limits within the owner's bounds, read logs,
  reset a test lead;
- read and edit files of the bridge folder with automatic versions and a PHP syntax check.

The connector runs in a hard sandbox (PHP `open_basedir` = the folder, no network except read-only GETs to the platform
API). Access is a pre-issued OAuth client or a rotatable secret link.

Details: [docs/management-connector.md](docs/management-connector.md)

## Porting the method to another platform or chatbot

The pattern needs only four things from any SaaS: an outgoing trigger (HTTP action or webhook), a way to read messages,
a way to send messages, and stable person / conversation ids. See [docs/porting-guide.md](docs/porting-guide.md) for a
checklist and the decisions to make for CRMs, helpdesks, e-commerce platforms, WhatsApp / Telegram bot builders and
custom web chats.

## Results

- Live in production in about one week of iterations; dozens of real conversations per day across Telegram and WhatsApp.
- A broadcast of ~130 remarketing contacts was processed in about 10 minutes for about $2.
- 270 automated tests (fake platform API, fake model, fake clock), every change shipped as a small patch with backup,
  maintenance switch during upload and an independent review.
- Ownership transferred to the sales lead: they tune the prompt and settings themselves; the developer is needed only
  for new logic.

More in [docs/lessons-learned.md](docs/lessons-learned.md).

## Stack

PHP 8.1+ (no framework), official Anthropic PHP SDK, JSON-on-disk state with file locks, cron, the platform's REST API
and webhooks, MCP (Streamable HTTP, JSON-RPC) with OAuth 2.1 + PKCE, Claude Sonnet as the conversational model.
Techniques: long-context prompting with prompt caching (CAG, not RAG), structured output, context engineering, code-level
guardrails, human-in-the-loop hand-over, scenario-based evaluation. See [docs/technology.md](docs/technology.md).

## Author

Andrew Moseiko — AI automation & integration engineer. Portfolio: https://deronmose.github.io/
