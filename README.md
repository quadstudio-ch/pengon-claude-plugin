# Pengon

Pengon is a spam filter for Squarespace contact forms. It lets real messages through and holds spam back. This plugin connects Claude to your Pengon account and adds two ready-made tasks.

## What you can do

- **Check held messages.** Claude reads the messages Pengon held, picks out any that look like a real customer and tells you why. You choose which ones to recover.
- **Weekly summary.** Claude tells you who wrote in the last 7 days, what they want and how much spam was stopped.

You can also ask in your own words, for example "Who wrote to me this week?"

## What you need

A Pengon account with a Squarespace site in it. You can create one at https://app.pengon.dev.

## How to start

1. Install the plugin. In Claude Code, type `/plugin install pengon --marketplace quadstudio-ch/pengon-claude-plugin`.
2. Connect Pengon when Claude asks, and sign in with your Pengon account.
3. Choose what Claude may do. You can untick real messages, recovering, or both.
4. Ask Claude to check your held messages.

In Claude Code, type `/pengon:check-held-messages` or `/pengon:weekly-summary`. You can add the site, for example `/pengon:weekly-summary example.com`.

## What the plugin sends and reads

The plugin contains text files only. It runs no programs on your computer. It talks to one address, `https://api.pengon.dev/mcp`, which belongs to Pengon.

Claude reads your list of sites, your spam totals, your held messages and, if you allow it, your real messages. Those messages include the names, emails, phone numbers and texts your visitors typed. Claude can change one thing: it recovers a held message when you ask for it. Recovering moves the message to your real messages and emails it to you. Claude can't change your settings or plan, or delete anything.

You can disconnect at any time in Pengon under Settings, Connected apps. Our privacy policy is at https://pengon.dev/privacy/.

## Help

Read the guide at https://pengon.dev/help/connect-claude/ or write to hello@pengon.dev.
