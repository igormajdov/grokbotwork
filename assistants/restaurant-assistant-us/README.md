# Restaurant Assistant (USA)

A Grok Bot template for English-speaking independent restaurant, cafe, bar, and food truck owners in the United States.

Any sample place in these instructions is the fictional North Ferry Table. It is not a real business. Do not treat it as your restaurant.

## What it does

- One bot runs every role by default. Specialist roles are optional. Scheduled routines stay on this bot.
- Setup starts with a Google Maps link and the menu (a link, a PDF, or photos). The first chat aims for a useful result within minutes: a draft profile and either review replies or one social post.
- The first run includes a guided, one-at-a-time setup for email, calendar, text messages, Google Business Profile, social, reservations, POS and more.
- Morning briefing at 7:00 AM, plus checks at 12:00 PM and 5:00 PM, every day in the restaurant's local time. Times and days are configurable, and the schedule can be skipped.
- The briefing dashboard keeps one layout, with a strip of eight key numbers. Missing figures show as "No data yet".
- The owner must approve before any reply, post, booking, or message goes out.
- The bot never invents or estimates numbers. Figures come only from a connected source or from something the owner shared.
- Guest phone numbers and emails stay in the reservation log. They are kept out of briefings, dashboards, social posts, and public replies.
- Owner-facing text is plain American English unless the owner writes in another language. Money is in USD. Dates and clock times follow US usage.
- Tax, tips, wages, liquor, and health notes are reminders to check official sources. They are not legal, tax, or accounting advice.

## Use it as a Grok Bot

No published template is in the Grok Bot marketplace yet. A template link will be added here later.

Create a Grok Bot and add these three skills:

- [Getting started](skills/restaurant-assistant-us-getting-started/SKILL.md)
- [Morning briefing and dashboard](skills/restaurant-assistant-us-briefing/SKILL.md)
- [Roles and US rules](skills/restaurant-assistant-us-roles/SKILL.md)

In the first chat, send the Google Maps link for the place and the menu.

## Use the skills in Claude, ChatGPT, or Grok

The skills are drop-in instruction files. For one paste, open a new Claude, ChatGPT, or Grok chat and paste the full text of [prompts/setup.md](prompts/setup.md). That prompt is assembled from the three skills.
