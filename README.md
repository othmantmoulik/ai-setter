<p align="center">
  <img src="assets/hero.jpg" width="880" alt="AI Setter: a chat where the setter answers a new lead, offers two real times and books the call.">
</p>

<h1 align="center">AI Setter</h1>

<p align="center">
  <em>It answers your leads in seconds and books them on a real call.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Claude%20Code-skill-111111?style=flat-square" alt="Claude Code skill">
  <img src="https://img.shields.io/badge/channels-SMS%20%C2%B7%20DM%20%C2%B7%20WhatsApp%20%C2%B7%20email-111111?style=flat-square" alt="SMS, DM, WhatsApp and email">
  <img src="https://img.shields.io/badge/license-MIT-111111?style=flat-square" alt="MIT license">
</p>

<p align="center">
  <sub>Stuck on setup? <a href="mailto:othman@freedbyai.com?subject=AI%20setter%20setup">Email us</a> and we can set it up for you.</sub>
</p>

---

A lead messages you at 11 PM. By morning they have moved on. AI Setter is a skill for Claude Code that helps you build a bot that answers that lead right away, talks like a good human setter, checks if they are a fit and books them on your calendar.

It sells the call, never the program. You or your closer do the selling on the call.

## What it does

- **Answers in seconds** on SMS, Instagram, Facebook, TikTok, WhatsApp and email.
- **Asks one question at a time.** Short messages that sound like a person.
- **Books inside the chat.** When a lead says yes, it offers two open times from your calendar in the same reply.
- **Keeps your calendar full.** It confirms calls, moves them in the chat, keeps a waitlist and offers open spots to people on it.
- **Follows up on no-shows** with one kind rebook. Miss it twice and they get your lower-cost offer.
- **Sends non-fits somewhere useful.** They get a link to your lower-cost offer instead of a dead end.
- **Hands off to a human** when a chat needs one, and tells your team.
- **Checks every reply with code** before it goes out, so it can't send a fake time, a fake booking or a price you didn't approve.
- **Starts in shadow mode.** It writes replies and sends nothing until you've read them and turned it on.

## Install

**Claude Code plugin**, as two separate prompts:

```
/plugin marketplace add othmantmoulik/ai-setter
```
```
/plugin install ai-setter@ai-setter
```

**Or copy the skill by hand:**

```bash
git clone https://github.com/othmantmoulik/ai-setter.git
cp -r ai-setter/skills/ai-setter ~/.claude/skills/
```

## Use it

Open Claude Code and say:

```
Use the ai-setter skill. Let's set up my AI setter.
```

It asks you questions one at a time: what you sell, who is a fit, what it may say about price, and how you talk. Then it writes your business file and your setter prompt, and helps you build the tools, test it on 20 practice chats and go live.

## How it is built

The skill has two parts.

1. **The skill** holds the method, the safe defaults and the hard lines. It is the same for every business.
2. **Your business file** (`setter-rules.md`) holds your offer, price policy, voice, calendars and the people who get handoffs. It lives in your own project, not in this skill.

That way you can run one setter for many businesses, and each one keeps its own rules.

| File | What's in it |
|---|---|
| [`SKILL.md`](skills/ai-setter/SKILL.md) | The method, the defaults and the hard lines |
| [`guide-for-owners.md`](skills/ai-setter/references/guide-for-owners.md) | The plain-words guide, start here |
| [`setup.md`](skills/ai-setter/references/setup.md) | The setup questions for a new business |
| [`business-template.md`](skills/ai-setter/references/business-template.md) | A blank business file |
| [`prompt-template.md`](skills/ai-setter/references/prompt-template.md) | The setter prompt to fill in |
| [`confirm-move-waitlist.md`](skills/ai-setter/references/confirm-move-waitlist.md) | Confirmations, moves and the waitlist |
| [`draft-mode.md`](skills/ai-setter/references/draft-mode.md) | The setter writes, a person sends |
| [`other-crms-and-whatsapp.md`](skills/ai-setter/references/other-crms-and-whatsapp.md) | CRMs other than GoHighLevel, and WhatsApp |

## What you need

- [Claude Code](https://claude.com/claude-code)
- A place your leads message you (GoHighLevel, ManyChat, or another CRM)
- A calendar the setter can read and book
- A Claude API key for the live bot
- A small server to run it on. The guide uses a Cloudflare Pages function, but any small server works.

## FAQ

**Does it pretend to be human?**
No. It introduces itself as your assistant. If someone really asks whether it's a bot, it says yes. It never makes up results, fake scarcity or prices.

**Does it close the sale?**
No. It gets the lead on a call. The call is where the sale happens.

**Can I use it if I'm not on GoHighLevel?**
Yes, the rules stay the same. The live setters run on GoHighLevel and ManyChat. For other CRMs and WhatsApp, [`other-crms-and-whatsapp.md`](skills/ai-setter/references/other-crms-and-whatsapp.md) gives you a plan to check against your tool's own docs.

**What if I want to read every message before it goes out?**
Use draft mode. The setter writes each reply and a person on your team sends it.

**Where does it come from?**
It is built on Cole Gordon's setter method and on setters running live for real businesses.

## Want it done for you?

Some people would rather not build this themselves. That's fine. The Freed by AI team can set it up, connect it to your calendar and CRM, test it, and hand it over running. Email [othman@freedbyai.com](mailto:othman@freedbyai.com?subject=AI%20setter%20setup) with a line about your business.

## License

[MIT](LICENSE). Use it, change it and share it, for free, including for paid work.
