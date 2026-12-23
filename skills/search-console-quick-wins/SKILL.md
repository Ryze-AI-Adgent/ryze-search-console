---
name: search-console-quick-wins
description: 'Finds queries in Search Console that already get many impressions but few clicks for their position, and queries just below the top results, then suggests new titles, descriptions and content fixes with estimated extra clicks. Use when asked "which queries can get more clicks", "low CTR pages in Search Console", "what titles should I rewrite" or "striking distance keywords". For falling clicks use search-console-traffic-drop.'
---

# Search Console quick wins

The user gets two short lists, results seen but not clicked and results close to the top, each with the page to edit and an estimate of extra clicks.

## Before you start

- Ask for the brand names, which are left out, and about a drop or URL change in the last two months. If there was one, run `search-console-traffic-drop` first.
- Dates: the current period is 28 days ending three days before today. The previous period is the 28 days before it. State the exact dates.
- This skill reads and suggests. The user changes titles and texts on the site.

## Get the data

**Live data (preferred).**

1. Call `ryze_list_connections`. With several workspaces, call `ryze_list_workspaces`, ask which one and pass it as `workspace` in every call.
2. If Search Console is not connected, call `ryze_create_connection_link` with provider `google_search_console` and share the link, or offer files. If a tool asks for a plan, say so once and offer files.
3. Call `gsc_list_sites` and ask which property if there are several.
4. Call `gsc_get_search_performance` with `dimensions: ["query"]`, `limit: 1000`, for each period.
5. Call it with `["query","page"]`, `limit: 1000`, for the current period, to find the page behind each query.
6. For each query on the shortlist (up to 10), call it with `["query","device"]`, `query_contains` and `limit: 1000`. Keep exact matches only.

Rows come with the most clicks first, at most 1,000 per call, with no next page. Queries with many impressions and few clicks can fall off the end, and this skill looks for exactly those. So repeat step 4 with `page_contains` for each important folder, also when `incomplete` is true. A missing row is not a zero.

**From files.** Performance report, Web search, two 28-day periods compared: the Queries table with clicks, impressions, CTR and position. For the page behind a query, filter by that query and export the Pages table.

The server does not return page titles. Open the shortlisted pages if you can, or ask the user to paste title and description.

## Checks

The limits below are rules of thumb. CTR = clicks divided by impressions.

1. **Clean the list.** Leave out brand queries and queries with fewer than 100 impressions.
2. **Set the site's own yardstick.** Group the rest by average position: 1 to 3, 3.1 to 6, 6.1 to 10, 10.1 to 15. Find the median CTR of each group with at least three queries. Do not judge a group with fewer. Never use CTR tables from other sites.
3. **Keep steady queries.** Set aside queries whose position moved by more than 1.0 between the periods: they need a diagnosis first.
4. **Seen but not clicked.** Flag steady queries with 1,000 or more impressions and a CTR at or below half of the group median. Extra clicks in 28 days = impressions x median CTR minus clicks now.
   - Does the title contain what the person searched for, and does it describe this page?
   - Is the CTR low on one device only? Then check that device first.
   - Do ads, shopping, video or an AI answer sit above the result? Search Console does not show this, so ask the user to search the query. If yes, a new title may help less.
5. **Close to the top.** Flag steady queries with 1,000 or more impressions and a position from 8.1 to 15. Extra clicks if the page reached positions 3.1 to 6 = impressions x median CTR of that group minus clicks now. With no median, leave the estimate blank. Suggest a section that answers the query, its words in a heading, and internal links from strong pages. A new title changes clicks, not position.
6. **Right page?** If the wrong page ranks, or two pages share the query, use `search-console-cannibalization` before rewriting anything.

## Output

Two or three sentences first: how many wins, about how many clicks, what to edit first. Then one table per list, most extra clicks first:

| Query | Page | Position | Impressions | CTR now | Site median | Extra clicks, about |
|---|---|---|---|---|---|---|

For each page in the first list, add the current title, a new title (aim for 50 to 60 characters, a rule of thumb) and a new description. Use only facts from the page. Do not add the estimates of the two lists together.

End with up to three edits to make now, and what was left out and why. Suggest checking CTR at the same position two to four weeks later.

## Limits

- Extra clicks are estimates from the site's own numbers, not a promise.
- Google may show a different title than the one on the page.
- Position is an average over all impressions. Check `["query","country"]` when the site serves several countries.
- On small sites few queries reach 1,000 impressions. Use three months, or say the data is too small.
- Search volume and competitor keywords are not in Search Console.
