---
name: this-week
description: Show upcoming birthdays, anniversaries and special dates. Use when the user asks who has a birthday soon, what's coming up, upcoming dates, or "this week".
---

# Gift Concierge: this-week

## Steps
1. **Look ahead 14 days** (or the period the user asks for). Read events from Calendar whose titles start with 🎂, 💍 or 🎉, and rows from the Notion "Gift Concierge – People" list whose next occurrence falls in the period.
   - Without Calendar, use Notion; without either, ask the user to paste their list.
2. **Show a short list,** soonest first:
   `Fri 12 Dec – 🎂 Riya (friend) – turns 26 – loves: pottery, chai – last celebrated: 2025`
   - Show age only if the year is known.
   - Flag anything today or tomorrow at the top.
3. **Offer next steps** for each: celebrate now (`/gift-concierge:celebrate`), gift ideas (`/gift-concierge:gift-ideas`), or remind me later.
4. **Nothing coming up:** say so and show the next date after the period.
