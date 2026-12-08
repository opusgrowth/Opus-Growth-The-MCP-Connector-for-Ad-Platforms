---
name: analytics-search
description: Google Analytics 4 and Google Search Console with Opus Growth - traffic and key events by channel, source and landing page, organic queries and pages, index status, sitemaps, and how paid and organic fit together. Use for website traffic, SEO performance in Search Console or indexing problems.
---

# Analytics and Search Console

Follow the `opus-growth` skill. These sources are read mostly. Key events, custom dimensions, the
Ads link, adding a property and deleting a sitemap preview first (`confirm=false`).
`gsc_request_indexing` and `gsc_submit_sitemap` may run at once without a preview (Claude's directory
connector returns a preview first and runs them with `confirm=true`): name the exact URLs or sitemap
and get the user's approval before calling them.

## Google Analytics 4

- Properties: `ga4_list_properties`. Overview KPIs: `ga4_overview`. Breakdowns: `ga4_report`
  (channel, source / medium, landing page, country, device, date, event).
- Names: GA4 renamed conversions to **key events** in 2024 (metric keyEvents, rate
  sessionKeyEventRate). "Conversion" now means a Google Ads conversion action, which may import a
  GA4 key event (https://support.google.com/analytics/answer/13965727). A conversions or key
  events total in GA4 is the sum of every key event. To compare with an ad platform, split by
  `dimension='event'` and pick the one event that platform counts (`ga4_list_conversions` shows
  which events are key events).
- Thresholding and sampling: GA4 hides rows with few users (often when Google signals or
  demographics are involved) and can sample large requests. When the tool's result reports
  thresholding or sampling, say the numbers are incomplete or estimated. When small breakdown
  rows are missing and the result says nothing, name thresholding as a possible cause and
  suggest checking the same report in GA4.
- Which traffic converts: `ga4_report` by channel or source/medium with sessions and key events.
- Landing pages with traffic but no key events are a conversion problem on the site, not an ad
  problem (`marketing_insights` lists them with Search Console and Ads findings).
- Link GA4 and Google Ads (`ga4_list_ads_links`, `ga4_link_google_ads`) to import GA4 key events
  and audiences; avoid importing an event that Google Ads already counts with its own tag.
- `ga4_realtime` proves whether a new tag or event fires right now.
- GA4 numbers are lower than ad clicks: consent, ad blockers, bounces before the tag loads.

## Search Console

- `gsc_list_sites` lists properties; the site URL must match exactly (domain property
  `sc-domain:example.com` or URL prefix `https://www.example.com/`).
- Queries and pages: `gsc_performance` (dimension query, page, country, device, date, or
  `page,query` to see which page ranks for which term; two pages on the same query is
  cannibalization). Search Console has fresh data (the latest days, still changing) and final
  data; Google states no fixed delay
  (https://developers.google.com/webmaster-tools/v1/searchanalytics/query). Final-only results
  miss the newest days; that is not a drop. When the result includes fresh data, say the newest
  days are not final yet.
- Search Console's API also has hourly data (last 10 days), branded / non-branded query
  classification for eligible properties and a `webMultimodal` search type
  (https://developers.google.com/search/blog/2026/11/search-analytics-api-update); use them only
  if the tool offers them, otherwise point the user to the Search Console interface. AI Overviews
  and AI Mode clicks are counted in the normal Web report; there is no separate API view.
- Quick wins: pages at positions 8-20 with many impressions (page 2), titles with high
  impressions and low CTR.
- Index status: `gsc_url_inspect` (one URL), `gsc_inspect_urls` (several). Not indexed is usually
  a quality, duplicate or canonical issue, not a submission issue.
- `gsc_request_indexing` tells Google about new or updated pages; it is not Search Console's
  "Request indexing" button, which has no API (the connected Google account must be an owner of
  the property). Google's Indexing API is only for pages with JobPosting or livestream
  (BroadcastEvent) structured data, and Google may revoke access when it is used for other pages
  (https://developers.google.com/search/apis/indexing-api/v3/quickstart). For any other page, the
  request that applies is a resubmission of the property's sitemaps, so Google re-reads them and
  finds the change on its own schedule. Read the tool's result for what was done per URL, and
  never promise indexing or a date. Sitemaps: `gsc_sitemaps`, `gsc_submit_sitemap`.

## Paid and organic together

`marketing_overview` gives one funnel view of connected Google sources (Ads, Search Console, GA4,
YouTube, Business Profile) with the exact accounts it used. When a brand ranks first
organically, brand search ads still often protect the click from competitors; test before
cutting them, do not assume.

## YouTube

YouTube channel performance has its own area: the `youtube` skill. YouTube ad campaigns are
managed in Google Ads (Demand Gen, video).

## Every operation

The complete list of this area's operations, what each is for and the tool that runs it: `references/operations.md`.
