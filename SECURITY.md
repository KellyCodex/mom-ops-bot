# Security

## Report a problem

Please don't open a public issue for a security problem. On this repo's **Security** tab, choose **Report a vulnerability**.

These count as security problems:

- An email from someone who isn't on the trusted list was acted on
- An email got the AI to do something other than hand back details
- Something was sent or ordered without a person tapping Approve
- The bot answered someone on Telegram who isn't on the list

Never include real family emails, names, addresses or keys in a report. A made-up example works.

## What it can reach

- **Google:** the Gmail, Calendar and Sheets of the account it runs in. Give it its own account, not your personal one.
- **Anthropic:** gets the text of each email it processes.
- **Telegram:** gets alerts and approval requests.
- **Cardly (optional):** gets the name and address for a birthday card.
- Keys belong in **Script Properties**, never in the code.

## If a key leaks

Replace it at the service first: Anthropic, Telegram or Cardly. Then update Script Properties. Deleting it from a file or from GitHub isn't enough, because someone may already have a copy.
