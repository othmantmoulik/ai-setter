> Plain-language guide for owners and installers (from the Dec 5 setter kit). Where it differs from SKILL.md, SKILL.md wins.

# AI Setter Guide

How we built an AI appointment setter that answers DMs and texts, talks to leads like a real setter, and books sales calls. Written so you can build your own.

---

## Part 1. The simple version (read this first)

**What it is.** A bot that answers every lead who messages you (Instagram, Facebook, TikTok, SMS). It chats like a good human setter, finds out what they want, checks if they're a fit, and books them on a call with you. If they're not a fit, it sends them a cheaper product instead.

**What it is not.** It does not close. It sells the call, never the program. Your closer (or you) does the selling on the call.

**The 10 rules that matter most:**

1. **Buttons first, AI second.** Start the chat with tap buttons (people answer taps 3 times more than typed questions). The moment a person types something, the AI takes over.
2. **Answer in seconds.** Speed wins. No delays between their message and the bot's reply.
3. **Every chat ends at money.** A fit gets the call. A non-fit gets a low-price product. Never end a chat on a free thing.
4. **One question per reply.** Short messages. Talk like a person, not a form.
5. **Book inside the chat.** Offer two real times right away. Every extra question between "yes" and the booking loses people.
6. **Ask for text consent before booking.** Use your exact legal line. Save their answer.
7. **Never lie.** It never says it's human if someone really asks. No fake scarcity, no made-up results, no prices you didn't approve.
8. **Code checks every reply.** The prompt is not enough. Code blocks fake times, fake bookings and wrong prices before anything is sent.
9. **Shadow mode first.** It reads real messages and writes replies but sends nothing. You read them, fix them, then turn it on.
10. **Log everything.** Every message, cost and outcome (booked, showed, bought). Change the prompt only from real data.

**What it costs.** In our build, about 2 cents per conversation on the AI side.

**How long to build.** About a week if you know some code, longer if you're learning. The hardest parts are the booking tools and the testing, not the prompt.

---

## Part 2. How it fits together

```
Lead sends a DM or text
        |
ManyChat (Instagram / Facebook / TikTok)  or  GoHighLevel (SMS)
        |  sends the message + everything we know about the lead
        v
Your small server (we use a Cloudflare Pages function)
   1. loads the chat history from your database
   2. builds the CONTEXT note (who they are, what they tapped, quiz answers, bookings)
   3. calls Claude with the setter prompt + tools
   4. code checks the reply (times, bookings, prices, dashes)
   5. sends the reply back through ManyChat or GoHighLevel
   6. saves everything to the database
        |
Tools the AI can call:
   get_open_times   -> reads your calendar
   book_call        -> books the call
   get_reschedule_link -> sends the lead their own reschedule link
   join_waitlist    -> when nothing is open
   handoff_to_human -> tags the chat and alerts your team
```

**Our stack** (use what you have, the idea is the same):
- **ManyChat** for Instagram, Facebook and TikTok DMs. The "Default Reply" (any typed message no flow caught) goes to an External Request that calls your server.
- **GoHighLevel** for the calendar, contacts and SMS.
- **Cloudflare Pages + D1** for the server and the database (cheap and fast).
- **Claude API** (Anthropic) for the brain. We use the top Opus model on low effort, prompt caching on, and the reply forced into JSON.

---

## Part 3. Our logic (why we built it this way)

**Where the bot goes.** Best places, in order:
1. Free-text DMs nobody answered.
2. Replies to booking confirmation texts and emails.
3. Typed answers inside your button flows.
4. Every DM channel you have.
5. Your own DMs.

Don't DM random commenters with the AI. Open with buttons or a short human message that fits the moment (someone mentions you in a story, you say thanks). Let the AI take over when they reply.

**SMS is not optional.** Every text that comes in reaches the setter: leads, booked people and paying clients. The bot sees who they are and their upcoming calls. Clients get a short, friendly service tone. They never get the sales script.

**Reschedules: link first, moves once it's safe.** At the start, when someone wants to move or cancel, the bot sends that booking's own reschedule link. Once you've read every automation a move can fire, the bot can move the call in the chat itself (no notice emails), and the link stays as the backup.

**One rebook for no-shows.** If a lead misses the call and asks for a new time, they get one rebook, within the next 2 days, no guilt ("no stress, want me to grab you a new time?"). Miss it again and they get the low-price offer instead of more calls. Turn off any old automation that texts a booking link to every no-show, or it fights this rule.

**Meta's 24-hour window.** On Instagram and Facebook you can only DM within 24 hours of the person's last message. After that, follow up by email or SMS (with consent).

**Every chat ends at money.** A fit goes to the call. A non-fit gets your best paid offer for them. In our case, a low-price self-guided plan. Free stuff is only a step, never the end.

**Grade every lead.** Each reply, the bot also grades the lead (never shown to them):
- **hot**: said yes to the call, asking for times, ready
- **warm**: engaged, not a yes yet
- **nurture**: fit but not now (busy, thinking, partner)
- **not_fit**: send the low-price offer
- **dead**: said stop, spam, hostile
- **booked**

It also writes one line on why, and the main objection (money, time, trust, not sure, partner). The grade decides the follow-up.

**Follow up quiet leads** (all inside the 24 hours, never between 9 PM and 7:30 AM their time):
- hot: 2 nudges (about 1h, then 20h)
- warm: 1 nudge (2h)
- nurture: 1 nudge (3h)
- not_fit: no call nudges; they get the low-price offer's page link (no price in the text), then long-term nurture if you turn it on
- dead and booked: none

Each nudge is one fresh sentence that picks up where the chat stopped. Never "just checking in." If 20h lands at night, move the last one to 16h. Stop when they reply, book, or get handed off. Cap the bot at about 25 replies per chat.

**When a lead comes back after a day or more,** the bot answers them first, then re-offers the call against what held them back last time (time, money, trust, partner).

**Sound like a person.** Before a slow action (checking the calendar, booking), the bot sends one short line first: "ok let me check the calendar real quick." Then it does the action, then comes back: "you're all set for Tuesday at 10:30." Fresh words each time. No time or promise in that first line.

**Name the role, not the person.** "Our coach," "the team," "our technician." Use the owner's name once at most.

---

## Part 4. The conversation

This is the setter method from Cole Gordon's Sales Team Accelerator (STA), cut down and written in our own words. The bot follows it, but never like a form. It skips any step the lead already answered (in the chat or in a quiz).

1. **Context.** React to what they said. Then ask why now: what has them thinking about a change right now? If they asked a question, answer it first.
2. **Goal.** If this worked, what would it look like in 3 months? Get their words, not a category.
3. **Gap.** Where are they now, and what's the biggest thing stopping them?
4. **Pain, gently.** How long has it been like that? What have they tried? What is it costing them? One doubt question: what's kept them from figuring it out alone? One light payoff question: if that was fixed, what would change?
5. **Fit.** Ask what you still need to know (age, location, working) in one easy line, before you pitch the call. Never after they say yes.
6. **The set.** Show you heard them, then sell the call as help: based on all that, you think you can help them get to [their goal in their words], and a quick call makes the most sense. At the very least they leave with a plan. Are they open to that?
7. **Book.** Two real times right away. When they pick, ask for name, email and phone in ONE message, plus the text consent line in DMs (never over SMS, since they already texted you). Book the second you have them.

Two or three questions before the set is usually enough. Make the set by the 5th reply. Ready buyers skip straight to the set or the booking.

**Partner comes up?** Ask if it's something they want to let their partner know about, or if they decide together. If together, invite the partner on the call.

**Objections:**
- Pace it first: "I can appreciate that."
- Find which one it is: not sure it works, not sure they trust it, or money.
- "Money aside for a second, does the plan sound like what you need?"
- Proof request: "fair question, you asking for a specific reason?"
- "I need to think about it": is it more about whether it's right for you, or timing and money?
- End with "no worries either way."

**Price questions.** Answer straight, first thing. Decide your price policy ahead of time. Ours: no coaching price in DMs, because it changes per person, it's covered on the call, and financing is available. Even the low-price offer's price stays on its page, never in a message.

**Already booked?** Answer logistics fast. Push sales questions to the call. Offer an earlier slot if one is open.

**The never list.** The bot never:
- says it's human when someone sincerely asks (it introduces itself as the owner's assistant and says yes, it's an AI assistant, if asked)
- uses fake scarcity ("last spot," "just got taken")
- asks about income, savings or credit
- shames the lead or uses guilt
- makes up results, stories, client wins or numbers
- invents deadlines, discounts or guarantees
- gives medical, legal or money advice (point them to a pro, hand off if it's serious)

---

## Part 5. Running a human setter team (Cole Gordon's method, in short)

If you also have human setters, or want the AI to follow the same playbook, these are the main ideas from Cole Gordon's STA course. This is our summary in our own words. For the full method, get his course.

- **The setter sells the call, not the product.** Their job is to get the lead excited to talk to the closer.
- **Speed to lead is the number one number.** Reach every new lead in under 5 minutes. Texts go out automatically, calls happen in business hours.
- **Short texts, sent in pieces,** so it doesn't feel like a bot. When a lead replies to a text, call them first, then text.
- **Don't qualify hard in the DMs.** One or two questions, then the calendar. Heavy qualifying belongs on the call.
- **Setters book new calls.** They shouldn't spend their day re-checking calls that are already booked. Only weak applications get a quick triage call first.
- **Give setters a steady flow of the same kind of lead,** with one script for that flow.
- **Dial more than once.** Several tries on day one, then a few more over the next week. After that, older leads go to a follow-up setter.
- **Track the numbers daily:** speed to lead, leads contacted, conversations, calls set, calls that showed, calls that closed.
- **Weak show rate?** Look at how the call was set before you blame the lead. A call booked with no goal, no pain and no clear reason to show up won't show.
- **Pay setters on results** (a base plus a cut of what they set and what closes), so they care about quality, not just volume.

---

## Part 6. Build it, step by step (onboarding)

### Step 1. Write the facts file
One page. Only true facts. The bot is not allowed to say anything that isn't on it.
- Who you are (a few true lines of your story)
- What you sell and what the call is (how long, with who, what happens)
- Your price policy (what the bot may and may not say about price)
- Who is a fit (age, location, working, ready now)
- What non-fits get (your paid low-price offer)
- Your voice (the words you really use, your emojis or none)
- Your booking calendar and time zone
- Your exact text consent line

### Step 2. Fill in the prompt
Use `ai-setter/references/prompt-template.md` from this kit. Fill every [BRACKET] with your facts file.

### Step 3. Give the bot context
This is the most important part. Every time it replies, send it a CONTEXT note with:
- which flow and step the lead came from, and the last bot message they're answering
- buttons they tapped, tags, quiz or form answers
- any booking (time, calendar, ID), and if it was cancelled or missed
- the chat so far (save your own copy, ManyChat has no message history you can pull)

Without this, the bot restarts chats and re-asks things. That kills trust fast.

### Step 4. Build the tools
- **get_open_times**: reads your calendar, returns the 2 earliest open times
- **book_call**: books it, passes text consent, returns ok or slot_taken
- **get_reschedule_link**: returns that booking's own link
- **join_waitlist**: saves their details when nothing is open
- **handoff_to_human**: adds a tag, assigns the chat to a person, alerts them, and stops the bot for that chat

The bot only says "booked" after book_call returns ok.

### Step 5. Add code guards (every reply, before sending)
- Every time in the reply must come from the calendar result, the booked call, or the lead's own words. If not, block it.
- "You're booked" only if a booking really exists.
- Only the prices you allowed. Any other dollar amount means hand off.
- Strip long dashes (a dead giveaway of AI text).
- If the bot refuses or errors, hand off.

### Step 6. Pick the model and output
- Strong model, low effort, prompt caching on the system prompt.
- Force the reply into JSON: `{"messages": [...], "lead": {"status", "why", "objection"}}`. This stops the bot from writing notes to you inside the DM.
- Use a separate API key per business so you can see the cost.

### Step 7. Safety
- When a human on your team replies, the bot pauses for that chat (ManyChat pauses automations after a team reply; add a takeover tag too).
- A handoff stops the bot for that chat for good.

### Step 8. Test with 20 fake chats
Run each one, read the replies, fix the prompt, run again:
1. "how much?"
2. price push-back twice
3. "is this legit / is this a bot?"
4. someone under 18
5. lead mid-flow (answering a button question)
6. already booked, asks a logistics question
7. wants to reschedule
8. writes in another language
9. rude or trolling
10. ready buyer ("how do I sign up?")
11. vague answers ("idk", "yes")
12. "I need to think about it"
13. asks for proof
14. partner decides with them
15. business pitch to you
16. sounds in distress
17. not a fit (wrong country, no job)
18. says yes but doesn't give details
19. nothing open on the calendar
20. missed their call, asks to rebook

Watch most for made-up stories and claims about other clients. Those slip in the most.

### Step 9. Shadow mode
Connect it to real messages. It writes replies and saves them, but sends nothing. Read a few days of real replies. Fix what's off. Then turn sending on.

### Step 10. Watch it
- A simple status page: chats unanswered over 10 minutes, failed sends, handoffs, bookings.
- Check it every few hours (we automate this and only get a text when something's wrong).
- Weekly: read chats, check booked / showed / bought. Change the prompt only when the data says so.
- After about 200 calls, look at which answers predict who shows up and who buys.

---

## Part 7. Lessons we learned the hard way

- **People said yes and still didn't book.** Five hot leads said yes, zero booked. Fix: two real times in the same reply as the yes, then all details in one message.
- **Typed questions die.** On one account, tap questions got 84 to 97% of people to answer. Typed questions got 27%.
- **The bot asks two questions under push-back** unless the prompt says "one question mark per reply."
- **Wait steps break GoHighLevel.** If a contact sits in a workflow with a wait step, GHL can skip their next message. Put follow-up timers in their own workflow.
- **Check what consent turns on.** In one build, reminder texts only went to people tagged with consent, and unconfirmed calls got auto-cancelled. Bookings with no consent were silently lost. Know your automations before you go live.
- **Never let the bot touch appointment status in your CRM.** Changing a status can re-fire booking workflows and text leads things they shouldn't get. Read every workflow trigger first.

---

## Part 8. Install the skill

The kit has a Claude Code skill that walks you through all of this and helps you build it.

1. Copy the `ai-setter` folder into `~/.claude/skills/` on your computer.
2. Open Claude Code and say: "Use the ai-setter skill. Let's set up my AI setter."
3. It asks you the onboarding questions one at a time, writes your facts file and your prompt, then helps you build, test and go live.

---

## Words you'll see

- **Setter**: the person (or bot) who gets a lead booked on a call.
- **Closer**: the person who runs the sales call.
- **Set**: the moment you invite the lead to the call.
- **Show rate**: how many booked calls actually show up.
- **Shadow mode**: the bot writes replies but sends nothing.
- **Handoff**: the bot passes the chat to a human and stops.
- **Default Reply**: ManyChat's catch-all for typed messages no flow handled.
