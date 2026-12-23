# Apple Ads: every operation

Generated from the tools' own descriptions. "Tool" is the platform tool that runs the operation on grouped connections (operation=<name>, params=<arguments>); on connections that list every operation as its own tool, call the operation name directly.

## Read (changes nothing)

| Operation | Tool | Use it when |
|---|---|---|
| `apple_api_reference` | apple_ads_read | You need Apple's definition of an Apple Ads object or endpoint to build the fields of another Apple Ads tool. |
| `apple_change_history` | apple_ads_read | Wants who changed which Apple Ads campaign, ad group, keyword or ad, and when. |
| `apple_impression_share` | apple_ads_read | Wants an app's Apple Ads impression share and rank per search term and country. |
| `apple_low_volume_search_terms` | apple_ads_read | Wants more of the search terms their App Store ads showed for, including low volume terms, per app, country and week. |
| `apple_performance_report` | apple_ads_read | Wants Apple Ads performance: impressions, taps, installs, spend and cost per install by campaign, ad group, ad, keyword or search term. |
| `apple_search_term_popularity` | apple_ads_read | Wants how popular App Store search terms are per week or month. |
| `apple_suggestions` | apple_ads_read | Wants Apple's keyword ideas, phrases, categories or suggested target CPA for an app or brand. |
| `check_apple_app_eligibility` | apple_ads_read | Wants to know in which countries and placements an app can be advertised on Apple Ads. |
| `get_apple_ad_account` | apple_ads_read | Wants the details of one Apple Ads ad account, such as payment model, status reasons or delegations. |
| `list_apple_accounts` | apple_ads_read | Wants their connected Apple Ads ad accounts with roles, currency and time zone. |
| `list_apple_ad_groups` | apple_ads_read | Wants the ad groups of an Apple Ads campaign with bids, search match and targeting. |
| `list_apple_ads` | apple_ads_read | Wants the ads of an Apple Ads campaign or ad group with their creative and review state. |
| `list_apple_advertiser_resources` | apple_ads_read | Needs the App Store content providers or Apple Maps brands available in the Apple Ads organization. |
| `list_apple_app_languages` | apple_ads_read | Needs the App Store languages Apple Ads supports per country or region. |
| `list_apple_assets` | apple_ads_read | Wants the image assets uploaded to Apple Ads. |
| `list_apple_brands` | apple_ads_read | Wants the Apple Maps business brands of the ad account and their eligibility. |
| `list_apple_budget_orders` | apple_ads_read | Wants the Apple Ads budget orders of a Line of Credit organization. |
| `list_apple_business_categories` | apple_ads_read | Needs Apple Maps business categories. |
| `list_apple_campaigns` | apple_ads_read | Wants the campaigns of an Apple Ads account with status, budget and targeting. |
| `list_apple_creatives` | apple_ads_read | Wants the Apple Ads creatives, such as default or custom product pages and Apple Maps creatives. |
| `list_apple_keywords` | apple_ads_read | Wants the targeting keywords of an Apple Ads campaign or ad group with bids and match types. |
| `list_apple_locale_details` | apple_ads_read | Wants the localized App Store details of an app's default or custom product page. |
| `list_apple_location_groups` | apple_ads_read | Wants the Apple Maps location groups used for ad group location targeting. |
| `list_apple_negative_keywords` | apple_ads_read | Wants the negative keywords of an Apple Ads campaign or ad group. |
| `list_apple_product_pages` | apple_ads_read | Wants an app's custom product pages from App Store Connect. |
| `list_apple_recommendations` | apple_ads_read | Wants Apple's target CPA or daily budget recommendations. |
| `list_apple_rejection_reasons` | apple_ads_read | Wants to know why Apple rejected an app's assets or a brand. |
| `search_apple_apps` | apple_ads_read | Wants to find an App Store app to promote and its adam id. |
| `search_apple_geo_locations` | apple_ads_read | Needs Apple Ads geo location ids, for example cities or regions for ad group targeting. |
| `search_apple_locations` | apple_ads_read | Wants the physical locations of an Apple Maps brand. |

## Add: preview first (confirm=false), apply after the user approves (confirm=true)

| Operation | Tool | Use it when |
|---|---|---|
| `add_apple_keywords` | apple_ads_create | Wants to add targeting keywords to an Apple Ads ad group. |
| `add_apple_negative_keywords` | apple_ads_create | Wants to block search terms with negative keywords in an Apple Ads campaign or ad group. |
| `create_apple_ad` | apple_ads_create | Wants to place an Apple Ads creative in an ad group as a new ad. |
| `create_apple_ad_account` | apple_ads_create | Wants a new Apple Ads ad account in the connected organization. |
| `create_apple_ad_group` | apple_ads_create | Wants a new ad group in an Apple Ads campaign; it is always created paused. |
| `create_apple_budget_order` | apple_ads_create | Wants a new Apple Ads budget order on a Line of Credit organization. |
| `create_apple_campaign` | apple_ads_create | Wants a new Apple Ads campaign for an App Store app or an Apple Maps brand; it is created paused. |
| `create_apple_creative` | apple_ads_create | Wants a new Apple Ads creative from a product page or Apple Maps assets. |
| `create_apple_location_group` | apple_ads_create | Wants a new Apple Maps location group for ad group targeting. |
| `upload_apple_asset` | apple_ads_create | Wants to upload an image as an Apple Ads asset, for example a brand image for Apple Maps. |

## Add or run: may apply at once, without a preview (describe it and get the user's approval first; if a preview comes back, call again with confirm=true)

| Operation | Tool | Use it when |
|---|---|---|
| `connect_apple_ads` | apple_ads_create | Wants to connect an Apple Ads (formerly Apple Search Ads) account. |

## Change, pause or delete: preview first (confirm=false), apply after the user approves (confirm=true)

| Operation | Tool | Use it when |
|---|---|---|
| `apply_apple_recommendations` | apple_ads_edit | Wants to apply Apple's target CPA or daily budget recommendations. |
| `delete_apple_ad` | apple_ads_edit | Explicitly wants an Apple Ads ad removed for good. |
| `delete_apple_ad_group` | apple_ads_edit | Explicitly wants an Apple Ads ad group removed for good. |
| `delete_apple_asset` | apple_ads_edit | Explicitly wants an uploaded Apple Ads asset removed. |
| `delete_apple_budget_order` | apple_ads_edit | Explicitly wants an Apple Ads budget order removed. |
| `delete_apple_campaign` | apple_ads_edit | Explicitly wants an Apple Ads campaign removed for good. |
| `delete_apple_creative` | apple_ads_edit | Explicitly wants an Apple Ads creative removed. |
| `delete_apple_keywords` | apple_ads_edit | Wants Apple Ads targeting keywords removed. |
| `delete_apple_location_group` | apple_ads_edit | Explicitly wants an Apple Maps location group removed. |
| `dismiss_apple_recommendations` | apple_ads_edit | Wants to dismiss Apple's target CPA or daily budget recommendations. |
| `remove_apple_negative_keywords` | apple_ads_edit | Wants Apple Ads negative keywords removed. |
| `update_apple_ad` | apple_ads_edit | Wants to rename an Apple Ads ad or start or pause it. |
| `update_apple_ad_account` | apple_ads_edit | Wants to rename an Apple Ads ad account or change its delegations. |
| `update_apple_ad_group` | apple_ads_edit | Wants to change an Apple Ads ad group's name, dates, status, bid, search match or targeting. |
| `update_apple_budget_order` | apple_ads_edit | Wants to change an Apple Ads budget order's amount, dates or funded ad accounts. |
| `update_apple_campaign` | apple_ads_edit | Wants to change an Apple Ads campaign's name, dates, targeting, bid strategy or other settings. |
| `update_apple_campaign_budget` | apple_ads_edit | Wants to change an Apple Ads campaign's daily budget. |
| `update_apple_campaign_status` | apple_ads_edit | Wants to start or pause an Apple Ads campaign. |
| `update_apple_creative` | apple_ads_edit | Wants to change an Apple Ads creative's name or spec. |
| `update_apple_keywords` | apple_ads_edit | Wants to change the bids or status of Apple Ads keywords. |
| `update_apple_location_group` | apple_ads_edit | Wants to change an Apple Maps location group. |
| `update_apple_negative_keywords` | apple_ads_edit | Wants to change the status of Apple Ads negative keywords. |
