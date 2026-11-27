# Lessons learned

1. **Don't change shared infrastructure, extend it.** The platform's webhook already fed another tool. Forwarding
   events from inside the existing receiver (with a timeout and a kill switch) avoided a risky URL change.
2. **Statuses must come from events.** Early designs inferred "clicked but not paid" from tags; the final version uses
   order / payment events and funnel branches only.
3. **Let the funnel own timing.** Moving "15-minute pause → paid? → video note" into the visual editor made the logic
   visible to the sales team and removed a class of timing bugs from the code.
4. **Empty answers are a real failure mode.** The model sometimes returned only a tag or nothing. Both proactive and
   reply turns now re-ask once and otherwise hand over — a lead is never left unanswered.
5. **Buttons feel like spam.** Attaching a payment button to every follow-up hurt the tone. Buttons now come only when
   the lead asks or agrees.
6. **Different audiences need different openers.** Remarketing contacts never chose a plan; "which plan did you choose?"
   was wrong for them. A `source` flag from the funnel switches the framing.
7. **Mixed languages slip through.** A Ukrainian template partially rewritten into Russian produced mixed messages;
   an explicit reply language in the context plus a guard on unambiguous marker words fixed it.
8. **Billing errors must pause globally.** A "credit balance too low" error first turned into per-lead hand-overs;
   now any account-level API error pauses everyone with back-off.
9. **Health must check names, not only ids.** The chat mirror stored channel *names*; one mismatch would make the bridge
   blind to replies. Health now counts recent dialogs per configured channel name.
10. **Give the owner a tool, not a panel.** An MCP connector to their own Claude (versions, rollback, review loop)
    replaced a planned admin UI and let a non-developer run the assistant within a day.
11. **Small patches, each with a review.** Independent reviews caught real issues before production: a wallet that
    could be swapped through the knowledge base, an open redirect in OAuth, lost concurrent edits, messages lost while a
    channel was paused.
