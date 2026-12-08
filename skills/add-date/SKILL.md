---
name: add-date
description: Save a person's birthday, anniversary or other yearly date with reminders. Use when the user wants to remember, save or add a birthday, anniversary, work anniversary or special date for someone.
---

# Gift Concierge: add-date

## Ground rules
- Ask at most 4 questions, with defaults.
- One preview and a clear yes before writing to Calendar or Notion.
- Store only what the user types, only in their own Calendar and Notion. Suggest keeping sensitive details out of notes.
- If a connector is missing, keep a simple list in the chat and offer to save it later.
- End with a summary with links.

## Notion people list
Database name: **Gift Concierge – People**. If it doesn't exist, offer to create it (where: a new top-level page by default) with:

| Property | Type | Notes |
|---|---|---|
| Name | Title | |
| Relationship | Select | friend, family, partner, colleague, other |
| Occasion | Select | Birthday, Anniversary, Work anniversary, Other |
| Date | Date | Use the real date if the year is known; otherwise the next upcoming date |
| Year known | Checkbox | |
| Email | Email | Optional, for ready-to-send emails |
| Interests | Text | |
| Past gifts | Text | |
| Notes | Text | |
| Last celebrated | Date | |

## Steps
1. **Ask** (skip what's given): name, occasion [Birthday], date (day and month; year optional), relationship. Optional in the same message: interests, email.
2. **Check duplicates.** Search the Notion list and Calendar for the same name and occasion. If found, show it and ask: update, keep both, or cancel.
3. **Preview:**
   - Calendar: all-day event `🎂 <Name>'s birthday` (use 💍 for anniversaries, 🎉 for work anniversaries and others), repeating **every year**, reminders **one week before at 9:00 AM** and **one day before at 9:00 AM** (for an all-day event, reminders count back from midnight, so that is 9540 and 900 minutes before; without a time the reminder fires at midnight). All-day events avoid time-zone problems.
   - Notion: the new row.
4. **Save on yes.**
   - Unknown birth year: save day and month only; never guess an age.
   - 29 February: ask whether to celebrate on 28 February or 1 March in other years, and set the yearly event on that date with a note.
   - If the Calendar connector can't create events (read-only), say so plainly and offer an `.ics` file with a yearly all-day event (RRULE:FREQ=YEARLY) and the two reminders, for the user to import.
5. **Summary:** what was saved, links, and "Run /gift-concierge:this-week any time to see what's coming."
