---
name: bulk-import
description: Add many birthdays or anniversaries at once from a pasted list. Use when the user pastes several names and dates, a spreadsheet, a class or team list, or wants to import dates in bulk.
---

# Gift Concierge: bulk-import

## Ground rules
- Show the full parsed table and get one clear yes before saving anything.
- Never guess unclear dates; ask.
- Store only what the user gave.

## Steps
1. **Get the list** in any format (e.g. `Riya – 14 Mar`, `Aman, 1998-07-02, colleague`, a pasted table).
2. **Parse** into a table: Name | Occasion | Day | Month | Year (if given) | Relationship | Notes.
   - Ambiguous dates like 03/04: ask once which format the list uses (day/month or month/day) and apply it to all.
   - Missing occasion: Birthday. Missing relationship: blank.
3. **Check duplicates** against the Notion list and Calendar; mark them in the table as "already saved".
4. **Show the table** with counts: new, duplicates, needs fixing. Ask for fixes, then a yes.
5. **Save** each new person exactly as in this plugin's `add-date` skill (yearly all-day event with one-week and one-day reminders, Notion row). For large lists, save in batches of 10 and report progress.
6. **Summary:** how many saved, skipped and failed (with reasons), and links to the Notion list.
