---
name: celebrate
description: Prepare a personal birthday or anniversary wish for one person, with message options, a Canva card and a ready-to-send email. Use when the user wants to wish someone, write a birthday message, make a card, or celebrate a person's special day.
---

# Gift Concierge: celebrate

## Ground rules
- Ask at most 4 questions, with defaults.
- **Never send anything.** Prepare and preview only; the user sends it.
- Don't assume the relationship tone. Ask.
- If a connector is missing, still deliver the message as text.
- End with a summary with links.

## Steps
1. **Pick the person** from the Notion "Gift Concierge – People" list, or take a typed name. Show what's known (relationship, interests, past gifts, notes).
2. **Ask for 2 personal details:** a shared memory, and something they love or are going through [use Notion notes if the user says "use what you have"]. Ask the relationship tone if not recorded.
3. **Write three message options:** warm, funny, formal. Each 2 to 4 sentences and using both details. If they read generic, ask one more detail and rewrite. Let the user pick and edit.
4. **Card (optional, needs Canva).** Offer a card with the chosen message. Ask style [match the tone] and format [square 1080 × 1080 for messaging apps]. Create it on yes and share the link.
5. **Email (optional).** Preview subject and body. Then give:
   - the email text in a copyable block, and
   - a ready-to-send link: `mailto:<email>?subject=<url-encoded subject>&body=<url-encoded body>`, using the email from Notion or one the user gives.
   Keep the body short enough for the link to work (under about 1,500 characters once encoded); if it's longer, give only the copyable text.
   If an email connector that can create drafts is connected in this session, offer to create a draft instead, after the preview and a yes. Say clearly it is a draft and the user must send it.
6. **Update Notion (on yes):** set Last celebrated to today and add a line to Notes or Past gifts with what was sent.
7. **Summary:** chosen message, card link, email status, Notion update.
