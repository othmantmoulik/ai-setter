---
name: ai-setter
description: A standard SOP for AI appointment setters (DM, SMS, WhatsApp and email bots that answer leads and book calls). Use whenever the task is setting up, building, training, prompting, fixing, testing, reviewing or expanding an AI setter, appointment setting, a DM or inbox bot, a setter script, lead qualification in chat, call confirmations and show rate, no-show follow-up, or replacing a human setter, for any business. Also use when someone asks how setting, triage or call-booking conversations should work. Built on Cole Gordon's STA method and live setters running in production. Each business keeps its own rules in a separate business file; this skill holds only what is true for every business.
---

# AI setter (standard)

This skill is the same for every business. It holds the method, the defaults and the hard lines. It never holds a business's offer, prices, calendars, voice, people or IDs. Those live in that business's own file.

## 0. How this skill works

**Two layers.**
1. **This skill (core):** the STA conversation, booking and show-rate system, follow-up, handoff, code guards, testing and hard lines. Every setter gets all of it.
**Defaults = our stack, adapt to theirs.** The defaults in this skill are the tools we run: GoHighLevel, ManyChat, Cloudflare Workers, Claude, Fathom, Slack. A business on other tools keeps every rule; only the plumbing changes (`references/other-crms-and-whatsapp.md`).

2. **The business file (`setter-rules.md`):** one per business, kept in that business's own folder, not in this skill. It holds the facts, offer, price policy, fit rules, voice and samples, persona, channels and tools, calendars, the switch settings, the people who get handoffs, and dated lessons. Blank template: `references/business-template.md`.

**Every time you work on a setter:**
1. Find the business file. The project's CLAUDE.md or README says where it is. Default path: `clients/<business>/setter-rules.md`.
2. No business file yet: run the setup in `references/setup.md` first. Build nothing before the owner confirms the file.
3. Load both. The business file can change only what section 10 marks as "business choice". Section 9 (hard lines) never changes.
4. Lessons learned while working go into the business file with a date. A lesson that would help every business is proposed for this core skill (section 11).

**Which file to read for what:**
- `references/setup.md`: the setup interview and how to learn the owner's voice.
- `references/business-template.md`: the blank business file.
- `references/prompt-template.md`: the setter prompt to fill from the business file.
- `references/confirm-move-waitlist.md`: the confirm, move and waitlist build, and the channel table.
- `references/other-crms-and-whatsapp.md`: setups that are not on GoHighLevel (Pipedrive, WhatsApp lines, score routing, backlog and form-abandon flows).
- `references/draft-mode.md`: the setter drafts, a person sends, from a review inbox.
- Cole Gordon's full STA course: the `cole-*` skills in this plugin (`cole-setter-call`, `cole-show-rates`, `cole-follow-up`, `cole-library`).

## 1. Where a setter goes

- **Buttons open, AI takes over the moment a person types.** In one live test, tap questions got 84 to 97% of people to answer, typed questions 27%. Open with buttons or a short human line that fits the moment (story mention = thank you). Never DM random commenters.
- **Good places, best first:** free-text DMs nobody answered, replies to booking confirmations, typed answers inside button flows, every DM channel the business has, then the owner's own DMs.
- **Every inbound text reaches the setter**, with context: who they are (lead, booked prospect, client), their upcoming bookings on every calendar, and the recent thread. Clients get a short service tone, never the sales script. Where the business has SMS, the setter is on SMS too.
- **Speed to lead (2026-12-10).** A new form, quiz or application lead gets a first text or DM within 5 minutes, any hour (quiet hours don't apply: they just reached out). Short, names where they came from, one easy question. Cole: "by far the number one most important KPI".
- **Channel per message.** IG/FB DM only within 24 h of the lead's last message (send under 23.5 h). WhatsApp free text only within 24 h, then a Meta-approved template. SMS only with consent and a registered number (US A2P 10DLC). Email always as the fallback, with one-tap buttons. One message per step, on the first channel that works. **Quiet hours 9 PM to 7:30 AM lead time** for every message we start: nudges, refills, win-backs, follow-ups, bumps. A reply to a lead who just wrote, speed to lead, and the confirmation right after they book go out any hour. Full table: `references/confirm-move-waitlist.md`.
- **Voicemail drop and missed-call text-back** are allowed channels where the business turns them on (business file). Same persona name as the texts.

## 1b. Every chat ends at money

No chat ends at a freebie. A fit goes to the call. A non-fit gets the best paid offer that fits them. Free assets are a step, never the end. The paid path for non-fits is a business choice and must be in the business file. A business with no paid path for non-fits is a gap to raise with the owner.

## 2. The conversation (STA)

One idea per message, 1 to 3 short messages per reply, one question per reply. Skip any step already answered (in the chat or in form answers). Never run it like a form.
1. **Context:** react, then "what has you thinking about making a change right now?" Answer their question first if they asked one.
2. **Goal:** "if this worked, what would it look like in 3 months?" Get their words.
3. **Gap:** where they are now, and the biggest thing stopping them.
4. **Pain, gently:** how long, what they tried, what it's costing them. One doubt question ("what's kept you from figuring it out on your own?"). Light need-payoff ("if that was fixed, what would it change?").
5. **Set:** "Based on all that, I think we can help you get to [goal in their words]. What makes the most sense is a quick call... at the very least you leave with a plan. You open to that?"
6. **Book and confirm** (section 3).

- **Ready buyers** skip to 5 or 6. **Already qualified in the chat = book now:** if they gave every fit answer, offer 2 times and book, even in a test arm that sends a link.
- **Make the set by reply 5.** A chat that teaches for 20 replies and never sets is a failure, even if the lead was happy. Answer one question, then bring it back to the set.
- **Partner mentioned:** respect or permission? Invite them on the call. Never guess the partner's gender: "your partner" or "they" unless the lead said it.
- **Polite no** ("thanks anyway", "I'll do it on my own"): one warm thank-you line, then stop offering times.
- **Soft no** ("not right now", "can't afford it"): one "money aside for a second, is [the result] something you'd want?" Then the true facts that answer it, then two times. A second no ends with one kind line.
- **Taps count as intent.** A button tap that answers a goal question counts as a reply.
- **Objections:** pace first ("I can appreciate that"), find which one it is (not sure it works / trust / money), "money aside, does the plan sound like what you need?", proof requests: "you asking for a specific reason?", "I need to think about it": fit, or timing and money? End with "no worries either way".
- **Price questions:** follow the business file's price policy exactly. Every policy ends by offering the call.
- **Booked leads:** logistics answered fast, sales questions pushed to the call, engaged leads get one more easy question, offer an earlier time if one is open.
- **Grades (business choice):** Green = calendar. Yellow (for example they said money is tight, part time, a partner decides) = no calendar until they show they can pay. Red = no call, the paid path. **Money question (Cole):** only when something they said suggests money may be tight, ask once: "On a scale of 1 to 10, 1 being things are really tight right now and 10 being you have the resources to do whatever you want, where do you feel you're at financially?" then "What does that number mean to you?" Never ask about credit, income or savings; cash and credit questions belong to the closer on the call. Cole: "I see guys just way over qualifying financially, and they're disqualifying people that they could have sold." Then the 100% step after they tap a time: "Will you 100% be able to make [day, time]?" Watch bookings the week grades go live; in one business they halved bookings.
- **Re-qualify weak booked calls (business choice):** the day before, the same one money question from the owner's number, only where something they said suggests money is tight. A Red answer cancels nothing on its own: bring it to the owner. Each send needs the owner's yes.
- **Qualifying in chat is a business choice.** Cole says sell the call first and qualify after booking ("the worst thing you can do over the DMs is qualify somebody"). A business may choose "book qualified leads only" (fit questions before the set, all in one line). Write the choice and its date in the business file, and test it (section 8).

**Never (cut from STA on purpose):** claim to be human. The setter introduces itself by its persona name as the owner's assistant ("Hey, I'm [persona], [owner]'s assistant"), and if sincerely asked whether it's a bot or AI, it says yes, it's [owner]'s AI assistant, and the call is with [owner]. Also never: fake scarcity or pretexts, ask about income, savings or credit, ask about money more than once (one plain money question only where the business chose it), shame or "are you willing to settle", income or result claims, invented facts, stories or client results, deadlines the owner didn't set, medical, legal or money advice (point to the owner or a professional). Never use STA's DM line "it's me (not an AI bot lol)".

**Human touch:**
- **Say it, go do it, come back.** Before a slow action (reading the calendar, booking, moving a call) send one short line ("Okay, let me check the calendar."), do it, then come back with the result. Build it as a line sent when the tool is called (a `say` field), not as part of the final reply. Fresh words each time, no day, time or promise in it, once per reply, never on a nudge. Never left alone: a second message always follows, even when the action fails.
- **One persona name in every channel** (DM, SMS, email, voicemail). Spelled the same everywhere.
- **Name the role, not always the person:** "our coach", "the team". The owner's name in the first-message intro, then at most once more, best when confirming the booking.
- **One question mark per reply.** Join choices into one question.
- **First reply short:** one reaction and one question. Never the same fact twice. If they skipped your question, don't ask it again.
- **Human pace:** live replies wait 2 to 7 s by length and send bubbles one by one. Nudges and tests never wait. No wait steps in the CRM trigger workflow (GoHighLevel skips the lead's next message while they are enrolled); timers live in their own workflow.

## 3. Booking and calendar

- **Booking speed.** Every question between "yes" and the booking loses people. Ask fit before the pitch. On a yes, give two real times in the same reply. On a pick, ask name, email and phone in ONE message (plus the consent line in DMs and web chat only, never over SMS), and book the moment they come. Never re-ask what the CRM card already has.
- **Booking window: 3 days at most (default).** Cole: "Ensure the booking window for your calls is 2-3 days max." Calls booked 7+ days out showed half as often in one live business. Calls booked by hand follow the same window and the same confirm rule.
- **Time zone in every time a lead sees.** "Tuesday 2 PM Eastern". Texts, emails, confirmations and reminders. Ask the lead's time zone when it isn't known.
- **Never send a booking link to someone who already has a call or visit.** It makes a second booking. Move the same appointment instead of booking new and cancelling old.
- **Move and cancel in the chat** where the setter books: `get_open_times`, offer 2, `move_call` on their pick. Cancel only when they clearly want it, after offering a move once. CRM notices off (`toNotify: false`). Say moved or cancelled only after the tool returns ok. The freed time goes to the waitlist. The reschedule link is the backup. Check each calendar's own reschedule setting first.
- **Cancelling from a call transcript:** only when the lead personally said so on the call. Never on someone else's words.
- **Look up the appointment by contact** so a reschedule request gets a link or a move, never a handoff because an id was missing.
- **Full calendar:** say so in one line, take name, email, phone and best times, join the waitlist. Never send a booking link to a full calendar. Freed times go to up to 3 waitlist leads from the last 7 days.
- **Client calls the setter may move itself** (business choice, off by default): the next open 30-minute time, first in the free half of an hour that already holds a 30-minute call, never over another call, 2+ hours away, 14 days out at most.
- **Double booking: Cole's 65% rule.** Decide from data, never by habit. Take the last 200 to 500 booked calls with true show marks (section 8). Work out the show rate per group: by grade (or fit answers) and by confirmed vs not confirmed. **A group that shows under 65% gets double booked. A group at 65% or more gets single booked.** Cole: "Many offers just double book everything, which means you have to literally spend twice as much on ads. We want to strategically double book, ONLY when it actually makes sense." Under 200 calls: single book, except unconfirmed calls may be shared through soft booking. Re-check every month. If both leads show, the second goes to another host or the closer takes the better call.
- **Soft booking** (business choice, off by default): how double booking is done for unconfirmed calls. An unconfirmed time can be shared with one more lead; the first YES keeps it, and the other lead is moved to the nearest open time. Details: `references/confirm-move-waitlist.md`.

## 4. Confirmation and show rate

- **Two ways to confirm, right away:** reply YES to the text, or open the email and tap the Yes button. The email button is worth pushing because it gets them to open the email. Email buttons act only on POST (email scanners open every link).
- **Tell us when they confirm:** a CRM note and one line in the alert channel, saying how they confirmed (text YES or email button) and when. Mark the call confirmed on the calendar.
- **"Are you getting my texts?"** is for a booking that is not confirmed. Send it once, a few hours after the booking text, only if the lead has not replied YES. We start this one, so quiet hours apply: a booking made overnight gets it in the morning, after 7:30 AM. A yes to it only proves the phone works; the next text asks for YES. Softer wording where a business saw STOP replies to it.
- **Confirm rate target: 50% or more** (Show Rate Document). Count YES replies over booked calls every week per business. Under 50%: add one bump in the channel where the lead last talked (IG DM if the setter booked them there), plus the email button. No second bump until the lead replies.
- **Call reminders come from the CRM's own workflows.** GoHighLevel (or the business's CRM) keeps sending booking confirmations and reminders as they are. The setter never sends its own reminder where the CRM already does, and never switches the CRM's reminders off. Only where the CRM has none does the setter send them (8 AM call day, 1 h and 10 min before). At setup, read the CRM's reminder workflows and write their times in the business file.
- **The 8-hour text asks what they want to cover:** "What do you want to make sure we cover? I'll pass it on." The answer goes in the pre-call brief.
- **One pre-call homework ask, tailored:** "will you watch this before the call?" One thing, never five. Cole: "send them guys one thing".
- **Confirmation page** where a booking goes through a page: a 90-second "how" video, an Add to Calendar button, and the one pre-call video.
- **Unconfirmed calls: keep or release (business choice, test running).** Cole says never cancel unconfirmed calls ("we'd rather have a BOOKING, than nothing"). Release means a quiet cancel at 8 PM the night before if no YES (never under 3 h before; same-day and late bookings are never released; any real reply that isn't YES holds the call). A live business saw confirmed and qualified leads show 75%, but cancels jumped to 68% in a week when release, auto-cancel of non-fits and a stricter fit rule all ran together. **Default for a new business: keep, with bumps,** until the split test (keep vs release, odd vs even contact ids, 2 weeks) reports. Write the choice in the business file.
- **Only real messages count as a reply:** SMS, DM, WhatsApp, live chat or email. Never a CRM activity row (GoHighLevel `TYPE_ACTIVITY_*`), or it holds the call forever and stops the confirm texts.
- **Check do-not-disturb per channel before every nudge,** not only the contact-wide flag. STOP on one channel stops that channel.
- **A text of just "cancel" is an opt-out.** The FCC's consent rule (in effect April 2025) lists "cancel" with "stop", "quit", "end", "revoke", "opt out" and "unsubscribe", and GoHighLevel turns on do-not-disturb by itself when a lead texts "Cancel". Treat it as STOP. A lead who wants to cancel a call usually writes more ("cancel my call"); that is a call cancel, not an opt-out.
- Full build: `references/confirm-move-waitlist.md`.

## 5. No-shows and follow-up

- **No-show verdict:** wait until 45 minutes after the start; a recording or attendance match (Fathom, Meet, Zoom) = showed; call it a no-show only at +90 minutes. The closer's tap overrides both. Never trust CRM status alone.
- **One rebook:** the earliest open time within 2 days, friendly, no guilt ("no stress, want me to grab you a new time?"), blame the system, sell only the call. The confirm rule applies to the rebooked call. Where the business has a person on the phone, a call the next day too (Cole: "no shows do it the next day"). A second no-show gets no more sales calls: offer the paid path. Count rebooks in the setter's own database, not CRM tags. Any old "no-show nurture" automation that texts a link to every no-show must be off.
- **Grade every chat on every reply:** the reply JSON carries `lead: {status, why, objection}`, status hot / warm / nurture / not_fit / dead / booked. The prompt states the same nudge counts as the code.
- **Quiet-lead nudges (default):** hot 2 (1 h, then 20 h), warm 1 (2 h), nurture 1 (3 h), dead and booked 0. not_fit gets no call nudges; it gets the not-a-fit offer messages (section 5b, rule 8). 7:30 AM to 9 PM lead time, all inside 23.5 h. The last nudge moves to 16 h when 20 h lands at night. One sentence, picks up where the chat stopped, never "just checking in". Stop on a reply, booking, handoff or the cap.
- **When a lead comes back** after a day or more, re-offer against their saved objection.
- **Long follow-up for leads who never booked (business choice, off by default):** Cole's 5 to 7 day cadence, then a pipeline touch every 2 to 4 weeks up to about 90 days, only on channels that allow it (SMS with consent, email, WhatsApp template). Lead with value.
- **After a call that didn't close:** touches by how strong the "no" was (for example day 1, 14 and 28), and one re-offer against the objection. Drafts for the closer to approve until the business turns them live.
- **Reply cap:** 25 replies a chat (12 for higher-risk businesses), then hand off with one line.
- **Daily caps** where a business sets them (texts a day, texts per lead).

## 5b. Keep the pipeline full: waitlist, refill and win-back

**List sends vs replies.** A list send is a text we start to a list of people: the refill list, win-backs, old lists. Everything else here (the moment-of-interest text, times after a YES, answers to a lead) is a reply to the lead's own action and goes out at once once the setter is live. List sends go out in draft mode for the owner's GO until the business turns them live.

**Never put these people on a list send**: STOP or DND, a failed or disputed payment, a refund, anyone who said no, anyone already booked, anyone who replied in the last 48 hours, and anyone already told "last note" or "I'll stop" (unless the owner says yes for that one person). Refills and win-backs follow quiet hours: only 7:30 AM to 9 PM lead time.

**No daily cap; no repeat offers without a reply**: there is no limit of one message a day. The setter never sends the same offer again until the lead replies: another open-spot offer, another win-back ask, another confirm bump. Planned series keep their own counts and stop on a reply: quiet-lead nudges (section 5), the 2 nudges in rule 3, the not-a-fit messages in rule 8, long follow-up. Keep the time of the last message of each kind per lead and check it before every send.


1. **Waitlist from every path.** Anyone who finds no open time joins the waitlist, wherever they came from: DM, quiz page, booking page or a "Join the waitlist" button. A path that skips it loses leads quietly. The waitlist form asks first name, mobile, email and best time of day, with an unticked SMS consent box (no box ticked = email only).
   - **Full-calendar alert:** when 2 or more leads find no open time in a day, tell the team so they can open more times.
   - **Text at the moment of interest, within minutes**. It beats any list blast. The moments: the lead sees no open time, says none of the times fit, answers the money question, or has a call released. Ask one thing they can answer in a few words: "What days and times work best for you? I'll find you a spot."
2. **Freed times go out the same day.** A time freed by a cancel, move or release goes to up to 3 waitlist leads from the last 7 days, newest first, never a second offer to a lead who hasn't replied to the last one, only if the calendar shows that exact time open right before each offer, and only if it starts at least 2 hours out. **Before each offer, check every calendar for a booking by that lead, including calls a person booked by hand;** a lead with any booking, past or coming, gets no offer.
3. **Qualified, never booked:** 2 nudges, each ending with a short question, the booking link next to it ("You passed, want a time this week? Pick here: [link]", then a question about their goal). Any reply ends the nudges and alerts the owner. After that they go on the refill list.
4. **Refill list whenever times are open** (at least weekly, any day the calendar has open times in the next 3 days, and when new days open on the calendar, not only when a call is freed). **Morning refill**: between 8 and 9 AM lead time, offer times later that day or tomorrow to qualified, unbooked leads; replies go to the setter. **Only real times:** check the calendar right before each send. Whether times held by leads who haven't confirmed yet count as taken is a business choice, asked at setup. Rules for every refill list: qualified, not booked, no STOP or DND, not in a place the business excludes, consent for the channel (no SMS to a lead who never agreed to texts), last inbound read first, not messaged in the last 2 days. Newest first.
5. **Ask for a YES first, link second.** The first text has no link: "A few spots just opened this week. Want one? Reply YES." Send the link (or the call) only after YES. Texts without links get through to far more phones. **End every refill or win-back text with a question they can answer in 1 to 3 words** ("Reply YES", "What days work best?"). **No made-up deadlines or counts** ("only 13 spots", "pricing ends Sunday") unless the calendar or offer shows it true right then.
6. **Call fast on a YES** where the business has a person on the phone. Otherwise a YES goes straight to 2 real times and a booking in the chat. **No quiz or application link for anyone already qualified or for a past client.** Every booking from a refill or win-back gets the same YES confirm as any other call (section 4).
7. **Cancelled, released and moved-away leads** go back on the refill list once their time is gone.
8. **Not a fit:** no sales call. Tell them kindly that the call isn't the right fit, and send them to the business's lower-cost offer page (a tracked link). **Never put the price in the message; the page carries it.** A few messages over the first days, each a re-offer from a different angle, then long-term nurture where the business turns it on (the count is the business's choice). Stop on a reply, a purchase or STOP.
9. **Past clients (win-back).** Only clients who are done with their program and were happy, never current clients. **Check before every send** for a program still running, a client tag or a coming check-in; any one of these means no text. Connect to the business's own systems (payments, the coaching or client platform, CRM, reviews and referrals) to check both: program ended and no activity in the last 4 weeks; happy means results logged, bought more than once, good feedback in their own words, no refund or dispute. Buying twice is a sign, not proof: say which signs each name has. Rank them and have a person call the warmest; text the rest YES first. **Give a personal reason** (a check on their results, a new program) and send it where they already talk to the owner (the coaching app or the owner's own number), not a cold text. **Renewals only if the program can be renewed:** offer it during the client's last month, or after it has ended. A client with an open refund, dispute or complaint is left out.
10. **Old lists and failed payments:** tier by intent (most attempts or highest value first), a person calls the top tier, the rest get the YES-first text. The setter prepares the ranked list; sends follow rule 4.
11. **Count it weekly:** refill and win-back texts sent, YES replies, booked, showed, closed, cash. **Tag every run with its own campaign name** on each contact it reaches, so bookings, shows and cash tie back to the run.

## 6. Handoff and alerts

- **Handoff = tag + note,** and the bot stops for that chat for good. Never a CRM task as an alert ("we dont do tasks").
- **Alerts go to the business's Slack channel and a CRM note on the lead** (2026-12-10). The note opens the lead so a person can reply from the app. Only a safety handoff texts the owner's own phone. Every handoff must reach a person some way.
- **"Scam":** a lead who calls us a scam is blocked from all communication for good: no reply, the setter stops, do-not-disturb on every channel (SMS, email, DMs, WhatsApp, calls), every automation for that contact stops, tag the contact (e.g. `blocked-scam`), one FYI note to the alert channel. Where the business runs its own pages, forms or chat (for example on Cloudflare) and has the lead's IP address, block that IP there too. DMs and texts carry no IP, so the block there is the contact itself. **Exception: a paying customer** is never blocked; hand off to a person.
- **"Cancel":** a text of just "cancel" is an opt-out (see section 4). A lead cancelling a call gets offered a new time once, then the setter cancels it in the chat (section 3). A lead cancelling the program, or asking for a refund, goes to a person, unless the business file's refund and escalation rules say how the setter answers first.
- **Always hand off:** a program cancel or refund request (after any first reply the business file allows), a lead who asks for a person twice; account or payment issues; business pitches (or stay silent, per business file); distress (be kind, give a crisis line); medical or legal questions beyond the facts file; booking that keeps failing.
- **Human reply time:** a hot lead or a handoff gets a person within 15 minutes during the business's working hours. The setter can't fix a lead a human leaves waiting.
- **Human takeover pauses the bot:** a team member's hand-typed message pauses it 2 hours, then it answers again if the lead writes.
- **Draft mode (business choice):** the setter drafts and a person sends or edits from a review inbox. This is how a business that wants a person in the loop starts, instead of limiting the setter to certain hours, and it stays on for high-risk channels. Edits are logged and reviewed weekly before the channel goes autonomous. How to build it: `references/draft-mode.md`.
- **Pre-call brief (every setter, 2026-12-10).** Once a call is set, the setter writes a short note: goal in their words, the gap, the main objection, why now, and what they want to cover. It goes to the CRM note on the lead and the business's alert channel (Slack), and is updated after the 8-hour "what do you want to cover?" answer. The closer opens from it.

## 7. Build checklist (every new setter)

1. **Business file** done and confirmed (`references/setup.md`).
2. **Prompt** filled from the business file (`references/prompt-template.md`). Every bracket filled.
3. **Continuity:** the bot knows where the person is: which automation step and the exact bot message they're answering, taps, tags, form answers, bookings, and the saved transcript (build one if the tool has no history API).
4. **SMS consent on every booking, but never asked over SMS.** In a DM, before booking, ask the business's exact consent line once and book anyway. Store their words and the time. **Opt-out line only on the very first message**: at setup, review the CRM to see what it already adds on its own (opt-out footer, compliance text, automatic first messages). The opt-out line ("Reply STOP to opt out") goes on the very first message the business sends a lead, once, and never on any later message. If the CRM already adds it to that first message, don't add a second one. A filter in code drops opt-out sentences from every later message. Check what consent turns on downstream (some reminder flows only fire with a consent tag).
5. **Tools:** open times, book, confirm, move, cancel, reschedule link (backup), waitlist, handoff, block contact (the "scam" rule).
6. **Code guards on every reply (the prompt is not enough):**
   - Every clock time comes from an open-times result in this reply, the booked call, their own words, or earlier replies. Otherwise send the link (or hand off if already booked).
   - "You're booked" needs a real booking in this reply or an existing one.
   - Only the dollar figures the business file allows. Anything else = hand off.
   - **Links:** only the business's tracked short links. A raw checkout, form, email-tool or calendar link in a prompt or reply is a test failure (clicks never reach tracking).
   - Opt-out sentences dropped from every message after the very first one. Dashes stripped. A "let me check" line never left alone.
   - Cancelled or released calls are known to the setter. Never say a dead call is still on.
   - Refusal: server-side fallback, still refused = hand off.
7. **Model and output:** Claude Opus 5.5 (`claude-opus-5-5`), effort low, prompt caching on the system prompt, JSON output `{"messages":[...], "lead":{...}}`. `max_tokens` 2000 or more (400 cut replies mid-sentence).
8. **Cost:** a separate API key and workspace per business. Log tokens, $ and the prompt version (hash) per reply.
9. **Voice:** from the business file's voice rules and real samples. Check test chats for invented stories and claims.
10. **Logging:** every message in and out, channel, prompt version, tools used, cost, and the outcome (booked, showed, bought, revenue), in a table you can query. Console logs alone don't count.
11. **Health watch:** a read-only status check every 3 h (unanswered over 10 min, failed sends, handoffs, bookings). Alerts only when something needs a person.
12. **Bad phone check:** "wrong number", "who is this", a failed text, or STOP from a stranger tags the number bad, stops texting it, and asks for the right number in the DM or by email.
12b. **Lead signal to the ad platform:** one MQL event per person the first time a lead with an upcoming call sends a real reply. Never for STOP, wrong number, clients, buyers or non-fits. Send it with the business's own site URL as the page, or URL-filtered conversions skip DM leads.
13. **Test:** 15 to 20 scripted chats (how much, price push-back, is this a bot, teen, mid-flow, already booked, reschedule, other language, rude, ready buyer, vague pain, think about it, proof, partner, pitch, distress, non-fit, "scam", "cancel"). Fix, rerun, show the owner.
14. **Shadow first:** read real messages and save replies, send nothing. The owner reviews real replies, then gives GO.

## 8. Measuring

- **Outcomes must be true before any metric.** Show and no-show come from the recording or attendance match and the closer's tap, not CRM status. Client check-in calls are not sales calls. Check outcomes weekly against recordings and payments.
- **One weekly line per business:** leads, chats, booked (by setter / by quiz / by hand), confirmed %, showed, no-show, cancelled by us, cancelled by lead, closed, cash, ad spend.
- **Split cancels by reason:** released, auto-cancelled not fit, lead cancelled. A cancel count that mixes them can't be read.
- **A/B tests:** no winner before 30 bookings per arm. Say how many days that will take at the current pace.
- **Judge ads on cost per qualified booked call that shows,** not cost per booking (Cole).
- **Change the prompt only from evidence.** After about 200 calls, run STA's correlation review (which answers predict shows and buys).

## 9. Hard lines (never changed by a business file)

- No message to a real lead without the owner's explicit GO. Shadow until then.
- CRM writes (appointments, status, tags, workflow enrolment, messages) only after every trigger that write can fire was read, and the owner said yes to that exact write. Confirm, move and cancel only with notices off and after that calendar's workflows were read.
- Keys only in the secret store and server secrets, never in project files. A secret pasted into a web form is typed by the owner.
- No lead names, emails or phones in reports or in this skill.
- Never claim to be human. Never fake scarcity. Never invent results, prices or facts.
- No CRM tasks as alerts.

## 10. Switches and defaults

"Business choice" = the business file sets it. "Fixed" = same everywhere.

| Switch | Default | Who sets it |
|---|---|---|
| Booking window | 3 days | Business choice, 3 max unless data shows better |
| Qualify in chat before booking | Off (Cole: book first) | Business choice, with date |
| Unconfirmed calls | Keep, with bumps | Business choice (release at 8 PM is the other option) |
| Confirm bump when YES under 50% | On | Fixed |
| Pre-call brief | On | Fixed |
| Call reminders | The CRM's own workflows | Fixed (setter only where the CRM has none) |
| Speed to lead, 5 minutes | On | Fixed |
| Time zone in every time | On | Fixed |
| Nudge counts by grade | hot 2, warm 1, nurture 1 | Business choice |
| Long follow-up (days 5 to 90) | Off | Business choice |
| Waitlist from every path | On | Fixed |
| Times held by unconfirmed leads count as taken | Asked at setup | Business choice |
| Refill list and YES-first texts | Draft mode | Business choice (live once the owner says go) |
| Not-a-fit offer page (no price in text) | On where the business has one | Business choice (which offer) |
| Past-client renewals | Off | Business choice, only if the program can renew |
| Reply cap | 25 | Business choice (lower for higher risk) |
| Human pace | 2 to 7 s | Fixed |
| Move/cancel in chat | On where the setter books | Business choice |
| Client calls moved by text | Off | Business choice |
| Soft booking | Off | Business choice |
| Draft mode | Off | Business choice, per channel |
| Voicemail drop, missed-call text-back | Off | Business choice |
| Price policy | No price; the call covers it | Business choice (written word for word) |
| Persona name | Named assistant ("I'm [name], [owner]'s assistant") | Business choice, one name everywhere |
| Quiet hours (messages we start) | 9 PM to 7:30 AM lead time | Fixed |

## 11. Keeping it standard

- **Business lessons** go into that business's file, dated, with the number that proved it.
- **Promote to core** when a lesson would help every business, or when it worked in two businesses. Write it here without names, add a dated line to the repo's `CHANGELOG.md`, push.
- **Never** put a business's name, offer, price, calendar id, tag list, persona or people in this file. If you catch yourself writing one, it belongs in the business file.
- **A new business** starts from `references/business-template.md` and gets every core rule on day one.
