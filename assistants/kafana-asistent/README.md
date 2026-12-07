# Konoba/Kafana Asistent

A Grok Bot template for small cafes and restaurants in Serbia, Bosnia and Herzegovina, Montenegro, and Croatia.

## Ukratko

Zdravo! Konoba/Kafana Asistent pomaže malim kafićima i restoranima. Uobičajeno je to jedan bot koji radi sve uloge, a posebne uloge možete uključiti ako ih želite. Za početak su dovoljni link lokala na Google mapama i meni. Svako jutro u 7:00 stiže kratak pregled, a u 12:00 i 17:00 kratke kontrole, u lokalnoj vremenskoj zoni. Sate i dane možete podesiti. Tekst za vlasnika je na lokalnom jeziku. Ništa se ne šalje i ne objavljuje dok vlasnik ne klikne. Bot ne izmišlja brojeve. Telefon i email gosta ne ulaze u preglede, objave ni javne odgovore.

## What it does

- One bot runs every role by default. Specialist roles are optional. Scheduled routines stay on this bot.
- Setup starts with a Google Maps link and the menu (a link, a PDF, or photos). A website or Instagram profile can wait.
- Morning briefing at 7:00, plus checks at 12:00 and 17:00, every day in the restaurant's local time. Times and days are configurable, and the schedule can be skipped.
- Text for the owner (chat, cards, briefings, and dashboard labels) is in the owner's language. Before the owner writes, that is the local language in Latin script.
- The owner must click before any reply, post, or message goes out.
- The bot never invents numbers. Figures come only from a connected source or from something the owner shared.
- Guest phone numbers and emails stay in the reservation log. They are kept out of briefings, dashboards, social posts, and public replies.

## Install as a Grok Bot

Use the published template:

[Konoba/Kafana Asistent template](https://x.ai/bot/ZUsb_eUmX-LfUCbzsJcCS)

Open the link and add the bot from that page. In the first chat, send the Google Maps link for the place and the menu.

## Use the skills in Claude, ChatGPT, or Grok

The skills are drop-in instruction files:

- [Getting started](skills/kafana-asistent-getting-started/SKILL.md)
- [Morning briefing and dashboard](skills/kafana-asistent-briefing/SKILL.md)
- [Roles and regional rules](skills/kafana-asistent-roles/SKILL.md)

For one paste, open a new Claude, ChatGPT, or Grok chat and paste the full text of [prompts/setup.md](prompts/setup.md). That prompt is assembled from the three skills.

## Demo briefing

Sample morning briefing:

[Jutarnji pregled demo](https://ruzmarin-trebinje-jutarnji-pregled-demo-rtw6.pages.grok.bot/)
