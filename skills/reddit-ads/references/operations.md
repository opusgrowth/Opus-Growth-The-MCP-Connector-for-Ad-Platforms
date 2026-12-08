# Reddit Ads: every operation

Generated from the tools' own descriptions. "Tool" is the platform tool that runs the operation on grouped connections (operation=<name>, params=<arguments>); on connections that list every operation as its own tool, call the operation name directly.

## Read (changes nothing)

| Operation | Tool | Use it when |
|---|---|---|
| `check_reddit_targeting` | reddit_ads_read | Wants Reddit keyword suggestions, a brand-safety check of keywords, or a validation of location ids. |
| `get_reddit_ad_account` | reddit_ads_read | Wants the details of one Reddit ad account, such as attribution windows, excluded communities, billing address or verified spend. |
| `get_reddit_business` | reddit_ads_read | Wants the details of the Reddit business that owns an ad account. |
| `get_reddit_change_history` | reddit_ads_read | Wants to know who changed what and when in a Reddit ad account. |
| `get_reddit_data_deletion_job` | reddit_ads_read | Wants the status of a Reddit data deletion request. |
| `get_reddit_forecast` | reddit_ads_read | Wants a Reddit estimate before launching: audience size, reach, delivery, budget curves or a suggested bid. |
| `get_reddit_report` | reddit_ads_read | Wants Reddit performance: spend, impressions, clicks, conversions and more by campaign, ad group, ad, community, country or day. |
| `list_reddit_accounts` | reddit_ads_read | Wants their connected Reddit ad accounts and businesses with currency, time zone and status. |
| `list_reddit_ad_groups` | reddit_ads_read | Wants the ad groups of a Reddit ad account or campaign with bids, budget, targeting and schedule. |
| `list_reddit_ads` | reddit_ads_read | Wants the ads of a Reddit ad account, campaign or ad group with their post, click URL and review status. |
| `list_reddit_audiences` | reddit_ads_read | Wants the custom or saved audiences of a Reddit ad account with type, status and size. |
| `list_reddit_billing` | reddit_ads_read | Wants Reddit billing data: funding instruments, invoices, settlements, credit lines or legal entities. |
| `list_reddit_campaigns` | reddit_ads_read | Wants the campaigns of a Reddit ad account with objective, status, budget and bid strategy. |
| `list_reddit_catalogs` | reddit_ads_read | Wants Reddit product catalogs, feeds, product sets, products or feed import results. |
| `list_reddit_creative_assets` | reddit_ads_read | Wants the images, videos, headlines and calls to action in a Reddit profile's asset library, or the status of an asset upload. |
| `list_reddit_pixels` | reddit_ads_read | Wants the Reddit pixels of an ad account or business and their health, event activity or data quality. |
| `list_reddit_posts` | reddit_ads_read | Wants a Reddit profile's posts, one post, or the status of a post creation job. |
| `list_reddit_profiles` | reddit_ads_read | Needs the Reddit profiles that post ads, for example a profile id for posts, assets or catalog ads. |
| `list_reddit_split_tests` | reddit_ads_read | Wants the split tests of a Reddit ad account, one test, or its results. |
| `list_reddit_targeting` | reddit_ads_read | Needs Reddit targeting values such as communities, interests, locations, devices, languages or time zones. |
| `reddit_api_reference` | reddit_ads_read | You need Reddit's documented fields, allowed values or request body to build the fields of another Reddit tool. |

## Add: preview first (confirm=false), apply after the user approves (confirm=true)

| Operation | Tool | Use it when |
|---|---|---|
| `create_reddit_ad` | reddit_ads_create | Wants a new Reddit ad from a post in an ad group; it is always created paused and turned on later with update_reddit_status. |
| `create_reddit_ad_group` | reddit_ads_create | Wants a new ad group in a Reddit campaign; it is always created paused and turned on later with update_reddit_status. |
| `create_reddit_campaign` | reddit_ads_create | Wants a new Reddit campaign; it is always created paused and turned on later with update_reddit_status. |
| `create_reddit_custom_audience` | reddit_ads_create | Wants a new Reddit custom audience: a customer list, pixel retargeting or engagement retargeting. |
| `create_reddit_pixel` | reddit_ads_create | Wants a new Reddit pixel in a business for one or more ad accounts. |
| `create_reddit_saved_audience` | reddit_ads_create | Wants to save a reusable Reddit targeting set for ad groups. |
| `create_reddit_split_test` | reddit_ads_create | Wants a new Reddit split test; it is created as a draft. |
| `send_reddit_conversion_events` | reddit_ads_create | Wants to send conversion events to Reddit's Conversions API for a pixel. |
| `upload_reddit_creative_assets` | reddit_ads_create | Wants to add images, videos, headlines or calls to action to a Reddit profile's asset library. |

## Add or run: may apply at once, without a preview (describe it and get the user's approval first; if a preview comes back, call again with confirm=true)

| Operation | Tool | Use it when |
|---|---|---|
| `connect_reddit_ads` | reddit_ads_create | Wants to connect a Reddit Ads account. |

## Change, pause or delete: preview first (confirm=false), apply after the user approves (confirm=true)

| Operation | Tool | Use it when |
|---|---|---|
| `create_reddit_catalog_item` | reddit_ads_edit | Wants a new Reddit product catalog, feed or product set. |
| `create_reddit_data_deletion_job` | reddit_ads_edit | Wants Reddit to delete a person's advertising data for a privacy request. |
| `create_reddit_post` | reddit_ads_edit | Wants a new Reddit post (image, video, carousel, text or promoted community post) to use in an ad. |
| `delete_reddit_catalog_item` | reddit_ads_edit | Explicitly wants a Reddit product catalog, feed or product set deleted. |
| `delete_reddit_creative_asset` | reddit_ads_edit | Explicitly wants an asset removed from a Reddit asset library. |
| `delete_reddit_custom_audience` | reddit_ads_edit | Explicitly wants a Reddit custom audience deleted. |
| `delete_reddit_entity` | reddit_ads_edit | Explicitly wants a Reddit campaign, ad group or ad deleted. |
| `delete_reddit_products` | reddit_ads_edit | Explicitly wants products removed from a Reddit catalog. |
| `update_reddit_ad` | reddit_ads_edit | Wants to change a Reddit ad's name, post, click URL, trackers or preview. |
| `update_reddit_ad_account` | reddit_ads_edit | Wants to rename a Reddit ad account or change its attribution windows, excluded communities or excluded keywords. |
| `update_reddit_ad_group` | reddit_ads_edit | Wants to change a Reddit ad group's name, targeting, bid, budget, pixel or schedule. |
| `update_reddit_audience_users` | reddit_ads_edit | Wants to add people to or remove people from a Reddit customer list. |
| `update_reddit_budget` | reddit_ads_edit | Wants to change the daily or lifetime budget of a Reddit campaign or ad group. |
| `update_reddit_campaign` | reddit_ads_edit | Wants to change a Reddit campaign's name, budget, bid, dates or schedule. |
| `update_reddit_catalog_item` | reddit_ads_edit | Wants to change a Reddit product catalog, feed or product set. |
| `update_reddit_creative_asset` | reddit_ads_edit | Wants to rename an asset in a Reddit asset library. |
| `update_reddit_pixel` | reddit_ads_edit | Wants to rename a Reddit pixel or change its automatic matching or signal collection. |
| `update_reddit_post` | reddit_ads_edit | Wants to turn comments on or off for a Reddit post. |
| `update_reddit_saved_audience` | reddit_ads_edit | Wants to change a Reddit saved audience's name, status or targeting. |
| `update_reddit_split_test` | reddit_ads_edit | Wants to launch, rename, extend or cancel a Reddit split test. |
| `update_reddit_status` | reddit_ads_edit | Wants to start, pause or archive a Reddit campaign, ad group or ad. |
| `upsert_reddit_products` | reddit_ads_edit | Wants to add or update products in a Reddit catalog. |
