# Confirm, move and waitlist (add after the setter books calls)

Booked calls that nobody confirms waste the calendar. These four parts fix it. Build them after booking works, shadow first, live only on the user's yes.

## 1. Pick the channel for every message
Each automatic message goes on the best channel that can reach the lead right now. Check in this order:

| Channel | When it is allowed | Notes |
|---|---|---|
| Instagram or Facebook DM | Only within 24 hours of the lead's last message (Meta rule) | Best: it is where the chat happened. Send just under 23.5 hours to be safe. |
| WhatsApp | Free text only within 24 hours of the lead's last message. After that, only a template Meta approved first | Needs a WhatsApp Business number connected to the CRM. |
| SMS | Only with text consent and a registered number (US: A2P 10DLC, about a week to approve) | A lead who texted you first already said yes to texts. Never ask for consent over SMS. |
| Email | Always, once you have their email | The fallback. Put one-tap buttons in it (see 3). |

Rules: one message per step, on one channel (the first that works), not all of them at once. Quiet hours 9 PM to 7:30 AM in the lead's own time zone for every message we start. The confirmation right after a booking and replies to the lead go out any hour. If no channel can reach them, skip the step, and never release a call on a step that didn't go out.

## 2. Confirm or free the spot
**Default: keep unconfirmed calls, with bumps** (Cole: "we'd rather have a BOOKING, than nothing"). The release steps below (the 6 PM warning and the 8 PM cancel) run only where the business file chose "release". With the default, the 10 AM ask stays, the 6 PM text becomes one more friendly bump with no warning, and nothing is cancelled.

Times are in the lead's time zone. Change the hours per business.
- **Booked before 5 PM the day before the call:**
  - 10 AM the day before: "does [day, time] still work for you?"
  - 6 PM (release only): "I'll hold it until 8 PM tonight, then free it for someone on the waitlist. Want to keep it?"
  - 8 PM (release only): still no yes, so cancel the call quietly (CRM notices off), send one kind message ("no stress, reply and I'll find you a new time"), alert the owner, and give the time to the waitlist.
- **Booked later (same day or the evening before):** one friendly check 3 hours before. Never released.
- **A yes is any of these:** the lead says so in the chat (tool `confirm_call`), taps the Confirm button in the email, or the owner confirms it in the CRM.
- **Never release when:** the lead wrote back but didn't clearly say yes (alert the owner instead), the ask or the warning didn't go out, the call is under 3 hours away, or a person took over the chat.
- A step more than 20 minutes late is skipped, never sent late.

## 3. One-tap email buttons
- "Yes, I'll be there" and "Book this time" links are signed (HMAC with a server secret), so nobody can fake one.
- Email apps open every link to scan it. So opening the link only shows a page with the button. The action happens only when the person taps that button (a POST), never on the GET.

## 4. Move and cancel in the chat
- Move: `get_open_times` (works for a booked lead: these are times to move to), offer 2, then `move_call` with their pick. Cancel: check they don't want to move it instead (once), then `cancel_call`.
- Say "moved" or "cancelled" only after the tool returns ok. A code guard blocks those words otherwise.
- Write to the CRM with its own notices off (GHL: `toNotify: false`), after reading every workflow that change can fire.
- Keep the reschedule link as the backup when the tool fails.

## 5. Waitlist refill
- Calendar full: say so in one line, take their email and the times that work, `join_waitlist`. Never send a booking link to a full calendar.
- Only qualified leads get offers. Not-fits stay on the list only.
- When a time opens (released, cancelled or moved, in the next 48 hours): offer it to up to 3 waitlist people from the last 7 days, newest first. Check the calendar still shows it open right before each offer.
- In the chat: the time goes into the setter's "offered" list, so a yes books it with `book_call`. By email: a "Book this time" button.
- No daily cap. Never send the same kind of message again (another offer, nudge or bump) until the lead replies. Keep the time of the last message of each kind per lead and check it before every send. Call reminders come from the CRM's own workflows and are never counted or blocked.

## 6. Messages
The setter writes each message itself, in the flow of that chat and in the lead's language, told only the goal of the step. Keep a plain backup line for each step so a step is never lost when the model fails. Run every message through the same guards as replies.

## 7. Switches
Three switches: confirm steps, waitlist offers (off / shadow / live) and in-chat moves (off / live). Shadow writes every message it would send and changes nothing. The user reads them, then says go.

Worked examples: one live setter does this over DM + email (2026-12-09), another over SMS + email. Each business file says which.
