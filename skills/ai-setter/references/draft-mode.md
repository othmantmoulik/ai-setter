# Draft mode: the setter writes, a person sends

Use it where a wrong reply costs more than a slow one (coaching clients asking about injuries, health or plans; a new business in its first weeks; any channel a business marks high risk). Worked example: a coaching-reply bot built 2026-11-30 to 12-03 for a coach's client app (Trainerize). The business file names where it lives.

## How it works
1. **Read:** the platform sends each new message to a webhook. Store it, answer 200 at once, process on a 1-minute timer, oldest first, each event claimed once.
2. **Screen first, in code:** topics a person must answer skip the model and go straight to the inbox as a handoff (pain, injury, medical, low mood, billing, cancel, complaints, plan changes, photos and videos, anything time sensitive like "at the gym now").
3. **Draft:** the model writes in the owner's voice from the facts file and the client's own data (only data the API really returns). Then the code guards from SKILL.md run.
4. **Review inbox:** a phone-friendly page with each draft and two buttons: **Send** and **Fix it** (an edit box filled with the draft). A banner shows the mode.
5. **Send safely:** only one file can post. Each draft is claimed once, so a double tap can't send twice. If the client wrote again, refuse ("He wrote again. Refresh."). A timeout marks the draft "check the chat", never resent. Every attempt is logged.
6. **Learn:** every edit is saved next to the draft as training data. Review edits weekly. Rules the owner keeps changing go into the facts file.
7. **Alerts:** web push from the inbox (added to the home screen) for handoffs, photos and videos, and time-sensitive messages.

## Modes
| Mode | Who sends |
|---|---|
| Drafts only | Nobody; the owner reads drafts |
| You send | The owner, one tap per draft |
| Automatic | The setter. Turn on per topic only after edits are rare, with the owner's GO |

Start in "Drafts only", prove one real send to a test thread, then "You send". The trade-off: no 8-second reply while a person sends.
