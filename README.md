# Birthday & Gift Concierge

Never miss a date. A personal message, card and email ready when it matters.

**For:** anyone with friends and family, team leads, class representatives and event organisers.

## What it does
- Saves important dates as yearly all-day Calendar events, with reminders a week and a day before.
- Keeps a simple people list in your own Notion: relationship, interests, past gifts, notes.
- Writes messages in three tones (warm, funny, formal), personalised with details you give.
- Makes a card in Canva.
- Prepares the email for you: text to copy, plus a link that opens a ready-to-send email in your mail app. It never sends anything itself.
- Suggests gift ideas by interest and budget. Ideas only: no buying.

## Skills
| Skill | What it does |
|---|---|
| `/gift-concierge:add-date` | Save a person and date |
| `/gift-concierge:bulk-import` | Add many dates from a pasted list |
| `/gift-concierge:this-week` | What's coming in the next 14 days |
| `/gift-concierge:celebrate` | Message, card and email for one person |
| `/gift-concierge:gift-ideas` | Ideas by interest and budget |

## Apps it uses
| App | Needed? | Used for |
|---|---|---|
| Google Calendar | Needed | Yearly dates and reminders |
| Notion | Recommended | People list |
| Canva | Optional | Cards |
| Your email app | Optional | Opens the prepared email for you to send |

You sign in to each app yourself. This plugin never sees your passwords. If your Calendar connection can't create events, the plugin offers an `.ics` file to import instead.

## Connecting Google Calendar
Google Calendar is not bundled in this plugin, because Google's calendar server only accepts sign-ins through apps it already knows. Use Claude's own Google Calendar connector instead:
- **claude.ai or Cowork:** Settings → Connectors → Google Calendar → Connect, and allow it to see and edit your events.
- **Claude Code:** connectors added in your claude.ai account appear automatically (run `/mcp` to check).

Without a Calendar connection, the plugin gives you an `.ics` file to import into any calendar app.

## Install
**Claude Code**
```
/plugin marketplace add Manshi-12/gift-concierge
/plugin install gift-concierge@manshi-gift-concierge
```

**claude.ai, Claude desktop or Cowork:** open **Customize → Plugins → Add → Add marketplace**, enter `Manshi-12/gift-concierge`, then add **gift-concierge**.

Then connect the apps listed above when Claude asks.

**Local testing (developers)**
```
claude --plugin-dir ./gift-concierge
```

## Limits
- It acts when you run it; it does not run in the background. Your Calendar reminders give the nudge, and `/gift-concierge:this-week` is the habit.
- It never sends messages or emails for you.

## Support
Open an issue in this repository: https://github.com/Manshi-12/gift-concierge/issues

## Privacy
See [PRIVACY.md](PRIVACY.md).
