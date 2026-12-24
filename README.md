# Google Search Console by Ryze AI

Ask your AI assistant what Search Console says about your site and get a clear answer: which queries and pages lost clicks, which pages Google left out and why, which pages get few clicks for their position, and which of your pages compete with each other. Every answer names the dates, shows the numbers and ends with a few fixes in order. It works with your live Search Console data or with files you export.

Ryze AI is independent of Google. Google does not make, sponsor or endorse this plugin.

## What you can ask

- "Audit my Search Console and tell me what to fix first."
- "My Google clicks fell this month. Which pages lost them, and why?"
- "Why is this page not indexed?"
- "Which queries get many impressions but few clicks? Suggest new titles."
- "Do any of my pages compete for the same query?"

## Skills

| Skill | What to ask | What you get |
|---|---|---|
| `search-console-audit` | "Audit my Search Console" | A ranked list of problems with the clicks each one touches |
| `search-console-indexing-check` | "Why is my page not indexed?" | The status and reason for up to 10 pages, a sitemap check, and a sitemap submission if you approve it |
| `search-console-traffic-drop` | "Why did my organic traffic drop?" | The start date, the clicks lost, the queries and pages behind it, and a possible cause to test |
| `search-console-quick-wins` | "Which queries can get more clicks?" | Pages to edit, new titles and descriptions, and an estimate of extra clicks |
| `search-console-cannibalization` | "Which of my pages compete?" | Queries split between pages, the page to keep, and a safe fix |

The only change these skills offer is submitting a sitemap. You make changes to titles, texts, redirects and tags on your own site.

## What you need

- **For live data:** a Ryze AI account with an active plan or trial, and a Google login that can open your Search Console property. Google Analytics is optional and helps confirm a traffic drop.
- **For files:** exports from the Search Console Performance report (Queries, Pages and Dates). For indexing questions, add the export of Indexing > Pages and a screenshot of the Sitemaps page.

## How it connects

The plugin includes one remote server, `https://tools.get-ryze.ai/mcp`, run by Ryze AI. When you first use live data, your AI assistant asks you to sign in to Ryze AI and choose a workspace. You never paste a password or API key into the chat. The assistant then sends requests to the server, and the server reads from the accounts you connected in Ryze AI.

## What the server can do

All Ryze AI plugins share one server, so it has more tools than this plugin needs. Your assistant can see them once you sign in. They work only on platforms you connected.

- **Read:** campaigns, spend and results from Google Ads, Meta Ads, Microsoft Ads, TikTok Ads and LinkedIn Ads; ads in the public Meta Ad Library; Google Analytics 4 and Search Console reports; Google Drive files and sheets; Shopify products, content and order totals; WordPress posts and pages.
- **Change ads:** turn campaigns, ad groups or ad sets, ads and keywords on or off, change budgets and keyword bids, add keywords, create and edit Google search ads, upload images to Google Ads, and apply or dismiss Google Ads recommendations.
- **Spend money:** turning on a campaign or raising a budget spends money on your ad account. The server can also launch, change, pause and resume campaigns that Ryze AI manages for you, which spend your ad budget and carry a Ryze AI fee.
- **Publish and edit content:** publish WordPress drafts and edit live WordPress posts and pages, edit Shopify product descriptions and article texts, edit the search title and description of Shopify products, collections, pages and articles, and submit a sitemap to Search Console.
- **Edit Google Drive files:** create Google Sheets and Docs, and add or replace content in them.
- **Delete:** delete or archive campaigns, ad groups or ad sets, and ads on Meta, TikTok and LinkedIn, remove Google Ads and Microsoft Ads keywords, remove images and texts from Google Ads asset groups, move WordPress posts and pages to the trash, and delete sitemaps and scheduled reports. Some of these cannot be undone.
- **Send and schedule:** create scheduled tasks that Ryze AI runs on its own and emails the result, and send feedback to the Ryze AI team.
- **Change access:** create a one-time link that connects another platform to your workspace.

It has no tools that control a web browser.

## Stay in control

The skills tell the assistant to read first, show you every change with its old and new value, and wait for your yes. That is an instruction, not a technical lock. You can also:

- open the connector settings in your AI app and, where the app allows it, block the tools you do not want or require a confirmation before they run;
- connect only the platforms you need;
- work from files and not sign in at all.

## Privacy and support

The plugin itself has no scripts, no hooks and no tracking, and it stores nothing. With live data, Ryze AI handles your data under its [privacy policy](https://www.get-ryze.ai/privacy) and [terms](https://www.get-ryze.ai/terms-of-use). For help, go to https://help.get-ryze.ai/.

## License

MIT. See the LICENSE file.
