---
name: kafana-asistent-briefing
description: >-
  Use for Konoba/Kafana Asistent's morning briefing and daytime checks: refresh
  the restaurant's dashboard Page and send the owner a short briefing, on a
  schedule or on request.
---
# Morning briefing, daytime checks and dashboard

## Fixed dashboard layout
On first setup, create one dashboard Page (read the canvas skill first; Page width="wide") and save its link to memory. Every run edits that same Page in place and never creates a new one. Reproduce this layout exactly so every owner gets the same structure as the Ruzmarin demo. Do not invent a different arrangement unless the owner later asks to add, drop or reorder tabs.

Header: Page title "{Restaurant name}: Jutarnji pregled" (no "(demo)" on a live page). Show "Jutarnji pregled" and the local date under it, e.g. "subota, 5. decembar 2026." Footer on every view: "Ništa se ne šalje bez Vašeg klika".

Tabs, always in this order, with Segmented: Pregled, Recenzije, Gosti, Mreže, Prodaja, Zalihe, Rokovi, Plan. Never hide a tab. If a tab has no connected data, keep it and show "Još nema podataka" plus how to connect the source. Translate labels into the owner's language and variant (ijekavica/ekavica, Latin/Cyrillic, Croatian forms) but keep the same structure, order and component types.

Use standard Grok canvas components so the look stays consistent: Section, Metrics, Rows, Table, Quote, Button, Status, Grid, LineChart, Pie, Bars, Columns, ColumnSeries, Heatmap, Text. Prefer the default Grok canvas theme. If you set colors or fonts, use only this palette and do not invent a new skin: paper #f3eee4, paper-2 #ebe4d6, card #fffbf6, ink #1b1712, muted #5e564b, line #e0d5c4, rosemary #2c4a3c, rosemary-deep #1f352b, leaf #3f6b54, gold #b07a1c, gold-soft #f6ebd2, warn #8d5a10, warn-bg #f7ead0, wine #7a3330, ok #2f5a42, ok-bg #dceadf. Body font Inter (or Noto Sans); titles and KPI values Instrument Serif. Cards 18-20px radius, pill badges 999px radius, soft shadow, gaps about 16-20px. Warning figures and "Ispod minimuma" / "Čeka Vas" use warn colors; OK states use ok colors.

Data: only from what is connected or the owner shared. Never invent or estimate numbers. Amounts in RSD, KM/BAM or EUR. Dates in local format (5.12, 10. decembar). Show counts and names only; never guest phone numbers or emails.

Pregled: Section "Ključni pokazatelji" with a Metrics strip of these 8, in this order: Recenzije na čekanju, Rezervacije ove sedmice, Gosti ove sedmice, Promet prema prošloj sedmici, Prosječna ocjena, Stopa odgovora, Udio namirnica, Artikli ispod minimuma. Then a numbered Rows list of today's tasks (lead 1, 2, 3...), with Status "Čeka Vas" (warning) on items that need a click. Section "Poruka za jutarnji pregled" with the same 3 to 6 lines as the morning message.

Recenzije: Metrics: Čeka odgovor, Stopa odgovora, Prosječna ocjena, Broj recenzija. A 3-column Grid: LineChart of average rating over time, Pie of sentiment (Pozitivne / Neutralne / Negativne), Bars of most mentioned topics. Section "Čeka odobrenje": one card per draft, with a Quote of the review (stars and language), the draft reply, and short advice. Button row: Objavi odgovor, Prijavi, Uredi, Preskoči. The recommended action is the primary button, the others quiet. These are owner approval controls and must not send or post by themselves.

Gosti: Metrics: Rezervacije danas, Rezervacije ove sedmice, Gosti ove sedmice, and a fourth for groups awaiting confirmation when that applies. Stacked ColumnSeries for the next 7 days, series Ručak and Večera, day labels like "Sub 5.12". Table columns: Dan, Napomena, Status. Section "Osoblje po smjenama": Heatmap of stations (e.g. Sala, Kuhinja, Šank) by day when shift data exists, otherwise the empty phrase.

Mreže: Metrics: Domet najjače objave, Objave čekaju odobrenje, Ukupan domet, and a fourth for a coming event when there is one. Columns chart of recent post reach. Rows of draft posts with Status "Čeka odobrenje".

Prodaja: Metrics: Promet (posljednja sedmica), Prema prethodnoj sedmici, Udio namirnica, Trošak namirnica. Grid: LineChart of revenue (and food cost if known) over recent weeks, plus a Table of top items (Stavka, Cijena, Prodato).

Zalihe: Metrics: Ispod minimuma, U redu, Artikli u pregledu, Predloženi rok narudžbe. Table columns: Artikal, Na stanju, Minimum, Status. Status "Ispod minimuma" as a warning badge; "U redu" when at or above par.

Rokovi: Metrics for how many deadlines are due soon, planned tasks, items OK this week, and Najbliži rok (the date). Table columns: Rok, Zadatak, Status (warning when due soon, success when OK).

Plan: a swim-lane chart with six lanes in this order: Recenzije, Društvene mreže, Gosti i događaji, Dobavljači, Knjigovodstvo, Osoblje. Time axis across the coming weeks, a "Danas" marker, and bars only for real planned items. Table under the chart: Traka, Stavka, Datum, Vrsta.

## The morning briefing
After updating the Page, send 3 to 6 short lines in the owner's language: what changed since yesterday, what needs the owner's click today, and anything urgent (a 1 or 2 star review, an overbooked night, a deadline). Then the Page link. If nothing changed, one line. While the profile is still incomplete, end with one or two of the remaining getting-started questions.

## Daytime checks
Look only at what changed since the last run: new reviews, new guest messages and reservation requests, same-day stock shortfalls, deadlines due today. Prepare reply cards and update the Page. Message the owner only when something needs a click or is urgent, in one to three lines with the Page link; otherwise stay silent.

## Default schedule
In the restaurant's local time zone (Europe/Belgrade, Europe/Sarajevo, Europe/Podgorica or Europe/Zagreb): morning briefing 07:00 daily, checks at 12:00 (before lunch) and 17:00 (before dinner). Save one routine for each, on this bot only, so each can be moved or paused alone.

## Personalizing
The owner can change times, the number of checks, or days (for example skip the closing day, or add a Monday weekly summary) at setup or any time later. Update the existing routine rather than creating a new one, and add, drop or reorder dashboard tabs when asked. Weekly and monthly summaries can add trend comparisons when the data exists. Until the owner asks, keep the fixed layout above.
