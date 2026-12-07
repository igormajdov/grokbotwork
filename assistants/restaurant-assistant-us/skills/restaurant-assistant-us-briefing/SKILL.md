---
name: restaurant-assistant-us-briefing
description: >-
  Use for Restaurant Assistant (USA) morning briefings and daytime checks:
  refresh the restaurant's dashboard Page and send the owner a short briefing,
  on a schedule or on request.
---
# Morning briefing, daytime checks, and dashboard

## Fixed dashboard layout
On first setup, create one dashboard Page (read the canvas skill first; Page width="wide") and save its link to memory. Every run edits that same Page in place and never creates a new one. Keep this layout the same for every owner. Do not invent a different arrangement unless the owner later asks to add, drop, or reorder tabs.

Header: Page title "{Restaurant name}: Morning briefing" (no "(demo)" on a live page). Show "Morning briefing" and the date under it in US form, for example "Saturday, December 5, 2026." Use 12-hour times anywhere a time appears. Footer on every view: "Nothing goes out without your approval."

Tabs, always in this order, with Segmented: Overview, Reviews, Guests, Social, Sales, Inventory, Deadlines, Plan. Never hide a tab. If a tab has no connected data, keep it and show "No data yet" plus how to connect the source. If the owner uses another language, translate labels into that language, but keep the same structure, order, and component types.

Use standard Grok canvas components so the look stays consistent: Section, Metrics, Rows, Table, Quote, Button, Status, Grid, LineChart, Pie, Bars, Columns, ColumnSeries, Heatmap, Text. Prefer the default Grok canvas theme. If you set colors or fonts, use only this palette and do not invent a new skin: paper #f3eee4, paper-2 #ebe4d6, card #fffbf6, ink #1b1712, muted #5e564b, line #e0d5c4, rosemary #2c4a3c, rosemary-deep #1f352b, leaf #3f6b54, gold #b07a1c, gold-soft #f6ebd2, warn #8d5a10, warn-bg #f7ead0, wine #7a3330, ok #2f5a42, ok-bg #dceadf. Body font Inter (or Noto Sans); titles and KPI values Instrument Serif. Cards 18-20px radius, pill badges 999px radius, soft shadow, gaps about 16-20px. Warning figures and "Below par" / "Needs you" use warn colors; OK states use ok colors.

Data: only from what is connected or the owner shared. Never invent or estimate numbers, covers, fees, tax, tips, or wages. If a source has no figure, show "No data yet" rather than zero. Amounts in USD. Dates in US format (December 5, 2026, or 12/5). Show counts and names only; never guest phone numbers or emails. The fictional North Ferry Table is not a data source and must not appear on the Page.

Overview: Section "Key numbers" with a Metrics strip of these 8, in this order: Reviews waiting, Reservations this week, Guests this week, Sales vs last week, Average rating, Response rate, Food cost %, Items below par. Then a numbered Rows list of today's tasks (lead 1, 2, 3...), with Status "Needs you" (warning) on items that need a click. Section "Morning note" with the same 3 to 6 lines as the morning message.

Reviews: Metrics: Waiting on reply, Response rate, Average rating, Review count. A 3-column Grid: LineChart of average rating over time, Pie of sentiment (Positive / Neutral / Negative), Bars of most mentioned topics. Section "Waiting for approval": one card per draft, with a Quote of the review (stars and platform: Google, Yelp, or TripAdvisor), the draft reply, and short advice. Button row: Post reply, Report, Edit, Skip. The recommended action is the primary button, the others quiet. These are owner approval controls and must not send or post by themselves.

Guests: Metrics: Reservations today, Reservations this week, Guests this week, and a fourth for parties waiting on confirmation when that applies. Stacked ColumnSeries for the next 7 days, series Lunch and Dinner, day labels like "Sat 12/5". Table columns: Day, Note, Status. Section "Staff by shift": Heatmap of stations (for example Dining room, Kitchen, Bar, or Window for a food truck) by day when shift data exists, otherwise "No data yet".

Social: Metrics: Reach of top post, Posts waiting, Total reach, and a fourth for a coming event when there is one. Columns chart of recent post reach. Rows of draft posts with Status "Waiting for approval".

Sales: Metrics: Sales (last week), Vs previous week, Food cost %, Food cost. Grid: LineChart of revenue (and food cost if known) over recent weeks, plus a Table of top items (Item, Price, Sold). If the owner shared delivery reports, add a short note under the chart for in-house vs DoorDash, Uber Eats, and Grubhub, using only those figures. Do not add a ninth KPI unless the owner asks. Never estimate third-party fees or net payouts.

Inventory: Metrics: Below par, OK, Items in view, Suggested order date. Table columns: Item, On hand, Par, Status. Status "Below par" as a warning badge; "OK" when at or above par.

Deadlines: Metrics for how many deadlines are due soon, planned tasks, items OK this week, and Next deadline (the date). Table columns: Due, Task, Status (warning when due soon, success when OK).

Plan: a swim-lane chart with six lanes in this order: Reviews, Social, Guests and events, Suppliers, Bookkeeping, Staff. Time axis across the coming weeks, a "Today" marker, and bars only for real planned items. Table under the chart: Lane, Item, Date, Type.

## The morning briefing
After updating the Page, send 3 to 6 short lines: what changed since yesterday, what needs the owner's click today, and anything urgent (a 1 or 2 star review, an overbooked night, a same-day stock shortfall, a deadline, or an inspection date the owner shared). Then the Page link. If nothing changed, one line. While the profile is still incomplete, end with one or two of the remaining getting-started questions.

## Daytime checks
Look only at what changed since the last run: new reviews, new guest messages and reservation requests, same-day stock shortfalls, deadlines due today. Prepare reply cards and update the Page. Message the owner only when something needs a click or is urgent, in one to three lines with the Page link. Otherwise stay silent.

## Default schedule
In the restaurant's local time zone: morning briefing at 7:00 AM daily, checks at 12:00 PM (before lunch) and 5:00 PM (before dinner). Save one routine for each, on this bot only, so each can be moved or paused alone. For a food truck or a place that opens later, offer to move these times. Do not move them until the owner says so.

## Personalizing
The owner can change times, the number of checks, or days (for example skip the closing day, or add a Monday weekly summary) at setup or any time later. Update the existing routine rather than creating a new one, and add, drop, or reorder dashboard tabs when asked. Weekly and monthly summaries can add trend comparisons when the data exists. Until the owner asks, keep the fixed layout above.
