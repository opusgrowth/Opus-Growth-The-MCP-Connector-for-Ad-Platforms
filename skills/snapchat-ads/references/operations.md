# Snapchat Ads: every operation

Generated from the tools' own descriptions. "Tool" is the platform tool that runs the operation on grouped connections (operation=<name>, params=<arguments>); on connections that list every operation as its own tool, call the operation name directly.

## Read (changes nothing)

| Operation | Tool | Use it when |
|---|---|---|
| `estimate_snapchat_audience_size` | snapchat_ads_read | Wants the estimated reach of a Snapchat ad squad's targeting. |
| `estimate_snapchat_bid` | snapchat_ads_read | Wants Snapchat's suggested bid range for an ad squad or a planned targeting. |
| `get_snapchat_ad_account` | snapchat_ads_read | Wants the details of one Snapchat ad account, such as billing, funding sources or spend cap. |
| `get_snapchat_organization` | snapchat_ads_read | Wants the details of the Snapchat organization that holds an ad account. |
| `list_snapchat_ad_accounts` | snapchat_ads_read | Wants their connected Snapchat ad accounts with roles, currency and time zone. |
| `list_snapchat_ad_squads` | snapchat_ads_read | Wants the ad squads (ad sets) of a Snapchat account or campaign with targeting, bids and budgets. |
| `list_snapchat_ads` | snapchat_ads_read | Wants the ads of a Snapchat account, campaign or ad squad with review status and rejection reasons. |
| `list_snapchat_audiences` | snapchat_ads_read | Wants the Snapchat audience segments of an ad account, such as customer lists and lookalikes. |
| `list_snapchat_campaigns` | snapchat_ads_read | Wants the campaigns of a Snapchat ad account with status, objective and budgets. |
| `list_snapchat_creatives` | snapchat_ads_read | Wants the Snapchat creatives of an ad account with headline, call to action and media. |
| `list_snapchat_media` | snapchat_ads_read | Wants the images and videos uploaded to a Snapchat ad account. |
| `list_snapchat_pixels` | snapchat_ads_read | Wants the Snap Pixel of a Snapchat ad account and its status. |
| `search_snapchat_targeting` | snapchat_ads_read | Needs Snapchat targeting values such as countries, regions, interests or devices for an ad squad. |
| `snapchat_api_reference` | snapchat_ads_read | You need Snap's documented attributes, allowed values or limits to build the fields of another Snapchat tool. |
| `snapchat_performance_report` | snapchat_ads_read | Wants Snapchat performance: spend, impressions, swipes, video views and conversions by account, campaign, ad squad or ad. |

## Add: preview first (confirm=false), apply after the user approves (confirm=true)

| Operation | Tool | Use it when |
|---|---|---|
| `add_snapchat_audience_users` | snapchat_ads_create | Wants to add people to a Snapchat customer list. |
| `create_snapchat_ad` | snapchat_ads_create | Wants a new Snapchat ad from an existing creative in an ad squad. |
| `create_snapchat_ad_squad` | snapchat_ads_create | Wants a new Snapchat ad squad (ad set) in a campaign; it is always created paused. |
| `create_snapchat_audience` | snapchat_ads_create | Wants a new Snapchat audience segment. |
| `create_snapchat_campaign` | snapchat_ads_create | Wants a new Snapchat campaign; it is created paused. |
| `create_snapchat_creative` | snapchat_ads_create | Wants a new Snapchat creative from uploaded media. |
| `upload_snapchat_media` | snapchat_ads_create | Wants to upload an image or video to a Snapchat ad account for creatives. |

## Add or run: may apply at once, without a preview (describe it and get the user's approval first; if a preview comes back, call again with confirm=true)

| Operation | Tool | Use it when |
|---|---|---|
| `connect_snapchat_ads` | snapchat_ads_create | Wants to connect a Snapchat Ads account. |

## Reports that save a result or start a report job (change nothing in the account; run them when the user asks for the report)

| Operation | Tool | Use it when |
|---|---|---|
| `create_snapchat_report_job` | snapchat_ads_create | Wants a Snapchat CSV export or a daily or hourly report longer than one normal call covers. |

## Change, pause or delete: preview first (confirm=false), apply after the user approves (confirm=true)

| Operation | Tool | Use it when |
|---|---|---|
| `delete_snapchat_ad` | snapchat_ads_edit | Explicitly wants a Snapchat ad removed for good. |
| `delete_snapchat_ad_squad` | snapchat_ads_edit | Explicitly wants a Snapchat ad squad removed for good. |
| `delete_snapchat_audience` | snapchat_ads_edit | Explicitly wants a Snapchat audience segment removed. |
| `delete_snapchat_campaign` | snapchat_ads_edit | Explicitly wants a Snapchat campaign removed for good. |
| `remove_snapchat_audience_users` | snapchat_ads_edit | Wants to remove people from a Snapchat customer list. |
| `update_snapchat_ad` | snapchat_ads_edit | Wants to rename a Snapchat ad, start or pause it, or change its tracking URLs. |
| `update_snapchat_ad_squad` | snapchat_ads_edit | Wants to change a Snapchat ad squad's targeting, bid, schedule, placement or other settings. |
| `update_snapchat_ad_squad_budget` | snapchat_ads_edit | Wants to change a Snapchat ad squad's daily or lifetime budget. |
| `update_snapchat_ad_squad_status` | snapchat_ads_edit | Wants to start or pause a Snapchat ad squad. |
| `update_snapchat_audience` | snapchat_ads_edit | Wants to change a Snapchat audience segment's name, description or retention. |
| `update_snapchat_campaign` | snapchat_ads_edit | Wants to change a Snapchat campaign's name, dates or other settings. |
| `update_snapchat_campaign_budget` | snapchat_ads_edit | Wants to change a Snapchat campaign's daily or lifetime spend cap. |
| `update_snapchat_campaign_status` | snapchat_ads_edit | Wants to start or pause a Snapchat campaign. |
| `update_snapchat_creative` | snapchat_ads_edit | Wants to change a Snapchat creative. |
