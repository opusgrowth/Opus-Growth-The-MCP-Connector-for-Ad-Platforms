# Pinterest Ads: every operation

Generated from the tools' own descriptions. "Tool" is the platform tool that runs the operation on grouped connections (operation=<name>, params=<arguments>); on connections that list every operation as its own tool, call the operation name directly.

## Read (changes nothing)

| Operation | Tool | Use it when |
|---|---|---|
| `pinterest_ab_tests_list` | pinterest_ads_read | Wants the A/B tests of a Pinterest ad account or one test. |
| `pinterest_account_info` | pinterest_ads_read | Wants the details of one Pinterest ad account, its accepted terms or its allowed domains. |
| `pinterest_accounts_list` | pinterest_ads_read | Wants their connected Pinterest ad accounts with currency, country, time zone and business. |
| `pinterest_ad_groups_list` | pinterest_ads_read | Wants the ad groups of a Pinterest ad account or campaign with budget, bid, placement and targeting. |
| `pinterest_ad_settings_list` | pinterest_ads_read | Wants the excluded apps, dynamic titles or shareable campaign previews of a Pinterest ad account. |
| `pinterest_ads_list` | pinterest_ads_read | Wants the ads of a Pinterest ad account, campaign or ad group with their Pin, destination, status and review result. |
| `pinterest_api_reference` | pinterest_ads_read | You need Pinterest's documented fields, allowed values or request body to build the fields of another Pinterest tool. |
| `pinterest_audiences_list` | pinterest_ads_read | Wants the audiences or customer lists of a Pinterest ad account with type, size and status, or who an audience is. |
| `pinterest_billing_list` | pinterest_ads_read | Wants Pinterest billing data: invoices or order lines. |
| `pinterest_boards_list` | pinterest_ads_read | Wants the boards of the connected Pinterest account, their sections or their Pins. |
| `pinterest_business_access_list` | pinterest_ads_read | Wants to see who has access to their Pinterest business and its ad accounts. |
| `pinterest_business_report` | pinterest_ads_read | Wants one Pinterest report across the ad accounts of their business. |
| `pinterest_campaigns_list` | pinterest_ads_read | Wants the campaigns of a Pinterest ad account with objective, status, budget and schedule. |
| `pinterest_catalogs_list` | pinterest_ads_read | Wants Pinterest catalogs, feeds, feed processing errors, product groups, products or local inventory. |
| `pinterest_conversions_list` | pinterest_ads_read | Wants the Pinterest tags, custom conversion events or conversion event quality of an ad account. |
| `pinterest_estimate` | pinterest_ads_read | Wants a Pinterest estimate before launching: audience size, lowest accepted bid or expected delivery. |
| `pinterest_leads_list` | pinterest_ads_read | Wants the lead forms of a Pinterest ad account or the webhooks that receive its leads. |
| `pinterest_media_list` | pinterest_ads_read | Wants the uploaded videos or the business media library on Pinterest. |
| `pinterest_pins_list` | pinterest_ads_read | Wants the Pins of the connected Pinterest account, one Pin or the statistics of a Pin, for example to pick a Pin for an ad. |
| `pinterest_product_group_ads_list` | pinterest_ads_read | Wants the shopping ads of a Pinterest ad group, meaning the catalog product groups promoted there. |
| `pinterest_profile_info` | pinterest_ads_read | Wants the connected Pinterest profile: its statistics, top Pins, followers, claimed websites or businesses. |
| `pinterest_promotions_list` | pinterest_ads_read | Wants the promotions, creative overlays or overlay rules used on Pinterest shopping ads. |
| `pinterest_report` | pinterest_ads_read | Wants Pinterest performance: spend, impressions, clicks, conversions, checkouts and more by campaign, ad group, ad, product group or Pin. |
| `pinterest_report_options` | pinterest_ads_read | You need the metric names Pinterest reports accept, the saved report templates or whether a day's figures are final. |
| `pinterest_report_result` | pinterest_ads_read | Wants the status or rows of a Pinterest report or bulk change that was started earlier. |
| `pinterest_schedules_list` | pinterest_ads_read | Wants the scheduled budget or bid changes of Pinterest campaigns. |
| `pinterest_targeting_list` | pinterest_ads_read | Needs Pinterest targeting values, keywords, keyword search volume, related terms or saved targeting templates. |
| `pinterest_targeting_report` | pinterest_ads_read | Wants Pinterest performance split by keyword, interest, audience, country, region, age, gender, device or placement. |
| `pinterest_trends` | pinterest_ads_read | Wants to know what people search for on Pinterest now, by region, topic or product category. |

## Add: preview first (confirm=false), apply after the user approves (confirm=true)

| Operation | Tool | Use it when |
|---|---|---|
| `pinterest_ab_test_create` | pinterest_ads_create | Wants a new Pinterest A/B test that compares campaigns or ad groups. |
| `pinterest_account_create` | pinterest_ads_create | Explicitly wants a new Pinterest ad account. |
| `pinterest_ad_create` | pinterest_ads_create | Wants a new Pinterest ad from one of their existing Pins; it is always created paused. |
| `pinterest_ad_group_create` | pinterest_ads_create | Wants a new ad group in a Pinterest campaign; it is always created paused. |
| `pinterest_ad_preview_create` | pinterest_ads_create | Wants a link that shows how a Pinterest ad looks. |
| `pinterest_audience_create` | pinterest_ads_create | Wants a new Pinterest audience: website visitors, a customer list, engagement or a lookalike. |
| `pinterest_board_create` | pinterest_ads_create | Wants a new Pinterest board or a section in a board. |
| `pinterest_campaign_create` | pinterest_ads_create | Wants a new Pinterest campaign; it is always created paused and turned on later with pinterest_status_update. |
| `pinterest_conversion_create` | pinterest_ads_create | Wants a new Pinterest tag or custom conversion event. |
| `pinterest_media_library_create` | pinterest_ads_create | Wants uploaded files added to the media library of their Pinterest business. |
| `pinterest_media_upload` | pinterest_ads_create | Wants a video or image file uploaded to Pinterest from a public address. |
| `pinterest_product_group_ad_create` | pinterest_ads_create | Wants a Pinterest shopping ad that promotes a catalog product group; it is always created paused. |
| `pinterest_promotion_create` | pinterest_ads_create | Wants a new promotion, creative overlay or overlay rule for Pinterest shopping ads. |
| `pinterest_schedule_create` | pinterest_ads_create | Wants a bid multiplier scheduled for a Pinterest campaign. |
| `pinterest_targeting_create` | pinterest_ads_create | Wants to add keywords or negative keywords on Pinterest, or save a targeting template. |

## Add or run: may apply at once, without a preview (describe it and get the user's approval first; if a preview comes back, call again with confirm=true)

| Operation | Tool | Use it when |
|---|---|---|
| `connect_pinterest_ads` | pinterest_ads_create | Wants to connect a Pinterest Ads account. |

## Reports that save a result or start a report job (change nothing in the account; run them when the user asks for the report)

| Operation | Tool | Use it when |
|---|---|---|
| `pinterest_report_request` | pinterest_ads_create | Wants a Pinterest report older than 90 days, a saved report template, a catalog report or a bulk export. |

## Change, pause or delete: preview first (confirm=false), apply after the user approves (confirm=true)

| Operation | Tool | Use it when |
|---|---|---|
| `pinterest_ab_test_update` | pinterest_ads_edit | Wants to change the name, dates, metrics or versions of a Pinterest A/B test. |
| `pinterest_ad_group_update` | pinterest_ads_edit | Wants to change a Pinterest ad group's name, targeting, schedule, placement or bid strategy. |
| `pinterest_ad_settings_update` | pinterest_ads_edit | Wants to change the excluded apps or dynamic titles of a Pinterest ad account or ad group. |
| `pinterest_ad_update` | pinterest_ads_edit | Wants to change a Pinterest ad's name, destination address, call to action or tracking. |
| `pinterest_audience_update` | pinterest_ads_edit | Wants to change or share a Pinterest audience, or add or remove people in a customer list. |
| `pinterest_board_update` | pinterest_ads_edit | Wants to change the name, description or privacy of a Pinterest board or section. |
| `pinterest_budget_update` | pinterest_ads_edit | Wants to change the budget of a Pinterest campaign or ad group, or the bid of an ad group. |
| `pinterest_bulk_update` | pinterest_ads_edit | Wants many Pinterest campaigns, ad groups, ads or keywords created or changed in one request. |
| `pinterest_business_access_create` | pinterest_ads_edit | Wants to invite a person or partner to their Pinterest business or ask for access to an ad account. |
| `pinterest_business_access_remove` | pinterest_ads_edit | Explicitly wants a person's or partner's access to their Pinterest business removed. |
| `pinterest_business_access_update` | pinterest_ads_edit | Wants to change the role or asset access of a person or partner in their Pinterest business. |
| `pinterest_campaign_update` | pinterest_ads_edit | Wants to change a Pinterest campaign's name, dates, tracking or other settings. |
| `pinterest_catalog_create` | pinterest_ads_edit | Wants a new Pinterest catalog, product feed or product group. |
| `pinterest_catalog_update` | pinterest_ads_edit | Wants to change a Pinterest catalog, feed, product group, products or local inventory, or import a feed now. |
| `pinterest_conversion_events_send` | pinterest_ads_edit | Wants to send conversion events to the Pinterest Conversions API. |
| `pinterest_conversion_update` | pinterest_ads_edit | Wants to change a custom conversion event on Pinterest. |
| `pinterest_delete` | pinterest_ads_edit | Explicitly wants a Pinterest Pin, board, feed, product group, promotion, conversion event or similar object deleted. |
| `pinterest_media_library_update` | pinterest_ads_edit | Wants to change the name or tags of a file in the Pinterest media library. |
| `pinterest_notification_send` | pinterest_ads_edit | Explicitly wants a notification sent to their own connected Pinterest account. |
| `pinterest_pin_update` | pinterest_ads_edit | Wants to change the title, description, link or product tags of one of their Pins, or save it to another board. |
| `pinterest_product_group_ad_update` | pinterest_ads_edit | Wants to change the tracking or creative settings of a Pinterest shopping ad. |
| `pinterest_profile_update` | pinterest_ads_edit | Wants to claim a website on Pinterest or follow a Pinterest user from the connected profile. |
| `pinterest_promotion_update` | pinterest_ads_edit | Wants to change a Pinterest promotion, creative overlay or overlay rule. |
| `pinterest_schedule_update` | pinterest_ads_edit | Wants to change or cancel a scheduled bid multiplier of a Pinterest campaign. |
| `pinterest_status_update` | pinterest_ads_edit | Wants to start, pause or archive Pinterest campaigns, ad groups, ads or shopping ads. |
| `pinterest_targeting_update` | pinterest_ads_edit | Wants to change or remove Pinterest keywords or a targeting template. |
