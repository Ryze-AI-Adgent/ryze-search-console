---
name: search-console-cannibalization
description: 'Finds queries where two or more pages of the same site share the impressions in Search Console, names the kind of overlap, and recommends which page to keep and how: canonical, redirect, merge or internal links. Use when asked "which of my pages compete with each other", "check keyword cannibalization", "two pages rank for the same query" or "Google shows the wrong page". For titles and click rate use search-console-quick-wins.'
---

# Search Console cannibalization

The user gets the queries split between pages, the page that should win each one, and a fix that does not hurt other queries.

## Before you start

- Ask for the brand names, any recent URL change, and which page should rank for the most important queries.
- Dates: the current period is 28 days ending three days before today. The previous period is the 28 days before it. State the exact dates.
- This skill reads and suggests. The user makes the changes on the site.

## Get the data

**Live data (preferred).**

1. Call `ryze_list_connections`. With several workspaces, call `ryze_list_workspaces`, ask which one and pass it as `workspace` in every call.
2. If Search Console is not connected, call `ryze_create_connection_link` with provider `google_search_console` and share the link, or offer files. If a tool asks for a plan, say so once and offer files.
3. Call `gsc_list_sites` and ask which property if there are several.
4. Call `gsc_get_search_performance` for the current period with `dimensions: ["query","page"]`, `limit: 1000`, and once more with `["query"]`, `limit: 1000`.
5. Call it with `["page"]`, `limit: 1000`, for both periods, to spot new and disappearing URLs.
6. For up to 10 split queries, call it with `["query","page","date"]`, `query_contains` and `limit: 1000`. Keep exact matches only.
7. Call `gsc_inspect_url` for at most 10 competing pages. One URL per call, and Google limits calls per day.

Rows come with the most clicks first, at most 1,000 per call, with no next page, so weak second pages can be cut off. For an important query, or if `incomplete` is true, repeat step 4 with `query_contains`.

**From files.** The standard Search Console export has no query and page pairs. For the 10 to 20 largest queries, filter the Performance report by query and export its Pages table. Or export query, landing page, clicks, impressions and position from Looker Studio.

## Checks

The limits below are rules of thumb.

1. **Leave out normal cases.** Several pages for a brand query are fine. Addresses that differ only after `#` are one page. Skip queries under 100 impressions.
2. **Find split queries.** Share = the page's impressions divided by the impressions of all pages for that query. A query is split when two or more pages each hold 20% or more. If one page holds over 80%, nothing needs fixing.
3. **Together or taking turns?** Compare the query's own impressions from the `["query"]` call with the sum of its page rows.
   - If the sum is clearly higher, both pages often appear in the same search. Be careful with merging.
   - If they are about equal, Google shows one or the other. The daily rows show whether it switches.
4. **Name the kind:**

   | What you see | Kind | Usual fix |
   |---|---|---|
   | Same address, one with `?` parameters | Parameter copy | Canonical tag to the clean address |
   | Same ending in two folders, one new | Old and new URL | Permanent (301) redirect from old to new |
   | Category page and product page | Different purpose | Choose one, point internal links to it, change the title of the other |
   | Two articles on one topic | Same content | Merge into the stronger one and redirect, or give each its own topic |

5. **Choose the page to keep.** Prefer the page that matches what the searcher wants, then more clicks, then the better position. If unclear, ask the user.
6. **Check the inspection.** If Google chose a different canonical than the page declares, or one page is not indexed, fix that first.
7. **Make sure the fix does no harm.** Call `gsc_get_search_performance` with `["query"]` and `page_contains` for the weaker page. If it earns clicks on other queries, do not redirect it. Change its title and internal links instead. Do not suggest noindex: it removes the page and passes nothing on.
8. **Clicks at stake.** The query's own impressions x the CTR of its best page minus the query's clicks now. Use only pages with 100 or more impressions for the query. Leave out moved URLs. Say "about".

## Output

Two or three sentences first: how many queries are really split, about how many clicks are at stake, what to fix first. Then, largest first:

| Query | Page | Impressions | Share | Clicks | Position | Keep or change | Fix |
|---|---|---|---|---|---|---|---|

End with up to three fixes, who does each, and what to watch: the kept page should gain impression share. Name in one line the queries that looked split but are normal.

## Limits

- The data shows overlap. It does not prove that the overlap lowers rankings.
- Clicks at stake are an estimate.
- Google hides rare searches, so small overlaps stay unseen.
- The server does not return page content. Open the pages if you can, or ask the user to paste them.
