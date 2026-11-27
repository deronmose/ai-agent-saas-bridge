# Lead lifecycle

```mermaid
stateDiagram-v2
    [*] --> OfferShown: funnel shows offer
    OfferShown --> Paid: payment within 15 min (funnel filter)
    OfferShown --> VideoNote: not paid after 15 min
    VideoNote --> Touch1: bridge starts (~30 s later)
    Touch1 --> Conversation: lead replies
    Touch1 --> Silence: no reply
    Silence --> Touch2: +3 h
    Touch2 --> Touch3: +1 day
    Touch3 --> Touch4: +2 days
    Touch4 --> Closed: no reply 24 h
    Conversation --> Conversation: replies, objections, fields saved
    Conversation --> SilenceNudges: lead goes quiet (5 / 45 / 120 min)
    SilenceNudges --> Handover: third silence → offer a call
    Conversation --> PayDate: "I'll pay on Friday"
    PayDate --> Reminder: that day 10:00, with button
    Conversation --> Handover: needs a human
    Conversation --> Paid: SALE event
    Conversation --> Stopped: "don't write to me"
    Paid --> [*]
    Handover --> [*]
    Stopped --> [*]
    Closed --> [*]
```

## Statuses

The model sees one status, derived only from facts:

| Status | Source |
|---|---|
| did not click pay | default after the offer |
| clicked, did not pay | ORDER event, or the funnel's "clicked pay" tag |
| payment failed | the funnel's "payment failed" branch POSTs an event to the bridge |
| paid | SALE event, or the lead is in the onboarding pipeline (funnel filter) — the bridge goes silent |

Events that arrive before the lead is started are kept as orphans for two hours and applied at start.
Plan (product tier) is resolved from the order, then from click tags, then from the offer tags; when it is unknown the
assistant speaks without a price and without a button.

## Modes

- **Ads → payment** (default): the lead chose a plan on a landing page.
- **Remarketing**: past contacts reached by a broadcast. Same machinery, different first message — no "you chose a
  plan", instead a short greeting, one relevant case and an easy question about their business.

## Rules that keep it human

- One answer per burst of messages (debounce 20 s, max 60 s), minimum gap between answers, flood mute, daily caps.
- Proactive messages never carry a payment button; replies carry it only on request or agreement, not more often than
  every 12 h without an explicit request.
- A reply can never be empty: one re-ask, otherwise hand-over to a manager with the lead's last message.
- Manager replies stop the assistant for that lead.
- Media the model cannot read (voice, images) get a polite request to write in text.
