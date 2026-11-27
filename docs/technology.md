# What kind of AI system this is

## In one sentence

A **stateful, event-driven conversational agent**: deterministic code (a state machine) decides *when* to act and
*what is allowed*, a large language model decides *what to say*, and every model output passes through code-level
guards before it reaches a customer.

## Is it RAG?

**No — by design.** It is closer to **cache-augmented generation (CAG)**, also called *long-context / prompt stuffing
with prompt caching*.

| | RAG (retrieval-augmented generation) | This system |
|---|---|---|
| Knowledge source | many documents, chunked and embedded | one curated sales playbook (~100 KB) owned by the business |
| How the model gets it | vector search returns top-k chunks per question | the whole playbook is in the system prompt on every call |
| Infrastructure | embeddings model, vector DB, chunking, re-ranking | none — the provider's prompt cache keeps the long prefix warm (1 h TTL) |
| Failure mode | wrong or missing chunk → confident wrong answer | the model always sees every rule, price and objection script |
| Cost per call | small prompt, extra retrieval infra | ~$0.01 with cache hits, ~$0.15 to rewrite the cache |
| Editing | re-index after changes | edit one file; live from the next message |

Why not RAG here: the knowledge is small, tightly interlinked (pricing ↔ objections ↔ hand-over rules) and must be
followed *completely* — a sales assistant that sees only 3 retrieved chunks can contradict the rule in the 4th.
Prompt caching makes "send everything every time" cheap.

**When RAG would be the right call** (and how the bridge would change): a large catalogue, hundreds of help articles or
per-customer documents. Then a retrieval step is added in the `brain` module before the model call (embeddings +
vector store, or the platform's own search API); everything else stays the same.

## Is it an "AI agent"?

It is an **agent in the workflow sense, not an autonomous tool-calling loop**:

- The model does not call tools on its own. It returns **structured output** (JSON schema): messages, an optional
  payment button, fields to save in the CRM, tags, hand-over / end decisions.
- Deterministic code executes those decisions through the platform API, after validation (button policy, output guard,
  budget, caps, channel allow-list).
- This "LLM as decision engine + code as executor" pattern is more predictable and auditable than giving the model raw
  API tools in a customer-facing channel.

A separate place where the model *does* use tools is the **management side**: the owner's own Claude calls the bridge's
MCP tools (read conversations, edit the knowledge base, change settings) — classic tool use via the Model Context
Protocol.

## Techniques used

| Technique | Where |
|---|---|
| Long-context prompting + prompt caching (CAG) | owner's playbook verbatim + integration appendix, 1 h cache |
| Structured output (JSON schema) | every model turn; parsed and validated in code |
| Adaptive reasoning ("effort" setting) | medium effort: enough for objections, cheap for small talk |
| Context engineering | status, plan, language, saved fields, local time, transcript, task per turn type |
| Guardrails in code | output guard, button policy, empty-answer re-ask, payment-detail allow-list, mixed-language check |
| Prompt-injection defence | appendix rules + guards + untrusted-data labelling for transcripts |
| Human-in-the-loop | hand-over with a summary; the owner approves prompt edits proposed by Claude |
| Evaluation by scenarios | fake model + fake API + fake clock; regression test per live incident |
| MCP (Model Context Protocol) | management connector: knowledge base, conversations, settings, logs, files |

## Stack by layer

| Layer | Technology |
|---|---|
| Conversational model | Claude (Sonnet class) via the official Anthropic PHP SDK; structured output; prompt caching; server-side fallback on refusal |
| Orchestration | PHP 8.1+ without a framework; cron-driven passes; per-lead leases and file locks |
| State | JSON files per lead with atomic writes; no database required |
| Integration (inbound) | funnel HTTP actions with a shared-secret header; relay inside the platform's existing webhook receiver |
| Integration (outbound) | platform REST API: send message, subscribe lead to a pre-built block (buttons, media), tags, custom fields, comments, chat history |
| Data reads | read-only SQL mirror of the chat tool + REST chat history |
| Management | MCP server (Streamable HTTP, JSON-RPC), OAuth 2.1 with PKCE or a rotatable secret link, roles, PHP `open_basedir` sandbox |
| Ops | FTP deploy with backup + maintenance switch, health endpoint, structured log lines, budget and kill switch |
| Testing | 270 PHP tests: fake HTTP transport, fake model, fake clock, SQLite, `php-cgi` runs of the real endpoints |
