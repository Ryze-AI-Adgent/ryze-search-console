---
name: search-console-indexing-check
description: 'Google indexing report: shows which pages are not indexed and the reason given by URL Inspection and sitemap status in Google Search Console, sorted into check, Google''s choice or leave alone. Can submit or resubmit a sitemap after a clear yes. Use when asked "why is my page not indexed", "crawled, currently not indexed", "check my sitemap in Search Console" or "is this URL on Google". For a fall in clicks use search-console-traffic-drop.'
---

# Search Console indexing check

The user learns which important pages are missing from Google, why, and what to change.

## Before you start

- Ask which pages matter: up to 10 URLs, or the page types that should be in Google (products, categories, articles).
- Ask about recent URL or template changes.
- This skill reads and suggests. The only change it offers is submitting a sitemap, after a clear yes.

## Get the data

**Live data (preferred).**

1. Call `ryze_list_connections`. With several workspaces, call `ryze_list_workspaces`, ask which one and pass it as `workspace` in every call.
2. If Search Console is not connected, call `ryze_create_connection_link` with provider `google_search_console` and share the link, or offer files. If a tool asks for a plan, say so once and offer files.
3. Call `gsc_list_sites` and ask which property if there are several.
4. Call `gsc_list_sitemaps`.
5. Call `gsc_get_search_performance` with `dimensions: ["page"]` and `limit: 1000` for the 28 days ending three days before today, and for the 28 days before. Pages that had clicks and now have no row may have left Google.
6. Call `gsc_inspect_url` for at most 10 URLs. One URL per call, and Google limits calls per day. Order: pages that lost clicks, pages the user named, one example per page type.

The server cannot list all pages that are not indexed. For that, ask for the export of Indexing > Pages: the reasons table and the example URLs of each reason.

**From files.** That export, the Sitemaps table, and the Pages table of the Performance report for two 28-day periods. For one page, a screenshot of URL Inspection is enough.

## Checks

1. **Status of each page.** Read the coverage state and place it in a group:

   | Group | Examples | Meaning |
   |---|---|---|
   | Fix, if the page should be in Google | Not found (404), soft 404, server error, redirect error, blocked by robots.txt, excluded by noindex, access denied, duplicate where Google chose another canonical | Something on the site keeps it out |
   | Google's choice | Crawled or Discovered, currently not indexed | Google knows the page and has not indexed it |
   | Leave alone | Page with redirect, alternate page with proper canonical | Works as intended |

2. **The exact block.** For the fix group, name what the inspection shows: robots.txt state, indexing state (noindex) or page fetch state.
3. **Canonical.** If the Google canonical differs from the one the page declares, Google treats another URL as the main one. Name both and ask which is right.
4. **Old crawl.** If the last crawl is earlier than the user's fix, the status is out of date. Say so.
5. **Priority.** First pages that earned clicks before, then pages in a sitemap, then page types that should be indexed. Carts, filters and tags usually need nothing.
6. **Patterns.** One reason across a folder points to a template or setting. Many URLs that differ only after the `?` need a canonical tag to the clean URL. Old addresses with 404 and new ones with the same ending need permanent redirects.
7. **Sitemaps.** Flag errors, warnings, no last downloaded time, or a submitted count far from what the user expects. The server shows counts, not the URLs inside the file.

## Output

Two or three sentences first: how many checked pages are in Google, the main reason for the rest, the first fix. Then:

| Page | Status | Reason | Clicks before and now | Fix | Who does it |
|---|---|---|---|---|---|

Then a sitemap table: address, errors, warnings, last download. End with up to three next steps and what was not checked.

## Changes

One change is offered: submit a new sitemap, or resubmit one that was corrected. Do not suggest resubmitting an unchanged file.

1. Show the property, the full sitemap address, its current state (not listed, or last submitted time and errors) and what will happen. Say that it costs nothing and does not promise indexing.
2. Wait for a clear yes to that exact address.
3. Call `gsc_submit_sitemap` with `site_url` and `sitemap_url`.
4. Call `gsc_list_sitemaps` again and report the submitted time and whether it is pending. Old errors can stay until Google reads the file again. If the call is refused, check the permission level in `gsc_list_sites`.

`gsc_delete_sitemap` also exists. Never suggest it. Use it only when the user explicitly asks to remove one named sitemap. Repeat the address, explain that Google stops reporting on it while the file stays on the site, wait for a yes, then list the sitemaps again.

The user does the rest: noindex, robots.txt, canonicals and redirects on the site, and the Request indexing button in Search Console.

## Limits

- Ten pages are a sample, not proof that the site is fine.
- An inspection shows what Google stored, not a live test.
- Never promise that a page will be indexed, or when.
