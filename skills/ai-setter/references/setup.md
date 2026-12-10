# Setting up a setter for a new business

Run this when a business has no `setter-rules.md` yet. It fills the business file from `business-template.md`. Nothing is built until the owner confirms every line.

## How to run it

- Ask ONE question at a time, in plain words, and wait for the answer.
- Save each answer to `setter-rules.md` right away, so nothing is lost.
- Read before you ask. If the CRM, website, past DMs or call recordings already answer a question, fill it in and ask the owner to confirm instead of asking from scratch.
- Never invent a fact to fill a gap. If something is missing, ask.

## Part A: the business (the old kit's 11 questions)

1. What's the business, and who is the ideal client?
2. What's sold on the call, and what is the call? (length, with who, video or phone)
3. A few true lines about the owner the setter may use. Nothing else about them will be said.
4. Price policy, word for word: what may the setter say about price? Is there financing?
5. Who is a fit for the call? (age, location, working, budget, timing, anything else)
6. What do non-fits get? It must be a paid offer with its own page and a tracked link. The setter never writes its price in a message; the page shows it. Do you want long-term nurture for them, and how often?
7. Which channels? (Instagram, Facebook, TikTok, SMS, WhatsApp, email, website chat, voicemail)
8. Which tools? (CRM, calendar, ManyChat, email tool, call recorder, payment tool). Not on GoHighLevel: read `other-crms-and-whatsapp.md`. Then review the CRM yourself: what it sends or adds on its own (opt-out footers, automatic first messages, reminders), so the setter never doubles it.
9. The exact text consent line used before texting people.
10. Who gets handoffs and alerts, and where? (Slack channel, CRM note, a person's name and hours)
11. Do you want draft mode first (the setter drafts, a person sends), and on which channels?
12. Refunds and escalations: when someone in the chat asks for a refund, wants to cancel their program, or is upset, what should the setter say first, and who gets it? (Example: one calm line, then hand off to the owner within the hour.)

## Part B: the voice (learn it, don't guess it)

1. Ask for real samples: 20 or more of the owner's own DMs or texts to leads, 2 or 3 call recordings or transcripts, and a few posts or emails.
2. From the samples, write the voice rules in the business file: words they really use, how they greet, sentence length, emojis or none, slang, what they never say, how they say no.
3. Copy 5 to 10 short real lines into the file as samples (no lead names).
4. Ask: "Does this sound like you? What would you never say?" Write the answers in.
5. Pick the persona: a named assistant ("Hey, I'm [name], [owner]'s assistant") is the default; the owner's own voice or "[owner]'s assistant" also work. One name in every channel. When sincerely asked if it's AI, it says yes.

## Part C: the switches

Walk the owner through section 10 of SKILL.md. For each "business choice", write their choice and the date. Defaults stay unless they choose otherwise. Explain these two plainly, because they change bookings the most:
- **Qualify in chat before booking, or book first?** Cole says book first. Some owners only want qualified calls.
- **Keep or release unconfirmed calls?** Cole says keep.
- **Do times held by leads who haven't confirmed yet count as taken when the setter offers times to others?** Ask; there is no default.

## Part D: confirm and build

1. Show the owner the finished `setter-rules.md` and ask them to confirm every line.
2. Add one line to the project's CLAUDE.md or README: "AI setter rules: `<path>/setter-rules.md`. Load with the ai-setter skill."
3. Follow the build checklist, SKILL.md section 7, in order: prompt, continuity, tools, code guards, model, logging, tests, shadow.
4. Go live only when the owner says so. Then start the weekly line (SKILL.md section 8).
