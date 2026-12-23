---
name: google-ads
description: Google Ads with Opus Growth - Search, Performance Max, Shopping, Demand Gen, Display and App campaigns, keywords, negatives, search terms, ads and extensions, bidding, audiences, conversion tracking, experiments and recommendations. Use for any Google Ads or AdWords question or change. Covers the traps where Google reports "active" while nothing serves, and the changes Google's API does not allow.
---

# Google Ads

Follow the `opus-growth` skill for preview, confirm, dates and budgets. Google Ads tools take
`customer_id` (digits, hyphens optional); empty uses the connected default account. Agencies:
`list_google_ads_accounts` lists every reachable account, `google_ads_portfolio_report` covers
many accounts in one report.

## Which tool

| Need | Tool |
|---|---|
| One-call picture of the account | `account_snapshot` (platform google_ads) |
| Metrics by campaign, ad group, ad, keyword, device, geo, hour, conversion action | `google_ads_performance_report` or `get_report` |
| Fast first audit (wasted search terms, rank loss, tracking problems) | `google_ads_instant_audit` |
| Keyword hygiene and Quality Score | `google_ads_account_audit`, `google_ads_keyword_report`, `google_ads_keyword_quality_report` |
| What people actually searched | `google_ads_search_terms_report` |
| Negative candidates ranked by waste | `google_ads_negative_keyword_suggestions` |
| Lost impression share (budget vs rank) | `google_ads_impression_share_analysis` |
| Month pacing | `google_ads_budget_pacing_alerts` |
| Disapproved or limited ads | `google_ads_list_ad_policy_issues` |
| Who changed what (last 30 days) | `google_ads_get_change_history` |
| Anything no report returns | `google_ads_query` (read-only GAQL SELECT) |

## Status: what "active" really means

- A campaign's `status` (ENABLED/PAUSED/REMOVED) is not what the Google Ads interface shows. The
  interface shows the primary status. An ENABLED campaign past its end date is ENDED and serves
  nothing. `list_entities` returns `is_serving` and `serving_status`; use those when the user asks
  what is running.
- Serving means primary status ELIGIBLE, LIMITED or LEARNING. PENDING, ENDED, PAUSED,
  NOT_ELIGIBLE and MISCONFIGURED do not serve.
- **Enabled, approved, eligible, and zero impressions?** Before discussing bids or keywords, check
  the account-level spending limit:
  `google_ads_query` with `SELECT account_budget.status, account_budget.amount_served_micros,
  account_budget.adjusted_spending_limit_micros FROM account_budget`. When served equals the
  limit, the account is stopped and every campaign status still looks fine. A limit can never be
  set below what was already spent; Google rounds it up to the spent amount and the account stops
  for good. Report it; the user changes billing in Google Ads.
- An ad's own status is independent of its campaign. Ads created paused stay paused when the
  campaign is enabled.

## Building a campaign

1. **Type.** Search for people searching for the offer; Performance Max when there is conversion
   tracking, a feed or good images and the user accepts less control; standard Shopping for
   products in a Merchant Center feed with control over product groups and bids; Demand Gen for YouTube,
   Discover and Gmail visuals; Display mostly for remarketing; App for app installs. New Smart
   campaigns can no longer be created (Google stopped it). Demand Gen needs a daily budget of at
   least 5 USD (or the account-currency equivalent); less is rejected with
   BUDGET_BELOW_PER_DAY_MINIMUM.
2. **Inputs.** Daily budget, final URL, locations, conversion goal. Resolve places with
   `google_ads_geo_target_search`. A Search campaign without locations targets the whole world.
   `presence_only=true` limits it to people in the area (Google's default also includes people
   interested in it). **Language:** Search and AI Max for Search campaigns have no language
   targeting; the language of the ads decides which searches they match, and Google rejects a
   language setting on them (OPERATION_NOT_PERMITTED_FOR_CONTEXT). Leave `languages` empty for
   Search and write the ads in the customers' language
   (https://developers.google.com/google-ads/api/docs/deprecations). Other campaign types still
   take languages.
3. **Create** (`google_ads_create_search_campaign`, `google_ads_create_pmax_campaign`,
   `google_ads_create_shopping_campaign`, `google_ads_create_demand_gen_campaign`,
   `google_ads_create_display_campaign`, `google_ads_create_app_campaign`). Campaigns are created
   paused.
4. **Search build-out.** `google_ads_create_ad_group`, `google_ads_add_keywords` (per-item match
   type with `text|EXACT`), `google_ads_create_responsive_search_ad` with at least 8-10 distinct
   headlines and 3-4 descriptions and real display paths (path1/path2). Ad groups and
   ads are always created paused, like campaigns. Launching means turning on the campaign, each ad
   group and each ad with their status operations, after the user has reviewed them.
5. **Extensions are not optional for Search.** `google_ads_add_extension_assets`: at least 4
   sitelinks, 4 callouts, a structured snippet, and a call asset when calls matter. Brand name and
   logo: `business_name` / `logo_asset_id` at creation, later `google_ads_set_business_name` /
   `google_ads_set_business_logo` (one logo per campaign; the tool swaps it in one step).
6. **Performance Max** needs everything at once: 3+ headlines (≤30), 1+ long headline (≤90),
   2+ descriptions (≤90), a landscape image (1.91:1), a square image (1:1) and a square logo,
   uploaded first with `google_ads_upload_image_asset`. Images must be at least 300x300 for image
   extensions.
7. **Shopping** needs a Merchant Center account linked to the Google Ads account (the
   `merchant-center` skill lists and requests links). `google_ads_create_shopping_campaign`
   builds campaign, ad group, ad and product groups in one step; `cpc_bid` is required with every
   bid strategy, and `feed_label` limits which products are used, it does not target a country.
   `google_ads_set_shopping_listing_groups` shows and replaces the product groups (which products
   are advertised and their bids) of a Shopping ad group or a Performance Max asset group with a
   feed.
8. **Read it back** with `list_entities` and `google_ads_get_campaign_targeting`, then ask before
   enabling with `google_ads_update_campaign_status`.

## Bidding

- Google's `target_roas` is a ratio: 3.5 = 350%. Microsoft Advertising uses the same ratio.
- Before lowering a target or raising budget, compare the target with actual performance; set
  the target near what the campaign really achieves (see "Past changes (dated)" for why a campaign that
  beats its target can drift toward it).
- With no conversion history, start with Maximize Clicks (optionally capped) or Manual CPC; move
  to Maximize Conversions, then Target CPA or ROAS once conversions accumulate (Google's
  guidance: a steady flow of conversions over the last 30 days). A target set far below the
  current CPA throttles delivery.
- What puts a campaign into "Learning" (at most about 7 days): a new bid strategy, a bid strategy
  change, or a change to which conversion actions are Primary. Budget and target (CPA/ROAS)
  changes take effect at the next auction and never trigger "Learning"
  (https://support.google.com/google-ads/answer/13020501). Still change one thing at a time and
  give it time, so the effect can be read.
- Google may spend up to 2x the daily budget on a single day, but no more than 30.4x the daily
  budget in a month (https://support.google.com/google-ads/answer/10486637). Opus Growth's own
  +50% / +100% limits apply to budget changes, not to Google's daily spend.
- A CPC ceiling exists only on Maximize Clicks and Target Impression Share at campaign level; on
  other strategies it needs a portfolio strategy (`google_ads_manage_portfolio_bid_strategy`).
- A campaign inside a running experiment rejects bid strategy changes. Check
  `list_google_ads_experiments` first; end or promote the experiment before changing bidding.
- Display campaigns reject Target CPM; use viewable CPM, manual CPC, Maximize Clicks or Maximize
  Conversions.

## Performance Max and AI Max checks

Common findings, worth checking in every account:
- Where Performance Max spends: `google_ads_performance_report` with `segment=network` returns
  Google's own network type per row, as Google names it: Search, Search partners, Display,
  YouTube, and for Performance Max also Gmail, Discover and Maps. The Gmail, Discover and Maps
  split exists only for data from 1 June 2025 onward; earlier periods have no such rows
  (https://developers.google.com/ads/blog/posts/2026/01/introducing-channel-level-reporting-for).
- Performance Max without a target CPA or ROAS bids with no cost limit.
- Final URL expansion sends traffic to pages the advertiser never chose; exclude URLs that should
  not receive ads (`google_ads_manage_campaign_settings` shows the AI Max and URL expansion
  settings).
- Many Primary conversion actions (often 5-10) make Smart Bidding treat a newsletter sign-up like
  a sale; keep Primary only what the business pays for (`measurement` skill).
- AI Max matched searches carry `match_source` AI_MAX_BROAD_MATCH or AI_MAX_KEYWORDLESS in
  `google_ads_search_terms_report`. Treat AI Max searches like broad match: review them before
  trusting the conversions.
- "Who turned AI Max on?" Google moved some campaigns to AI Max automatically (see "Past changes
  (dated)"). The moment is on the campaign: `google_ads_query` with `SELECT campaign.name,
  campaign.aca_migration_date_time, campaign.broad_match_migration_date_time FROM campaign`. A
  filled value means Google migrated it, not a person; the change history may show no user edit.
- Call-only ads can no longer be created; use responsive search ads with a call asset.

## Keywords, search terms and negatives

Load the `keywords` skill for research and search-term mining. Google-specific rules:
- Search terms are reported per ad group and matched keyword; the same term can appear several
  times. Rows already blocked by a negative carry `already_negative`; do not add them again.
- Negative keywords already cover casing and misspellings, but not synonyms or singular and
  plural forms: add those explicitly (https://support.google.com/google-ads/answer/2453972). A
  phrase negative blocks every search containing the phrase in order; an exact negative blocks
  only that search; broad negative blocks searches containing all its words.
- Shared negative lists (`google_ads_manage_shared_negative_list`) keep exclusions for many
  campaigns (jobs, free, competitors) in one place. Google also has account-level negative
  keywords (applied to eligible Search and Shopping inventory); this connection does not edit
  them, the user sets them in Google Ads account settings.
- Smart campaign search terms are themes: they have no conversion data and cannot take negative
  keywords.

## Conversions

- `google_ads_conversion_tracking_health` first. `include_in_conversions_metric` is the real
  Primary flag (what bidding uses); `primary_for_goal` can mislead.
- Which campaign produced which conversion action: `google_ads_performance_report` with the
  conversion action breakdown. Google returns no cost in that breakdown by design.
- Calls: when account call reporting is on (`google_ads_set_call_reporting`), calls from ads are
  already counted by Google's default "Calls from ads" action. Creating a new "calls from ads"
  conversion action through the API is currently rejected by Google; do not ask the user to
  create one by hand when reporting is already on.
- Enhanced conversions for leads cannot be switched on through the API; it is a Google Ads
  interface setting.
- Offline / CRM sales: try `google_ads_upload_offline_conversions` (needs the GCLID or enhanced
  identifiers and an import conversion action). Google refuses offline
  conversion uploads through the Google Ads API from projects that made none between 17 December
  2025 and 15 June 2026 (CUSTOMER_NOT_ALLOWLISTED_FOR_THIS_FEATURE); new integrations must use
  Google's Data Manager API
  (https://developers.google.com/google-ads/api/docs/conversions/upload-offline). When the tool
  answers that Google requires the Data Manager API, the user uploads the file in the Google Ads
  interface instead. Refunds and value corrections still work with
  `google_ads_upload_conversion_adjustments`, and Microsoft offline upload works
  (`upload_microsoft_offline_conversions`).
- Customer Match: `google_ads_create_customer_match_audience` creates an empty list; this
  connection does not upload its members. Google refuses Customer Match
  uploads through the Google Ads API from projects with no Customer Match activity between
  1 October 2025 and 31 March 2026 (same error; Data Manager API for new integrations). The user
  uploads the customer file in the Google Ads interface (Audience manager).

## Things Google does not allow through the API

- Deleting library assets: assets can only be unlinked (`google_ads_remove_extension_assets`).
  Before any "clean up the asset library" request, run `google_ads_list_assets` with usage: most
  "unused" text assets are inside paused ads that would break if removed.
- Auction Insights (competitor overlap) is not available in the API; the user exports it from the
  Google Ads interface.
- Lost impression share due to budget exists only at campaign level.
- Data retention: daily, weekly and hourly data reach back 37 months; monthly and longer
  segments reach back 11 years. An older start date returns DateRangeError.INVALID_DATE
  (https://developers.google.com/ads/blog/posts/2026/05/new-data-retention-policy-for-google).
- A new account's currency and time zone (`create_google_ads_account`) can never be changed;
  the new account serves only after billing is added in Google Ads.
- Older campaigns may need the EU political advertising declaration before targeting edits
  (`google_ads_manage_campaign_settings`). The declaration is optional for campaigns that target
  only places outside the EU and use no radius (proximity) targeting
  (https://developers.google.com/ads/blog/posts/2026/10/announcing-v26-of-google-ads-api).
- Price assets accept only some languages and currencies; Turkish and TRY were rejected in our
  tests. Say so before promising price assets on such an account.

## Recommendations

Google recommendations raise the optimization score, not necessarily results. Review each one
(`google_ads_list_recommendations`) against the account goal; broad match and budget raises in
particular need conversion tracking you trust. Auto-applied recommendation types can be turned
off with `google_ads_manage_recommendation_auto_apply`.

## Past changes (dated)

Dated platform changes behind the advice above. Results before and after them are not directly
comparable; say so when a compared period crosses one.
- 1 June 2025: first day with the Performance Max Gmail, Discover and Maps network split.
- 1 April 2026: Demand Gen minimum daily budget 5 USD; Customer Match upload restriction starts.
- 1 June 2026: 37-month retention for daily, weekly and hourly data.
- 15 June 2026: `shopping_performance_view` returns all networks for Performance Max, not only
  Shopping, so product metrics jump once on that date. Do not read the jump as growth
  (https://developers.google.com/ads/blog/posts/2026/04/product-reporting-changes-for-google).
  The same day the offline conversion upload restriction started and creating Dynamic Search Ads
  campaigns was allowed again.
- 17 August 2026: Google bids toward the set target even when a campaign is limited by budget, so
  a campaign beating its target (for example 350% ROAS against a 200% target) drifts down toward
  the target.
- 1-30 September 2026: campaigns using campaign-level broad match or automatically created assets
  were moved to AI Max with search term matching on
  (https://developers.google.com/ads/blog/posts/2026/08/migrate-campaign-level-broad-match-and).
- Language targeting is being removed from Search and AI Max for Search campaigns. Google's sources
  disagree on the day: "late September 2026"
  (https://developers.google.com/ads/blog/posts/2026/08/google-ads-language-targeting-changes) and
  4 January 2027 (https://developers.google.com/google-ads/api/docs/deprecations).
- February 2027 (announced): Dynamic Search Ads campaigns are migrated to AI Max automatically
  (https://developers.google.com/ads/blog/posts/2026/06/dynamic-search-ads-dsa-automigration).

## Every operation

The complete list of this area's operations, what each is for and the tool that runs it: `references/operations.md`.
