---
name: search-console-audit
description: 'Google Search Console audit (GSC audit) with Ryze AI: check organic clicks, pages that vanished from Google, sitemap errors, brand share, low CTR and split queries, ranked by clicks. Use when asked "audit my Search Console", "what does Search Console say about my site", "check my Search Console property" or "what should I fix first in GSC". If clicks fell sharply, use search-console-traffic-drop. Not a site crawl and not keyword research.'
---

# Search Console audit

The user gets a short ranked list of what Search Console shows is wrong, with the clicks each problem touches.

## Before you start

- Ask for the brand names and any URL change or redesign in the last two months. Start with the data meanwhile.
- Dates: the current period is 28 days ending three days before today, because the newest data arrives late. The previous period is the 28 days before it. State the exact dates.
- This skill reads and suggests. It changes nothing.

## Get the data

**Live data (preferred).**

1. Call `ryze_list_connections`. With several workspaces, call `ryze_list_workspaces`, ask which one and pass it as `workspace` in every call.
2. If Search Console is not connected, call `ryze_create_connection_link` with provider `google_search_console` and share the link, or offer files. If a tool asks for a plan, say so once and offer files.
3. Call `gsc_list_sites`. With several properties, ask which one. Use its `site_url` exactly as returned.
4. Call `gsc_get_search_performance` with:
   - `dimensions: ["date"]`, last 84 days, `limit: 100`;
   - no dimensions, for each period (the true totals);
   - `["query"]`, then `["page"]`, for each period, `limit: 1000`;
   - `["query","page"]`, current period, `limit: 1000`;
   - `query_contains` set to the brand name and no dimensions, current period.
5. Call `gsc_list_sitemaps`.
6. Call `gsc_inspect_url` for at most 10 pages, chosen in check 2. One URL per call, and Google limits calls per day.

One call returns at most 1,000 rows, most clicks first, with no next page. If `incomplete` is true, repeat with `page_contains` for one folder at a time. A missing row is not a zero.

**From files.** Performance report, Web search, two 28-day periods compared: the Queries, Pages and Dates tables with clicks, impressions, CTR and position. Also useful: the table of reasons in Indexing > Pages and a screenshot of Indexing > Sitemaps. The export has no query and page pairs, so check 6 is skipped.

## Checks

Calculate CTR as clicks divided by impressions. Do not average daily rates.

1. **Click trend.** Compare the totals of both periods. Then add up clicks by week over the 12 weeks. If the last four weeks stay between the lowest and highest of the eight weeks before, call it normal movement. If two or more fall below the lowest, report a drop and point to `search-console-traffic-drop`.
2. **Pages that vanished.** List pages that had clicks in the previous period and have no row now. Confirm each with a call for the current period using `page_contains` and a distinctive part of its URL: an empty answer means no impressions. Inspect the biggest losses, then the user's key pages. Clicks lost = clicks before minus clicks now. A redirected page whose new URL earns the clicks is not a loss.
3. **Sitemaps.** Flag any sitemap with errors, with no last downloaded time, or that points to an old address. No sitemap at all is a finding too. Details belong to `search-console-indexing-check`.
4. **Brand share.** Brand clicks divided by all clicks. Say "at least", because Google hides rare searches. Over half (rule of thumb) means Search mostly brings people who already know the brand. That is context, not a fault.
5. **Weak click rate.** Take queries without the brand and with 100 or more impressions. Group them by position: 1 to 3, 3.1 to 6, 6.1 to 10. In groups with at least three queries, find the median CTR. Flag queries with 1,000 or more impressions and a CTR at or below half of that median. Possible clicks = impressions x median CTR minus clicks now. These limits are rules of thumb.
6. **Split queries.** Flag queries without the brand where two or more pages each hold at least 20% of the query's impressions (rule of thumb). Show the query's current clicks and leave the estimate to `search-console-cannibalization`.

## Output

Two or three sentences first: is the property healthy, what costs the most clicks, what to do first. Then the findings, largest first:

| Finding | Evidence | Clicks in 28 days | Fix | Who does it |
|---|---|---|---|---|

Write "lost" for measured losses and "about, possible" for estimates, and never add the two together. Then up to three next steps, each with the skill that goes deeper. Close with the checks that found nothing and those "not checked". Give no score out of 100.

## Limits

- The server cannot read the Page indexing report, so it does not know how many pages are not indexed. Ask for that export.
- Discover, Core Web Vitals, links, manual actions and security issues are not available either. Ask for a screenshot if they matter.
- Query rows add up to less than the total. Always quote totals from the call without dimensions.
- With fewer than about 1,000 clicks in 28 days (rule of thumb), checks 5 and 6 find little. Use three months or say the data is too small.
