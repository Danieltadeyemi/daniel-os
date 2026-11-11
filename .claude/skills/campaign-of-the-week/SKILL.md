---
name: campaign-of-the-week
description: Brand Editor: build Daniel's weekly #CampaignOfTheWeek post from his daily ad reactions, keeping a backlog ahead of Monday.
---
# Campaign of the Week (Brand Editor)

Weekly, Monday post on LinkedIn and X.

## Source
Google Sheet "Best Ad Campaigns 1954 - 2025" (Drive id `1KoxoUoX32O_7qzDKapuwoz-_kOqvowJJUtY51hZRgtE`, owned by Daniel's personal account, shared to work). One tab per year; columns Campaign, Brand, Award, Year, Video Link, Picked, Date Picked. A script picks 3 ads a day and marks Picked + Date Picked.

## Loop (agreed 11 Nov 2026)
The daily ad email goes to Daniel's personal Gmail, which agents can't read, so capture is weekly, not daily.
1. **Thursday shortlist (scheduled, ~2:40pm Lagos):** read the sheet (download as .xlsx; the connector's text view only samples rows) and collect the ads with Date Picked in the last 7 days. Shortlist the 5 strongest that have a watchable link, one line each on why it might make a post. Daniel can pick one **or suggest a different campaign of his own**.
2. **Reaction:** Daniel replies with his pick and a line or two (typed or voice). **His reaction is the core; research supports it.** Never draft without it. Log it in `ContentMachine/vault/campaign-backlog.md`.
3. **Draft:** research context (agency, year, results, why it worked), draft LinkedIn + X for Monday, find the video link for him to download.
4. **No reply by Friday evening:** one gentle nudge; if still nothing, skip the week rather than draft without him.
5. Links Daniel sends with a reaction at any time join the backlog.

## Voice (read before drafting)
- `ContentMachine/context/style-guide.md` then `ContentMachine/context/content-lessons.md` (lessons override the guide).
- Witty, bold, opinionated; strong opening; no em dashes; no hashtags except **#CampaignOfTheWeek**; no clichés or passive voice; check against the humanize-writing skill.
- LinkedIn carries depth; X is punchy. Video posts frame without spoiling and close on "watch till the end".
- Daniel posts and schedules himself. Nothing is posted by Claude.
