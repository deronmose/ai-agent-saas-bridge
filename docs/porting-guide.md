# Porting guide: an AI agent for (almost) any SaaS or chatbot

The bridge is platform-agnostic by design. To connect the same kind of agent to another CRM, helpdesk, e-commerce
platform, bot builder or web chat, answer these questions.

## 1. The four capabilities you need

| Capability | Typical options |
|---|---|
| **Trigger** — tell the bridge "start / something happened" | HTTP action in an automation builder, outgoing webhook, Zapier/Make/n8n step, a script tag on a page |
| **Read** — get the lead's messages | webhook per message, conversation API, a read-only mirror / export, IMAP for e-mail |
| **Write** — answer the lead | send-message API, "add note / reply" API, bot-builder "subscribe to block" endpoint, messenger API directly |
| **Identity** — stable ids | person / contact id + conversation / account id + channel id |

If one is missing, there is usually a workaround: polling instead of webhooks, a pre-built block with a button instead of
sending buttons via API, a hidden field / tag instead of a custom status.

## 2. Decide who owns what

- Timing and simple conditions (pauses, "paid?", business hours, video note) → the platform's own automation, visible to
  the team.
- Conversation, statuses, safety, cost → the bridge, in tested code.
- Prices, product facts, tone → the owner's prompt / knowledge base, editable through the connector.

## 3. Map statuses to facts

List the business states (e.g. *viewed offer*, *opened checkout*, *payment failed*, *paid*, *booked a call*) and for each
one write which event or flag proves it. Never let the model guess a status.

## 4. Channels and their rules

- Telegram: free-form messages, buttons, video notes.
- WhatsApp: free-form only inside the 24-hour window after the user's last message; templates outside it; no video
  notes (send a normal video).
- Instagram / Facebook: 24-hour window as well, limited buttons.
- E-mail / web chat: no window, but deliverability and threading matter.

Keep a channel allow-list in the API client and start with one test bot.

## 5. Safety checklist

- [ ] Secrets in one server-side file, never in the repo or archive
- [ ] Kill switch, daily budget, per-lead caps, global pause on API errors
- [ ] Output guard (length, code, leaks, links, payment details, language)
- [ ] Payment links / buttons only on request
- [ ] Hand-over path with a summary for the human
- [ ] Every live incident becomes a regression test
- [ ] Backup → maintenance switch → upload → verify → health, for every deploy

## 6. Typical adaptations

| Platform type | What changes |
|---|---|
| CRM with pipelines | statuses come from pipeline stages; hand-over = assign a manager + task |
| Helpdesk | read/write through ticket comments; the agent answers first-line, escalates by tag |
| E-commerce | triggers = abandoned cart / failed payment webhooks; button = checkout link |
| Bot builder | buttons and media as pre-built blocks the bridge subscribes the user to |
| Custom site chat | the bridge is the backend: a small widget posts messages, long-poll or SSE for answers |
