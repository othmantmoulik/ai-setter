# Setters that are not on GoHighLevel

The live setters run on GoHighLevel, ManyChat and Cloudflare. A business on another CRM (for example Pipedrive), or one that wants WhatsApp first, gets the same core rules. What changes is the plumbing. **None of this is built yet (2026-12-10).** Treat each part as a plan to check with the business's own API docs before promising it.

## Start with one small slice

Pick the biggest leak and run the setter there only, in shadow, then draft mode, then live. Good first slices:
- **Form abandon:** people who start a diagnostic or application form and stop. Capture the email or phone early in the form, then the setter follows up.
- **Backlog wake-up:** leads who reached out and were never contacted, or cold leads the closer stopped chasing. One short, honest opener tied to what they asked for, then the normal conversation.
- **Low scores:** route by lead score. High scores go straight to a closer call. Low and middle scores go to the setter to warm up and set.

## CRM: Pipedrive or another

The setter needs five things from any CRM. Check each in the API docs before building:
1. Read a person and their history (fields, notes, past messages, deals, form answers).
2. Write a note on the person (handoffs, the pre-call brief).
3. Read open times and book a call (or use the business's calendar tool's API).
4. Move and cancel a call, with no notice emails.
5. A webhook or polling for new leads and new messages.
If one is missing, the setter can still draft and a person sends, or the business keeps that step by hand.

## WhatsApp

- Use the business's own WhatsApp Business line with its own persona. Never the closer's personal number.
- Free text only within 24 h of the lead's last message. After that, a Meta-approved template, then free text again once they reply.
- A tool that mirrors WhatsApp chats (shared inbox) can be the place the team watches and takes over. Check it has an API to send, or the setter can only draft.
- WhatsApp calls are not recorded by most call tools. Decide how calls get logged before relying on call outcomes.

## Draft mode

- **Draft mode:** the setter writes, a person sends or edits, from a review inbox. Log every edit and review weekly. Move a channel to autonomous only when edits are rare. Trade-off: no instant reply. Build guide: `draft-mode.md`.
- Draft mode is the answer when a team wants a person in the loop at first. Don't limit the setter to certain hours.

## Handoff

- Name the person and the channel for each kind of handoff (closer, support, owner).
- Alerts go where the team already looks (Slack, the CRM, the shared inbox), with a link that opens the lead.
- Add the business's own handoff words (for example "I'm waiting for payday").

## Language and tone

- Reply in the lead's language. Write the voice samples in that language.
- Some audiences want a near-friendly tone. Lines like "a slot just opened up" can read as too salesy. Use the business's own words from real chats.
