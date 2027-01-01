# Mom Ops Bot

School, sports, vet, deliveries, birthdays. Mom Ops Bot reads the family email, puts the dates on a shared calendar, and reminds people before it's too late.

It's an incident responder's take on running a household: assume every email is hostile, log everything, and never let the AI near the credit card.

## What it does

- **Inbox to calendar.** Forward it an email and it pulls out the events, deadlines and deliveries. It never sends invites to anyone.
- **Reminders.** A week-ahead email on Sunday, a 7 AM heads-up on busy days, and a tab for things that come back around, like air filters and vet visits.
- **Telegram.** Alerts on both phones, a few commands (`/today`, `/week`, `/pending`), and Approve or Reject buttons for anything that needs a yes.
- **Birthday cards (optional).** Two weeks ahead, it gets a quote from Cardly and asks. Nothing is ordered until someone taps Approve.

It runs in Google Apps Script, inside its own Google account. No server, no hosting bill, and no new app for anyone to ignore.

## Security

A bot that reads your email and can message people deserves the same suspicion as any other new hire.

| Risk | What stops it |
|---|---|
| **A malicious email gives the AI orders** | The AI can only hand back details, like dates and titles. It has no tools, and can't click, send or spend |
| **Someone fakes a trusted sender** | The sender has to be on your list, and Gmail has to confirm the email really came from that domain |
| **It emails the wrong person** | Everyday email goes through one function that refuses any address not on a short list |
| **It does something expensive** | Anything that leaves the family or costs money waits for a human to tap Approve. Requests expire after 24 hours |
| **A request is changed after it's made** | Each one is fingerprinted, and checked again before it runs |
| **A stranger finds the Telegram bot** | It only answers people on the list, in private chats, and ignores everyone else |
| **A spreadsheet formula hides in an email** | Text from emails is stored as plain text |

Every action goes in an audit sheet.

## Set it up

1. Make a separate Google account for the bot, and turn on 2-step verification.
2. Create a calendar called `Family` and share it with the family.
3. Add the Gmail labels `Trusted`, `Quarantine`, `Processed` and `Needs Review`. Add filters that label trusted senders and quarantine everyone else.
4. Start a new Apps Script project in the bot's account, and paste in `mom-ops-bot.gs`.
5. Fill in `CONFIG` at the top: who gets email, trusted senders and your time zone.
6. In **Project Settings**, under **Script Properties**, add `ANTHROPIC_API_KEY`. Add `TELEGRAM_BOT_TOKEN` and `CARDLY_API_KEY` if you're using them.
7. Run `setup()` once.

## Keep your keys out of it

Keys live in Script Properties, never in the code. Before you share your copy, search it for email addresses, names and anything that looks like a key. If one gets out, revoke it and make a new one.

## Limits

- It's a personal project. Try it with test keys before you trust it with real messages or real money.
- The AI can misread a date. The calendar is only as good as the email it came from.
- Someone can tap Approve without reading. No bot can fix that one.


The text of each email it processes goes to Anthropic so the AI can find the dates. Don't forward anything you wouldn't want sent there.

## License

[MIT](LICENSE). To report a security problem, see [SECURITY.md](SECURITY.md).

I built this because the threat model for picture day is worse than people think.
