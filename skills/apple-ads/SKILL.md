---
name: apple-ads
description: Apple Ads (formerly Apple Search Ads) with Opus Growth - ad accounts, App Store and Apple Maps campaigns, ad groups, keywords and negative keywords, ads and creatives, performance and search term reports, impression share, search term popularity, Apple's recommendations and keyword suggestions, app eligibility and rejection reasons, change history, and changes to status, budgets, bids and keywords. Use for any Apple Ads or App Store ads question or change.
---

# Apple Ads

Follow the `opus-growth` skill for approvals, dates and budgets. Every Apple Ads operation that
changes something has `confirm`: it previews first (confirm=false) and applies only after the user
approves it (confirm=true). Read before you write.

## Connect and find the account

- Not connected yet: `connect_apple_ads` returns a one-time "Sign in with Apple" link. Only an
  Account Admin or Campaign Group Manager can authorize it.
- `list_apple_accounts` lists the connected ad accounts with the user's roles (manageable=false
  means a read-only role), currency, time zone and payment model; all_accessible=true returns
  every ad account the authorization reaches.
- `get_apple_ad_account` shows system status and its reasons (for example
  NO_PAYMENT_METHOD_ON_FILE), delegations and product features (APPSTORE_APP_MANUAL for App
  Store, BUSINESS_BRAND_MANUAL for Apple Maps).

## Reports

- For a period report use `get_report` with platform="apple"; `account_snapshot` with
  platform="apple" gives one picture of every campaign with lifetime and recent performance.
- `apple_performance_report` is Apple's own report: level campaigns, adgroups, ads, keywords or
  searchterms; product apps (App Store) or brands (Apple Maps). Empty dates = the last 7 full days, ending yesterday.
  Search terms need time_zone ORTZ.
- `apple_impression_share` gives share of impressions and rank per search term and country for
  apps (DAILY up to 30 days, or WEEKLY_SUN_SAT up to 4 weeks starting on a Sunday).
- `apple_search_term_popularity` shows how popular App Store search terms are per week or month.
- `apple_low_volume_search_terms` lists the search terms of a whole app per country and week with
  spend, impressions, taps and installs, including terms the searchterms level hides for privacy.
  At most 28 days per call, up to 65 weeks back.

## Campaigns, ad groups, keywords and ads

- `list_entities` with platform="apple" lists campaigns, ad groups, ads and keywords with IDs.
- `list_apple_campaigns` and `list_apple_ad_groups` return status, system status and reasons,
  budget, bid and targeting. `list_apple_keywords` returns text, match type, bid and status;
  `list_apple_negative_keywords` the negatives; `list_apple_ads` the creative, status and review
  state; `list_apple_creatives` type, destination and eligibility.
- Pick IDs from these lists; never guess them.

## Why is it not delivering

- Read the campaign's system status and reasons in `list_apple_campaigns`, and the ad account's
  status in `get_apple_ad_account`.
- `check_apple_app_eligibility` shows where an app can be advertised per placement and country.
- `list_apple_rejection_reasons` explains why Apple rejected an app's assets or a brand.
- `apple_change_history` shows who changed which campaign, ad group, keyword, negative keyword
  or ad, and when (at most 6 months back). Creative changes are left out unless you filter on
  entityType Creative.

## Changes

- `update_apple_campaign_status` starts or pauses a campaign. Pausing keeps the history;
  `delete_apple_campaign` is final.
- `update_apple_campaign_budget` changes the daily budget in the account currency, at most +50%
  per change, +100% within 24 hours and an 80% cut at once; going below the low-budget floor
  needs allow_low_budget=true. The preview shows current → new. Apple's own rules: monthly spend
  stays at or below the daily budget × 30.4, and a daily budget lowered below what the campaign
  already spent today pauses it until the next day. Campaigns with a lifetime budget were paused
  by Apple; use daily budgets
  (https://ads.apple.com/app-store/help/bids-and-budget/0016-manage-budgets).
- `add_apple_keywords`, `update_apple_keywords` (bid and status) and `delete_apple_keywords`
  manage targeting keywords; bids pass a bid safety check (allow_high_bid=true only on purpose).
- `add_apple_negative_keywords` works at campaign level (campaign_id only) or ad group level;
  `update_apple_negative_keywords` changes their status (ENABLED or PAUSED) and
  `remove_apple_negative_keywords` removes them.
- `create_apple_campaign` always creates a PAUSED campaign; `create_apple_ad_group` and
  `create_apple_ad` always create PAUSED items. `create_apple_ad` is not for
  search results campaigns.
- `update_apple_campaign` (dates, targeting, bid strategy), `update_apple_ad_group`,
  `update_apple_ad`, and the matching `delete_apple_*` operations change or remove the rest.
  `update_apple_campaign`, `update_apple_ad_group` and `update_apple_ad_account` replace array
  fields entirely: send the complete list.
- `list_apple_recommendations` shows Apple's target CPA and daily budget recommendations;
  `apply_apple_recommendations` and `dismiss_apple_recommendations` act on those items only (an
  applied budget recommendation passes the same budget limits). `apple_suggestions` gives keyword,
  phrase, category and target CPA ideas to use in your own changes.

## Audience and placements

- Age: the youngest age that can be chosen is 18 (19 in Canada, South Korea and Algeria). With
  "All Ages", apps rated below 15+ can also reach people under 18; apps rated 15+ reach only
  18+ automatically. Any age or gender narrowing leaves out people who turned off personalized
  ads, so it shrinks reach
  (https://ads.apple.com/app-store/help/ad-groups/0021-modify-audience-settings).
- Search results campaigns can use Maximize Conversions bidding
  (https://ads.apple.com/news). Search results also have additional ad slots further down the
  results; the slot cannot be chosen or bid on separately
  (https://ads.apple.com/app-store/help/ad-placements/0082-search-results).
- Apple Maps ads run only in the United States and Canada (https://ads.apple.com/maps). Do not
  propose them for other markets.
- App install attribution comes from Apple's AdServices API and AdAttributionKit; AdServices
  data is available for 21 days
  (https://ads.apple.com/app-store/help/attribution/0094-ad-attribution-overview).

## Creatives, Apple Maps and budget orders

- Creatives: `list_apple_product_pages` and `list_apple_locale_details` show the App Store custom
  product pages and locales; `create_apple_creative`, `update_apple_creative` and
  `delete_apple_creative` manage creatives. Image assets: `list_apple_assets`,
  `upload_apple_asset`, `delete_apple_asset`.
- Apple Maps: `list_apple_brands`, `list_apple_business_categories`, store locations with
  `search_apple_locations`, and location groups with `list_apple_location_groups`,
  `create_apple_location_group`, `update_apple_location_group`, `delete_apple_location_group`.
- Budget orders exist only on accounts paying by line of credit and need an organization-level
  role: `list_apple_budget_orders`, `create_apple_budget_order`, `update_apple_budget_order`,
  `delete_apple_budget_order`.
- New ad accounts: `list_apple_advertiser_resources`, `create_apple_ad_account`,
  `update_apple_ad_account`.

## Building arguments

`apple_api_reference` returns Apple's definition of an object (for example CampaignCreate) or
an endpoint's filterable fields. Use it to build `fields`, `filters` and spec arguments exactly
as Apple defines them. Find apps to promote with `search_apple_apps` (their languages with
`list_apple_app_languages`) and targeting locations with `search_apple_geo_locations`, which
needs `supply_source`.

## Past changes (dated)

- 25 February 2026: Maximize Conversions bidding for search results campaigns.
- June 2026: Apple paused campaigns with lifetime budgets.

## Every operation

The complete list of this area's operations, what each is for and the tool that runs it: `references/operations.md`.
