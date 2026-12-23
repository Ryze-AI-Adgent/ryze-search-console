---
name: search-console-traffic-drop
description: 'Organic traffic drop analysis with Ryze AI: find when Google clicks fell, which queries and pages lost traffic and the possible cause, with Search Console and Google Analytics data. Use when asked "why did my organic traffic drop", "my Google clicks are down", "which pages lost traffic" or "did an update hit my site". For missing pages without a drop use search-console-indexing-check.'
---

# Search Console traffic drop

The user gets the start date, the lost clicks, the queries and pages behind them, and a possible cause to test.

## Before you start

- Ask for the brand names and what changed on the site in the last two months (releases, URLs, titles, robots.txt, noindex). Start with the data meanwhile.
- End every period three days before today: the newest data arrives late. State the exact dates.
- This skill changes nothing.

## Get the data

**Live data (preferred).**

1. Call `ryze_list_connections`. With several workspaces, call `ryze_list_workspaces`, ask which one and pass it as `workspace` in every call.
2. If Search Console is not connected, call `ryze_create_connection_link` with provider `google_search_console` and share the link, or offer files. If a tool asks for a plan, say so once and offer files.
3. Call `gsc_list_sites` and ask which property if there are several.
4. Call `gsc_get_search_performance` with `dimensions: ["date"]`, last 84 days (more for older drops), `limit: 1000`. Find the start date with check 2.
5. Set two equal windows. **After** begins on the start date and covers whole weeks, up to 28 days. **Before** is the same number of days before it. With no clear start date, compare the last 28 days with the 28 before.
6. For both windows call it with no dimensions, `["query"]`, `["page"]`, `["device"]` and `["country"]`, `limit: 1000`.
7. For the three biggest losing queries, call it with `["query","page"]` and `query_contains`, to see if another page took over.
8. Call `gsc_inspect_url` for at most 10 losing pages. One URL per call, and Google limits calls per day.
9. If Google Analytics is connected, call `ga4_list_properties`, then `ga4_get_traffic_by_channel` for both windows.

If `incomplete` is true, repeat with `page_contains` per folder. A missing row is not a zero: confirm it with `query_contains` or `page_contains`.

**From files.** Performance report: the Dates table for 12 weeks, then Queries and Pages with two periods compared. Analytics sessions are optional.

## Checks

1. **Is it real?** If everything falls on the same one or two days and comes back, suspect a reporting error and check Google's data anomalies page. For seasonal sites, pull the same weeks last year, or write "season not checked".
2. **Start date.** Compare each day with the average of the same weekday in the four weeks before. The start is the first day at 85% or less, if six of the next seven days are too (rule of thumb).
3. **Size.** Clicks lost per week = (average daily clicks before minus average daily clicks after) x 7. Say "about".
4. **Shown less or clicked less?** Part from impressions = change in impressions x old CTR. Part from click rate = new impressions x change in CTR. Name the larger part.
5. **Queries.** Keep the biggest losers that make up 80% of all losses. Use the first match (rules of thumb):
   - impressions went to zero: dropped out;
   - position worse by 1.0 or more: lost rankings;
   - position within 0.5, impressions within 10%, CTR down by 15% or more: clicked less;
   - impressions down 20% or more, position within 1.0: shown less;
   - none of these: mixed.
6. **Pages.** Look for a shared folder, new URLs with the same ending as falling ones, and pages with no impressions. Inspect those first.
7. **Where.** Does one device or country carry the loss? Report brand queries separately.
8. **Cross-check.** Compare Organic Search sessions with clicks (they never match exactly). If only sessions fell, suspect Analytics tracking. If only clicks fell, recheck the dates and property.

Possible causes:

| Pattern | Possible cause | Test |
|---|---|---|
| One folder falls, new URLs appear | URLs moved without redirects | Inspect the old URL for "Not found (404)" |
| A page has no impressions | It left the index | Inspect it for noindex, canonical or robots.txt |
| Same position, lower CTR | Title or results page changed | Search the query and compare titles |
| Many positions worse, no site change | Update or competitors | Compare with Google's published update dates |
| Impressions down, positions steady | Less demand | Same weeks last year |

Do not blame an update while a page or URL problem is open.

## Output

Two or three sentences first: since when, about how many clicks per week, likely cause. Then a table of losing queries (clicks, impressions, CTR, position before and after, type of loss) and one of pages (clicks before and after, index status, fix). End with up to three fixes, who does each, and what was not checked.

## Limits

- Search Console shows what changed, not why. A cause stays "possible" until a test confirms it.
- Google hides rare searches, so query losses do not reach the total.
- Competitors and the results page layout are not in this data.
- Under about 10 clicks a day (rule of thumb), name no start date.
- Never promise a recovery date.
