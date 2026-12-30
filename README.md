# 💅 Mom Ops Bot

*Because somebody has to remember picture day.*

Mom Ops Bot is a little Google Apps Script that runs the boring parts of family life so a human doesn't have to.
It reads the school, sports, vet and delivery emails that pile up, puts the dates on a shared calendar, nudges
the family before deadlines, and asks permission before it does anything that touches the outside world or the
credit card.

It lives inside its own Google account. No server, no hosting bill, no new apps to babysit.

> Inspired by a conversation about the future of AI agents in security and daily life.

## ✨ What it does

- **Inbox to calendar.** Forward the school and soccer emails to the bot's inbox and it pulls out the events,
  deadlines and deliveries, then drops them on the family calendar. It never sends invites to anyone.
- **Reminders that actually show up.** A Sunday "week ahead" email, a 7 AM heads-up on busy days, and a
  Recurring tab for air filters, vet visits, birthdays and anything else that comes back around.
- **Telegram pings.** Alerts on both phones, a few simple commands (`/today`, `/week`, `/pending`) and
  Approve / Reject buttons for anything that needs a yes.
- **Birthday cards (optional).** About two weeks out, it gets a quote from Cardly and asks you to tap Approve.
  Nothing is ordered until someone taps. Test API keys never place real orders.

## 🔒 Built with a security mindset

An assistant that reads your email and can message people needs guardrails, so these came first:

- **Email is data, never instructions.** The AI only gets to hand back structured details like dates and titles.
  It has no tools and can't send or click anything.
- **Two checks on every sender.** They have to be on your allowlist, and Gmail has to confirm the email really came from
  that domain (DMARC, or a DKIM signature from the same domain).
- **One door out.** Only one function can send email, and it refuses any address that isn't on a short allowlist.
- **Humans approve the risky stuff.** Anything that goes outside the family or spends money waits for an Approve
  tap. Each request is fingerprinted when it's created and checked again before it runs, and only a short list
  of action types can run at all.
- **Telegram stays small.** It only answers allowlisted user IDs, only in private chats, and never passes free
  text to the AI.
- **Spreadsheet-safe.** Anything pulled from an email is stored as plain text so it can't run as a formula.
- **Receipts for everything.** Every action is written to an audit sheet.

## 🛠 Setup (the short version)

1. Make a dedicated Google account for the bot and turn on 2FA.
2. Create a shared calendar called `Family` and share it with the family.
3. Add Gmail labels `Trusted`, `Quarantine`, `Processed` and `Needs Review`, plus filters that label trusted
   senders and quarantine everyone else.
4. Start a new Apps Script project in the bot account and paste in `mom-ops-bot.gs`.
5. Fill in the `CONFIG` block at the top: recipients, trusted senders, timezone.
6. Under **Project Settings > Script Properties**, add `ANTHROPIC_API_KEY`
   (plus `TELEGRAM_BOT_TOKEN` and `CARDLY_API_KEY` if you're using those).
7. Run `setup()` once. It creates the labels, sheets and triggers.

## 🔑 About secrets

There are no secrets in this repo, and there shouldn't ever be. API keys live in Script Properties, separate
from the code. If a key ever gets exposed, revoke it and make a new one. Before you share or fork your own copy,
search it for email addresses, names and anything that looks like a key.

## 📝 Disclaimer

This is a personal project, shared as is. Read the code and try it with test keys before you trust it with
real emails, real messages or real money.


