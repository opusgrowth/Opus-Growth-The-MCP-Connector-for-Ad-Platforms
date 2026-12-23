# Tool catalog

Every tool exposed by the Opus Growth MCP connector (`https://mcp.opus-growth.com/mcp`).

Type: `read` reads data, `write` changes something, `destroy` can delete or discard data.
`write` and `destroy` tools that take a `confirm` parameter (most ad account tools) return a **preview
first** and apply only with `confirm=true`, after you approve. Tools without a `confirm` parameter (for example website,
WordPress and Search Console actions) apply when they are called, so your AI app describes the change and
asks for your approval before calling them. `SEO credits` marks tools that spend SEO credits;
`side effect` marks reads that also create or delete something (a report, a report job, a stored snapshot,
or old captured clicks).

Claude's directory connector and the Claude plugin in this repository connect to `https://mcp.opus-growth.com/mcp/claude`, which offers
these tools except the ones Claude's directory does not list (generic executors such as shell and SQL, the tool
gateway, subscription checkout and a few others) and the three that take a password, code or key for another service: `configure_site_smtp` (website
contact-form mailbox), `gbp_complete_verification` (Business Profile verification code) and `connect_chatgpt_ads`
(ChatGPT Ads API key, entered in the Opus Growth panel instead). ChatGPT does not list these three either.

## Google Ads + account & website operations

| Tool | What it does | Type |
|---|---|---|
| `account_audit` | Account Audit | read |
| `add_keywords` | Add Keywords | write |
| `add_negative_keyword` | Add Negative Keyword | write |
| `list_ip_exclusions` | List IP Exclusions | read |
| `block_ip_addresses` | Block IP Addresses | write |
| `unblock_ip_addresses` | Unblock IP Addresses | write |
| `fraud_setup` | Fraud Tag Setup | write |
| `fraud_scan` | Scan for Click Fraud | read · side effect: deletes captured clicks older than 90 days for all of the user's accounts |
| `add_pmax_images` | Add PMax Images | write |
| `apply_recommendation` | Apply Recommendation | write |
| `budget_pacing_alerts` | Budget Pacing Alerts | read |
| `client_report` | Client Report (White-Label) | read |
| `client_report_link` | Shareable Report Link | write |
| `looker_studio_report` | Data Studio (Looker Studio) Report | read · side effect |
| `marketing_report_pdf` | Marketing Report PDF | read · side effect |
| `looker_studio_settings` | Data Studio (Looker Studio) Settings | write |
| `competitor_ads` | Competitor Ads | read |
| `conversion_tracking_health` | Conversion Tracking Health | read |
| `create_ad_group` | Create Ad Group | write |
| `copy_ad_group` | Copy Ad Group | write |
| `create_app_campaign` | Create App Campaign | write |
| `create_customer_match_audience` | Create Customer Match Audience | write |
| `create_demand_gen_campaign` | Create Demand Gen Campaign | write |
| `create_lookalike_audience` | Create Lookalike Audience | write |
| `create_pmax_campaign` | Create Performance Max Campaign | write |
| `create_responsive_search_ad` | Create Responsive Search Ad | write |
| `create_search_campaign` | Create Search Campaign | write |
| `create_trial_site` | Create Free Trial Website | write |
| `create_website_audience` | Create Website Audience | write |
| `dismiss_recommendations` | Dismiss Recommendation | write |
| `manage_recommendation_auto_apply` | Recommendation Auto-Apply (list / turn off) | write |
| `get_ad_details` | Ad Details | read |
| `get_ad_schedule` | Ad Schedule | read |
| `get_campaign_targeting` | Campaign Targeting | read |
| `get_change_history` | Change History | read |
| `get_conversion_settings` | Conversion Settings | read |
| `get_conversion_tags` | Read Conversion Tag | read |
| `get_connection_status` | Connected Services | read |
| `list_ad_policy_issues` | List Ad Policy Issues | read |
| `list_conversion_actions` | List Conversion Actions | read |
| `list_conversion_goals` | Read Conversion Goals | read |
| `update_conversion_goal` | Update Conversion Goal (primary/secondary) | write |
| `create_google_ads_account` | Create Google Ads Account (under MCC) | write |
| `download_meta_leads` | Download Meta Lead Answers | read |
| `list_custom_conversion_goals` | Read Custom Conversion Goals | read |
| `update_custom_conversion_goal` | Update Custom Conversion Goal | write |
| `create_custom_conversion_goal` | Create Custom Conversion Goal | write |
| `set_call_reporting` | Call Reporting Settings | write |
| `get_pmax_assets` | PMax Assets | read |
| `get_shared_negative_list` | Shared Negative List | read |
| `impression_share_analysis` | Impression Share Analysis | read |
| `instant_audit` | Instant Audit | read |
| `keyword_opportunities` | Keyword Opportunities | read |
| `keyword_quality_report` | Keyword Quality Report | read |
| `keyword_planner` | Keyword Planner | read |
| `keyword_historical_metrics` | Keyword Historical Metrics | read |
| `google_ads_query` | Google Ads Query (GAQL) | read |
| `account_snapshot` | Account Snapshot | read |
| `meta_insights_query` | Meta Insights Query | read |
| `tiktok_report_query` | TikTok Report Query | read |
| `microsoft_report_query` | Microsoft Ads Report Query | read |
| `keyword_report` | Keyword Report | read |
| `list_ad_extensions` | Campaign Extensions | read |
| `list_assets` | Asset Library | read |
| `list_audiences` | List Audiences | read |
| `list_entities` | List Entities | read |
| `list_experiments` | List Experiments | read |
| `manage_experiment` | Create & Run Experiment | write |
| `create_display_campaign` | Create Display Campaign | write |
| `create_shopping_campaign` | Create Shopping Campaign | write |
| `set_shopping_listing_groups` | Set Shopping Listing Groups | write |
| `create_responsive_display_ad` | Create Responsive Display Ad | write |
| `list_extension_assets` | List Extension Assets | read |
| `list_negative_keywords` | Negative Keywords | read |
| `list_recommendations` | Google Ads Recommendations | read |
| `list_servers` | List Hosting Servers | read |
| `list_shared_negative_lists` | Shared Negative Lists | read |
| `manage_audience_targeting` | Attach/Remove/Exclude Audience Targeting | write |
| `manage_bidding_strategies` | Set Bid Strategy | write |
| `manage_portfolio_bidding_strategy` | Portfolio (Shared) Bid Strategy | write |
| `manage_campaign_proximity` | Manage Campaign Proximity (radius targeting) | write |
| `manage_device_targeting` | Manage Device Targeting (bid adjustments) | write |
| `manage_campaign_settings` | Campaign Settings (network/location type/tracking/AI Max for Search) | write |
| `manage_conversion_actions` | Create Conversion Action | write |
| `manage_extension_assets` | Add Extension Assets | write |
| `create_lead_form` | Create Lead Form | write |
| `list_lead_form_submissions` | Lead Form Submissions | read |
| `add_location_assets` | Add Location Assets | write |
| `manage_keywords` | Manage Keywords | write |
| `manage_shared_negative_list` | Manage Shared Negative List | write |
| `marketing_insights` | Marketing Opportunities | read |
| `marketing_overview` | Marketing Overview (Funnel) | read |
| `get_report` | Unified Performance Report | read |
| `describe` | Describe Platform Capabilities | read |
| `pause_campaign` | Pause Campaign | write |
| `performance_report` | Performance Report | read |
| `portfolio_report` | Portfolio Report (Multi-Account) | read |
| `provide_contact_details` | Provide Contact Details | write |
| `remove_extension_assets` | Remove Extension Assets | write |
| `remove_negative_keyword` | Remove Negative Keyword | write |
| `rsa_asset_performance` | RSA Ad Strength & Asset Performance | read |
| `search_terms_report` | Search Terms Report | read |
| `set_ad_schedule` | Set Ad Schedule | write |
| `set_campaign_budget` | Set Campaign Budget | write |
| `set_campaign_targeting` | Set Campaign Targeting | write |
| `set_ad_group_targeting` | Set Ad Group Targeting | write |
| `set_conversion_settings` | Conversion Value/Count Settings | write |
| `site_info` | Hosting Server Info | read |
| `site_release_status` | Read Website Release Safety | read |
| `site_create_release_tag` | Create Source Release Tag | write |
| `site_list_files` | List Website Files | read |
| `site_preview` | Preview Site Screenshot | read |
| `site_read_file` | Read Website File | read |
| `site_versions` | List Website Versions | read |
| `site_edit_file` | Edit Website File | write |
| `site_restore` | Restore Website Version | write |
| `site_run_command` | Run Server Command | destroy |
| `site_command_status` | Background Command Status | read |
| `site_db_query` | Query Website Database | read |
| `site_db_execute` | Run Database Statement | write |
| `site_db_backup` | Back Up Website Database | write |
| `site_db_restore` | Restore Website Database | write |
| `deploy_site_zip` | Deploy Site From ZIP | write |
| `site_rebuild` | Rebuild Site From Source | write |
| `configure_site_smtp` | Set Up Site Contact-Form Email | write |
| `site_redirects` | Manage Website Redirects | write |
| `site_block_paths` | Block Website Paths | write |
| `site_dns_records` | Domain DNS Records | write |
| `site_headers` | Site Response Headers | write |
| `site_purge_cache` | Clear Website Edge Cache | write |
| `site_tag_gateway` | Site Google Tag Gateway | write |
| `site_csp_reports` | Site CSP Violation Reports | read |
| `site_form_submissions` | Site Contact-Form Submissions | read |
| `site_read_url` | Read Live Page | read |
| `manage_business_name` | Set Campaign Business Name | write |
| `manage_business_logo` | Set Campaign Business Logo | write |
| `chatgpt_ads_status` | ChatGPT Ads Status | write |
| `create_chatgpt_ads_campaign` | Create ChatGPT Ads Campaign | write |
| `create_chatgpt_ads_ad_group` | Create ChatGPT Ads Ad Group | write |
| `create_chatgpt_ads_ad` | Create ChatGPT Ads Ad | write |
| `connect_chatgpt_ads` | Connect ChatGPT Ads | write |
| `manage_chatgpt_ads_accounts` | Manage ChatGPT Ads Accounts | write |
| `update_chatgpt_ads_campaign` | Update ChatGPT Ads Campaign | write |
| `update_chatgpt_ads_ad_group` | Update ChatGPT Ads Ad Group | write |
| `update_chatgpt_ads_ad` | Update ChatGPT Ads Ad | write |
| `chatgpt_ads_ad_preview` | ChatGPT Ads Ad Preview | read |
| `diagnose_chatgpt_ads_delivery` | Diagnose ChatGPT Ads Delivery | read |
| `chatgpt_ads_spend_limits` | ChatGPT Ads Spend Limits | read |
| `manage_chatgpt_ads_spend_limit` | Manage ChatGPT Ads Spend Limit | write |
| `chatgpt_ads_geo_lookup` | ChatGPT Ads Location Lookup | read |
| `chatgpt_ads_conversion_setup` | ChatGPT Ads Conversion Setup | read |
| `create_chatgpt_ads_event_setting` | Create ChatGPT Ads Conversion Event | write |
| `chatgpt_ads_insights` | ChatGPT Ads Insights | read |
| `chatgpt_ads_details` | ChatGPT Ads Object Details | read |
| `extension_asset_performance` | Extension Asset Performance | read |
| `gbp_list_photos` | GBP List Photos | read |
| `geo_target_search` | Geo Target Search | read |
| `get_meta_ad_creative` | Read Meta Ad Creative | read |
| `select_google_resource` | Switch Selected Google Resource | write |
| `select_ad_account` | Authorize Ad Account | write |
| `list_sites` | List Websites On Server | read |
| `add_site` | Add Website To Server | write |
| `remove_site` | Remove Website From Server | write |
| `site_write_file` | Write Website File | write |
| `site_fetch` | Fetch File To Site | write |
| `smart_negative_keywords` | Smart Negative Keywords | read |
| `update_ad_status` | Update Ad Status | write |
| `update_campaign_status` | Update Campaign Status | write |
| `update_campaign` | Update Campaign | write |
| `update_ad_group_status` | Update Ad Group Status | write |
| `update_ad_group` | Update Ad Group | write |
| `update_sitelink` | Update Sitelink (text / descriptions / URL) | write |
| `update_conversion_action` | Update Conversion Action (primary/secondary) | write |
| `update_pmax_asset_group` | Update PMax Asset Group | write |
| `manage_pmax_audience_signal` | Add/Remove PMax Audience Signal | write |
| `create_pmax_asset_group` | Create PMax Asset Group | write |
| `manage_pmax_search_themes` | Add/Remove PMax Search Themes | write |
| `set_campaign_conversion_goal` | Set Campaign Conversion Goal | write |
| `update_pmax_assets` | Update PMax Assets | write |
| `update_rsa` | Update Responsive Search Ad | write |
| `upload_conversion_adjustments` | Adjust Conversions (refund/restate) | write |
| `upload_image_asset` | Upload Image Asset | write |
| `upload_offline_conversions` | Upload Offline Conversions | write |

## Microsoft Advertising

| Tool | What it does | Type |
|---|---|---|
| `add_microsoft_ad_extensions` | Add Microsoft Ad Extensions | write |
| `add_microsoft_ad_schedule` | Microsoft Ad Schedule | write |
| `add_microsoft_demographic_target` | Microsoft Demographic Target | write |
| `add_microsoft_device_target` | Microsoft Device Target | write |
| `add_microsoft_keywords` | Add Microsoft Keywords | write |
| `add_microsoft_location_target` | Microsoft Location Target | write |
| `add_microsoft_negative_keywords` | Add Microsoft Negative Keywords | write |
| `connect_microsoft_ads` | Connect Microsoft Advertising | write |
| `create_microsoft_ad_group` | Create Microsoft Ad Group | write |
| `create_microsoft_campaign` | Create Microsoft Campaign | write |
| `create_microsoft_conversion_goal` | Create Microsoft Conversion Goal | write |
| `create_microsoft_remarketing_list` | Microsoft Remarketing Audience | write |
| `create_microsoft_responsive_search_ad` | Create Microsoft RSA | write |
| `create_microsoft_uet_tag` | Create Microsoft UET Tag | write |
| `list_microsoft_labels` | Microsoft Ads Labels | read |
| `create_microsoft_label` | Create Microsoft Ads Label | write |
| `apply_microsoft_labels` | Apply or Remove Microsoft Ads Labels | write |
| `delete_microsoft_audience` | Delete Microsoft Audience | destroy |
| `delete_microsoft_campaign` | Delete Microsoft Campaign | destroy |
| `list_microsoft_accounts` | Microsoft Ad Accounts | read |
| `list_microsoft_ad_extensions` | List Microsoft Ad Extensions | read |
| `list_microsoft_ad_groups` | Microsoft Ad Groups | read |
| `list_microsoft_ads` | Microsoft Ads | read |
| `list_microsoft_audiences` | Microsoft Audiences | read |
| `list_microsoft_campaigns` | Microsoft Campaigns | read |
| `list_microsoft_conversion_goals` | Microsoft Conversion Goals | read |
| `list_microsoft_keywords` | Microsoft Keywords | read |
| `list_microsoft_negative_keywords` | List Microsoft Negative Keywords | read |
| `list_microsoft_uet_tags` | Microsoft UET Tags | read |
| `microsoft_entity_performance_report` | Microsoft Breakdown Report | read |
| `microsoft_location_search` | Microsoft Location Search | read |
| `microsoft_performance_report` | Microsoft Performance Report | read |
| `microsoft_change_history` | Microsoft Change History | read |
| `microsoft_search_terms_report` | Microsoft Search Terms Report | read |
| `remove_microsoft_ad_extensions` | Remove Microsoft Ad Extensions | write |
| `remove_microsoft_ad_schedule` | Remove Microsoft Ad Schedule | write |
| `remove_microsoft_negative_keywords` | Remove Microsoft Negative Keywords | write |
| `set_microsoft_bid_strategy` | Microsoft Bid Strategy | write |
| `list_microsoft_portfolio_bid_strategies` | Microsoft Portfolio Bid Strategies | read |
| `create_microsoft_portfolio_bid_strategy` | Create Microsoft Portfolio Bid Strategy | write |
| `update_microsoft_portfolio_bid_strategy` | Update Microsoft Portfolio Bid Strategy | write |
| `assign_microsoft_portfolio_bid_strategy` | Assign Microsoft Portfolio Bid Strategy | write |
| `delete_microsoft_portfolio_bid_strategy` | Delete Microsoft Portfolio Bid Strategy | destroy |
| `update_microsoft_ad_group` | Update Microsoft Ad Group | write |
| `update_microsoft_ad_group_status` | Microsoft Ad Group Status | write |
| `update_microsoft_ad_status` | Microsoft Ad Status | write |
| `update_microsoft_campaign_budget` | Microsoft Campaign Budget | write |
| `update_microsoft_campaign` | Update Microsoft Campaign | write |
| `attach_microsoft_negative_list` | Attach Microsoft Negative Keyword List | write |
| `update_microsoft_campaign_status` | Microsoft Campaign Status | write |
| `update_microsoft_keyword` | Update Microsoft Keyword | write |
| `update_microsoft_responsive_search_ad` | Update Microsoft Responsive Search Ad | write |
| `update_microsoft_sitelink` | Update Microsoft Sitelink | write |
| `upload_microsoft_offline_conversions` | Upload Microsoft Offline Conversions | write |

## TikTok Ads

| Tool | What it does | Type |
|---|---|---|
| `connect_tiktok_ads` | Connect TikTok Ads | write |
| `create_tiktok_ad` | Create TikTok Ad | write |
| `create_tiktok_adgroup` | Create TikTok Ad Group | write |
| `create_tiktok_campaign` | Create TikTok Campaign | write |
| `create_tiktok_identity` | Create TikTok Ad Identity | write |
| `create_tiktok_lookalike_audience` | Create TikTok Lookalike Audience | write |
| `list_tiktok_ad_accounts` | TikTok Ad Accounts | read |
| `list_tiktok_adgroups` | TikTok Ad Groups | read |
| `list_tiktok_ads` | TikTok Ads | read |
| `tiktok_ad_review` | TikTok Ad Review | read |
| `list_tiktok_videos` | TikTok Video Library | read |
| `list_tiktok_posts` | TikTok Organic Posts | read |
| `list_tiktok_audiences` | TikTok Audiences | read |
| `list_tiktok_bc_advertisers` | TikTok BC Ad Accounts | read |
| `list_tiktok_business_centers` | TikTok Business Centers | read |
| `list_tiktok_campaigns` | TikTok Campaigns | read |
| `list_tiktok_identities` | TikTok Identities | read |
| `list_tiktok_auto_messages` | TikTok Welcome-Chat Templates | read |
| `create_tiktok_auto_message` | Create TikTok Welcome-Chat Template | write |
| `create_tiktok_pixel` | Create TikTok Pixel | write |
| `list_tiktok_pixels` | TikTok Pixels | read |
| `send_tiktok_conversion_event` | Send TikTok Conversion Event (Events API) | write |
| `tiktok_campaign_report` | TikTok Performance Report | read |
| `tiktok_region_search` | TikTok Location Search | read |
| `tiktok_targeting_search` | TikTok Targeting Search | read |
| `update_tiktok_ad_status` | Update TikTok Ad Status | write |
| `update_tiktok_ad` | Update TikTok Ad Creative | write |
| `update_tiktok_adgroup` | Update TikTok Ad Group Targeting | write |
| `update_tiktok_adgroup_budget` | Update TikTok Ad Group Budget | write |
| `update_tiktok_adgroup_status` | Update TikTok Ad Group Status | write |
| `update_tiktok_campaign` | Update TikTok Campaign | write |
| `update_tiktok_campaign_budget` | Update TikTok Campaign Budget | write |
| `update_tiktok_campaign_status` | Update TikTok Campaign Status | write |
| `upload_tiktok_image` | Upload TikTok Image | write |
| `upload_tiktok_video` | Upload TikTok Video | write |
| `list_tiktok_lead_forms` | TikTok Lead Forms | read |
| `get_tiktok_lead_form_fields` | TikTok Lead Form Fields | read |
| `download_tiktok_leads` | Download TikTok Leads | read |
| `create_tiktok_customer_file_audience` | Create TikTok Customer-List Audience | write |
| `share_tiktok_audience` | Share TikTok Audience | write |
| `tiktok_recommendations` | TikTok Recommendations | read |
| `list_tiktok_smart_plus` | TikTok Smart+ Objects | read |
| `list_tiktok_gmv_max_stores` | TikTok Shop Stores (GMV Max) | read |
| `list_tiktok_bc_pixels` | TikTok Business Center Pixels | read |
| `list_tiktok_asset_groups` | TikTok Asset Groups | read |
| `tiktok_advertiser_qualification` | TikTok Advertiser Qualification | read |
| `list_tiktok_creative_portfolios` | TikTok Creative Portfolios | read |
| `tiktok_change_history` | TikTok Change History | read |
| `manage_tiktok_search_negative_keywords` | Manage TikTok Search Negative Keywords | write |

## LinkedIn Ads

| Tool | What it does | Type |
|---|---|---|
| `attach_linkedin_conversion` | Attach LinkedIn Conversion | write |
| `detach_linkedin_conversion` | Detach LinkedIn Conversion | write |
| `create_linkedin_insight_tag` | Create LinkedIn Insight Tag | write |
| `create_linkedin_conversion` | Create LinkedIn Conversion | write |
| `connect_linkedin_ads` | Connect LinkedIn Ads | write |
| `create_linkedin_campaign` | Create LinkedIn Campaign | write |
| `create_linkedin_campaign_group` | Create LinkedIn Campaign Group | write |
| `list_linkedin_lead_forms` | LinkedIn Lead Forms | read |
| `create_linkedin_post_ad` | Create LinkedIn Post Ad | write |
| `create_linkedin_text_ad` | Create LinkedIn Text Ad | write |
| `delete_linkedin_campaign` | Delete LinkedIn Campaign | destroy |
| `delete_linkedin_campaign_group` | Delete LinkedIn Campaign Group | destroy |
| `delete_linkedin_creative` | Delete LinkedIn Creative | destroy |
| `create_linkedin_page_post` | Create LinkedIn Company Page Post | destroy |
| `delete_linkedin_page_post` | Delete LinkedIn Company Page Post | destroy |
| `update_linkedin_page_post` | Edit LinkedIn Post Text | write |
| `download_linkedin_leads` | Download LinkedIn Leads | read |
| `linkedin_audience_forecast` | LinkedIn Audience Forecast | read |
| `linkedin_ad_copy` | LinkedIn Ad Copy | read |
| `linkedin_bid_recommendations` | LinkedIn Bid Recommendations | read |
| `linkedin_campaign_analytics` | LinkedIn Performance Report | read |
| `linkedin_targeting_search` | LinkedIn Targeting Search | read |
| `list_linkedin_ad_accounts` | LinkedIn Ad Accounts | read |
| `list_linkedin_campaign_groups` | LinkedIn Campaign Groups | read |
| `list_linkedin_campaigns` | LinkedIn Campaigns | read |
| `list_linkedin_creatives` | LinkedIn Creatives | read |
| `list_linkedin_pages` | LinkedIn Company Pages | read |
| `list_linkedin_page_posts` | LinkedIn Company Page Posts | read |
| `list_linkedin_conversions` | LinkedIn Conversions | read |
| `list_linkedin_audiences` | LinkedIn Matched Audiences | read |
| `update_linkedin_campaign` | Update LinkedIn Campaign | write |
| `update_linkedin_campaign_group` | Update LinkedIn Campaign Group | write |
| `update_linkedin_campaign_targeting` | Update LinkedIn Targeting | write |
| `update_linkedin_creative_status` | Update LinkedIn Creative Status | write |

## Meta Ads

| Tool | What it does | Type |
|---|---|---|
| `connect_meta_ads` | Connect Meta Ads | write |
| `copy_meta_entity` | Copy Meta Entity | write |
| `create_meta_adset` | Create Meta Ad Set | write |
| `create_meta_campaign` | Create Meta Campaign | write |
| `create_meta_carousel_ad` | Create Meta Carousel Ad | write |
| `create_meta_dynamic_ad` | Create Meta Dynamic Ad | write |
| `create_meta_engagement_audience` | Create Meta Engagement Audience | write |
| `create_meta_link_ad` | Create Meta Link Ad | write |
| `create_meta_lookalike_audience` | Create Meta Lookalike Audience | write |
| `create_meta_post_ad` | Create Meta Post Ad | write |
| `create_meta_video_ad` | Create Meta Video Ad | write |
| `create_meta_instagram_post_ad` | Create Meta Instagram Post Ad | write |
| `update_meta_instagram_post_ad` | Meta Instagram Post Ad Update | write |
| `create_meta_website_audience` | Create Meta Website Audience | write |
| `upload_meta_image` | Upload Meta Image | write |
| `upload_meta_video` | Upload Meta Video | write |
| `delete_meta_audience` | Delete Meta Audience | destroy |
| `delete_meta_ad` | Delete Meta Ad | destroy |
| `delete_meta_adset` | Delete Meta Ad Set | destroy |
| `delete_meta_campaign` | Delete Meta Campaign | destroy |
| `list_meta_ad_accounts` | Meta Ad Accounts | read |
| `list_meta_ads` | Meta Ads | read |
| `list_meta_adsets` | Meta Ad Sets | read |
| `list_meta_audiences` | Meta Audiences | read |
| `list_meta_campaigns` | Meta Campaigns | read |
| `list_meta_catalogs` | Meta Catalogs | read |
| `list_meta_product_sets` | Meta Product Sets | read |
| `list_meta_page_posts` | Meta Page Posts | read |
| `list_meta_instagram_posts` | Meta Instagram Posts | read |
| `list_meta_instagram_accounts` | Meta Instagram Accounts | read |
| `find_instagram_media_id` | Instagram Media Id Finder | read |
| `instagram_follower_growth` | Instagram Follower Growth | read · side effect |
| `create_meta_lead_form` | Create Meta Lead Form | write |
| `list_meta_lead_forms` | Meta Lead Forms | read |
| `list_meta_pages` | Meta Pages | read |
| `preview_meta_ad` | Preview Meta Ad | read |
| `list_meta_saved_audiences` | Meta Saved Audiences | read |
| `list_meta_custom_conversions` | Meta Custom Conversions | read |
| `create_meta_custom_conversion` | Create Meta Custom Conversion | write |
| `update_meta_custom_conversion` | Rename Meta Custom Conversion | write |
| `meta_delivery_estimate` | Meta Delivery Estimate | read |
| `create_meta_ab_test` | Create Meta A/B Test | write |
| `list_meta_pixels` | Meta Pixels | read |
| `create_meta_pixel` | Create Meta Pixel | write |
| `send_meta_conversion_event` | Send Meta Conversion Event (CAPI) | write |
| `meta_campaign_insights` | Meta Campaign Insights | read |
| `meta_change_history` | Meta Change History | read |
| `meta_reach_estimate` | Meta Reach Estimate | read |
| `search_meta_interests` | Meta Interest Search | read |
| `update_meta_ad` | Update Meta Ad | write |
| `update_meta_ad_creative` | Update Meta Ad Creative | write |
| `update_meta_adset` | Update Meta Ad Set | write |
| `update_meta_campaign` | Update Meta Campaign | write |

## Apple Ads

| Tool | What it does | Type |
|---|---|---|
| `add_apple_keywords` | Add Apple Keywords | write |
| `add_apple_negative_keywords` | Add Apple Negative Keywords | write |
| `apple_api_reference` | Apple Ads API Reference | read |
| `apple_change_history` | Apple Change History | read |
| `apple_impression_share` | Apple Impression Share | read |
| `apple_low_volume_search_terms` | Apple Low Volume Search Terms | read |
| `apple_performance_report` | Apple Performance Report | read |
| `apple_search_term_popularity` | Apple Search Term Popularity | read |
| `apple_suggestions` | Apple Suggestions | read |
| `apply_apple_recommendations` | Apply Apple Recommendations | write |
| `check_apple_app_eligibility` | Apple App Eligibility | read |
| `connect_apple_ads` | Connect Apple Ads | write |
| `create_apple_ad` | Create Apple Ad | write |
| `create_apple_ad_account` | Create Apple Ad Account | write |
| `create_apple_ad_group` | Create Apple Ad Group | write |
| `create_apple_budget_order` | Create Apple Budget Order | write |
| `create_apple_campaign` | Create Apple Campaign | write |
| `create_apple_creative` | Create Apple Creative | write |
| `create_apple_location_group` | Create Apple Location Group | write |
| `delete_apple_ad` | Delete Apple Ad | destroy |
| `delete_apple_ad_group` | Delete Apple Ad Group | destroy |
| `delete_apple_asset` | Delete Apple Asset | destroy |
| `delete_apple_budget_order` | Delete Apple Budget Order | destroy |
| `delete_apple_campaign` | Delete Apple Campaign | destroy |
| `delete_apple_creative` | Delete Apple Creative | destroy |
| `delete_apple_keywords` | Delete Apple Keywords | destroy |
| `delete_apple_location_group` | Delete Apple Location Group | destroy |
| `dismiss_apple_recommendations` | Dismiss Apple Recommendations | write |
| `get_apple_ad_account` | Apple Ad Account Details | read |
| `list_apple_accounts` | Apple Ads Accounts | read |
| `list_apple_ad_groups` | Apple Ad Groups | read |
| `list_apple_ads` | Apple Ads List | read |
| `list_apple_advertiser_resources` | Apple Advertiser Resources | read |
| `list_apple_app_languages` | Apple App Languages | read |
| `list_apple_assets` | Apple Assets | read |
| `list_apple_brands` | Apple Maps Brands | read |
| `list_apple_budget_orders` | Apple Budget Orders | read |
| `list_apple_business_categories` | Apple Maps Business Categories | read |
| `list_apple_campaigns` | Apple Campaigns | read |
| `list_apple_creatives` | Apple Creatives | read |
| `list_apple_keywords` | Apple Keywords | read |
| `list_apple_locale_details` | Apple Localized App Details | read |
| `list_apple_location_groups` | Apple Maps Location Groups | read |
| `list_apple_negative_keywords` | Apple Negative Keywords | read |
| `list_apple_product_pages` | Apple Custom Product Pages | read |
| `list_apple_recommendations` | Apple Recommendations | read |
| `list_apple_rejection_reasons` | Apple Rejection Reasons | read |
| `remove_apple_negative_keywords` | Remove Apple Negative Keywords | destroy |
| `search_apple_apps` | Search Apple Apps | read |
| `search_apple_geo_locations` | Apple Geo Search | read |
| `search_apple_locations` | Apple Maps Locations | read |
| `update_apple_ad` | Update Apple Ad | write |
| `update_apple_ad_account` | Update Apple Ad Account | write |
| `update_apple_ad_group` | Update Apple Ad Group | write |
| `update_apple_budget_order` | Update Apple Budget Order | write |
| `update_apple_campaign` | Update Apple Campaign | write |
| `update_apple_campaign_budget` | Apple Campaign Budget | write |
| `update_apple_campaign_status` | Apple Campaign Status | write |
| `update_apple_creative` | Update Apple Creative | write |
| `update_apple_keywords` | Update Apple Keywords | write |
| `update_apple_location_group` | Update Apple Location Group | write |
| `update_apple_negative_keywords` | Update Apple Negative Keywords | write |
| `upload_apple_asset` | Upload Apple Asset | write |

## Snapchat Ads

| Tool | What it does | Type |
|---|---|---|
| `add_snapchat_audience_users` | Add Snapchat Audience Users | write |
| `connect_snapchat_ads` | Connect Snapchat Ads | write |
| `create_snapchat_ad` | Create Snapchat Ad | write |
| `create_snapchat_ad_squad` | Create Snapchat Ad Squad | write |
| `create_snapchat_audience` | Create Snapchat Audience | write |
| `create_snapchat_campaign` | Create Snapchat Campaign | write |
| `create_snapchat_creative` | Create Snapchat Creative | write |
| `create_snapchat_report_job` | Start Snapchat Report Job | read · side effect |
| `delete_snapchat_ad` | Delete Snapchat Ad | destroy |
| `delete_snapchat_ad_squad` | Delete Snapchat Ad Squad | destroy |
| `delete_snapchat_audience` | Delete Snapchat Audience | destroy |
| `delete_snapchat_campaign` | Delete Snapchat Campaign | destroy |
| `estimate_snapchat_audience_size` | Estimate Snapchat Audience Size | read |
| `estimate_snapchat_bid` | Estimate Snapchat Bid | read |
| `get_snapchat_ad_account` | Snapchat Ad Account Details | read |
| `get_snapchat_organization` | Snapchat Organization Details | read |
| `list_snapchat_ad_accounts` | Snapchat Ad Accounts | read |
| `list_snapchat_ad_squads` | Snapchat Ad Squads | read |
| `list_snapchat_ads` | Snapchat Ads | read |
| `list_snapchat_audiences` | Snapchat Audiences | read |
| `list_snapchat_campaigns` | Snapchat Campaigns | read |
| `list_snapchat_creatives` | Snapchat Creatives | read |
| `list_snapchat_media` | Snapchat Media | read |
| `list_snapchat_pixels` | Snapchat Pixels | read |
| `remove_snapchat_audience_users` | Remove Snapchat Audience Users | destroy |
| `search_snapchat_targeting` | Search Snapchat Targeting | read |
| `snapchat_api_reference` | Snapchat Ads API Reference | read |
| `snapchat_performance_report` | Snapchat Performance Report | read |
| `update_snapchat_ad` | Update Snapchat Ad | write |
| `update_snapchat_ad_squad` | Update Snapchat Ad Squad | write |
| `update_snapchat_ad_squad_budget` | Update Snapchat Ad Squad Budget | write |
| `update_snapchat_ad_squad_status` | Update Snapchat Ad Squad Status | write |
| `update_snapchat_audience` | Update Snapchat Audience | write |
| `update_snapchat_campaign` | Update Snapchat Campaign | write |
| `update_snapchat_campaign_budget` | Update Snapchat Campaign Budget | write |
| `update_snapchat_campaign_status` | Update Snapchat Campaign Status | write |
| `update_snapchat_creative` | Update Snapchat Creative | write |
| `upload_snapchat_media` | Upload Snapchat Media | write |

## WhatsApp Business

| Tool | What it does | Type |
|---|---|---|
| `connect_whatsapp` | Connect WhatsApp Business | write |
| `create_whatsapp_template` | Create WhatsApp Template | write |
| `delete_whatsapp_template` | Delete WhatsApp Template | destroy |
| `get_whatsapp_analytics` | WhatsApp Analytics | read |
| `get_whatsapp_business_profile` | WhatsApp Business Profile | read |
| `get_whatsapp_media` | WhatsApp Media | read |
| `get_whatsapp_messages` | WhatsApp Messages | read |
| `list_whatsapp_conversations` | WhatsApp Conversations | read |
| `list_whatsapp_numbers` | WhatsApp Numbers | read |
| `list_whatsapp_templates` | WhatsApp Templates | read |
| `mark_whatsapp_read` | Mark WhatsApp Messages Read | write |
| `send_whatsapp_message` | Send WhatsApp Message | write |
| `send_whatsapp_template` | Send WhatsApp Template | write |
| `update_whatsapp_business_profile` | Update WhatsApp Business Profile | write |
| `update_whatsapp_template` | Update WhatsApp Template | write |

## Reddit Ads

| Tool | What it does | Type |
|---|---|---|
| `check_reddit_targeting` | Reddit Targeting Checks | read |
| `connect_reddit_ads` | Connect Reddit Ads | write |
| `create_reddit_ad` | Create Reddit Ad | write |
| `create_reddit_ad_group` | Create Reddit Ad Group | write |
| `create_reddit_campaign` | Create Reddit Campaign | write |
| `create_reddit_catalog_item` | Create Reddit Catalog Item | write |
| `create_reddit_custom_audience` | Create Reddit Custom Audience | write |
| `create_reddit_data_deletion_job` | Reddit Data Deletion Request | destroy |
| `create_reddit_pixel` | Create Reddit Pixel | write |
| `create_reddit_post` | Create Reddit Post | write |
| `create_reddit_saved_audience` | Create Reddit Saved Audience | write |
| `create_reddit_split_test` | Create Reddit Split Test | write |
| `delete_reddit_catalog_item` | Delete Reddit Catalog Item | destroy |
| `delete_reddit_creative_asset` | Delete Reddit Creative Asset | destroy |
| `delete_reddit_custom_audience` | Delete Reddit Custom Audience | destroy |
| `delete_reddit_entity` | Delete Reddit Campaign, Ad Group or Ad | destroy |
| `delete_reddit_products` | Delete Reddit Products | destroy |
| `get_reddit_ad_account` | Reddit Ad Account Details | read |
| `get_reddit_business` | Reddit Business Details | read |
| `get_reddit_change_history` | Reddit Change History | read |
| `get_reddit_data_deletion_job` | Reddit Data Deletion Status | read |
| `get_reddit_forecast` | Reddit Forecasts | read |
| `get_reddit_report` | Reddit Performance Report | read |
| `list_reddit_accounts` | Reddit Ads Accounts | read |
| `list_reddit_ad_groups` | Reddit Ad Groups | read |
| `list_reddit_ads` | Reddit Ads List | read |
| `list_reddit_audiences` | Reddit Audiences | read |
| `list_reddit_billing` | Reddit Billing | read |
| `list_reddit_campaigns` | Reddit Campaigns | read |
| `list_reddit_catalogs` | Reddit Product Catalogs | read |
| `list_reddit_creative_assets` | Reddit Creative Assets | read |
| `list_reddit_pixels` | Reddit Pixels | read |
| `list_reddit_posts` | Reddit Structured Posts | read |
| `list_reddit_profiles` | Reddit Profiles | read |
| `list_reddit_split_tests` | Reddit Split Tests | read |
| `list_reddit_targeting` | Reddit Targeting Lists | read |
| `reddit_api_read` | Reddit Ads API Read | read |
| `reddit_api_reference` | Reddit Ads API Reference | read |
| `reddit_api_write` | Reddit Ads API Write | write |
| `send_reddit_conversion_events` | Send Reddit Conversion Events | write |
| `update_reddit_ad` | Update Reddit Ad | write |
| `update_reddit_ad_account` | Update Reddit Ad Account | write |
| `update_reddit_ad_group` | Update Reddit Ad Group | write |
| `update_reddit_audience_users` | Update Reddit Audience Users | write |
| `update_reddit_budget` | Reddit Budget | write |
| `update_reddit_campaign` | Update Reddit Campaign | write |
| `update_reddit_catalog_item` | Update Reddit Catalog Item | write |
| `update_reddit_creative_asset` | Rename Reddit Creative Asset | write |
| `update_reddit_pixel` | Update Reddit Pixel | write |
| `update_reddit_post` | Update Reddit Post | write |
| `update_reddit_saved_audience` | Update Reddit Saved Audience | write |
| `update_reddit_split_test` | Update Reddit Split Test | write |
| `update_reddit_status` | Reddit Status Change | write |
| `upload_reddit_creative_assets` | Upload Reddit Creative Assets | write |
| `upsert_reddit_products` | Upsert Reddit Products | write |

## Pinterest Ads

| Tool | What it does | Type |
|---|---|---|
| `connect_pinterest_ads` | Connect Pinterest Ads | write |
| `pinterest_ab_test_create` | Create Pinterest A/B Test | write |
| `pinterest_ab_test_update` | Update Pinterest A/B Test | write |
| `pinterest_ab_tests_list` | Pinterest A/B Tests | read |
| `pinterest_account_create` | Create Pinterest Ad Account | write |
| `pinterest_account_info` | Pinterest Ad Account Details | read |
| `pinterest_accounts_list` | Pinterest Ad Accounts | read |
| `pinterest_ad_create` | Create Pinterest Ad | write |
| `pinterest_ad_group_create` | Create Pinterest Ad Group | write |
| `pinterest_ad_group_update` | Update Pinterest Ad Group | write |
| `pinterest_ad_groups_list` | Pinterest Ad Groups | read |
| `pinterest_ad_preview_create` | Create Pinterest Ad Preview | write |
| `pinterest_ad_settings_list` | Pinterest Ad Settings | read |
| `pinterest_ad_settings_update` | Update Pinterest Ad Settings | write |
| `pinterest_ad_update` | Update Pinterest Ad | write |
| `pinterest_ads_list` | Pinterest Ads | read |
| `pinterest_api_reference` | Pinterest API Reference | read |
| `pinterest_audience_create` | Create Pinterest Audience | write |
| `pinterest_audience_update` | Update Pinterest Audience | write |
| `pinterest_audiences_list` | Pinterest Audiences | read |
| `pinterest_billing_list` | Pinterest Billing | read |
| `pinterest_board_create` | Create Pinterest Board | write |
| `pinterest_board_update` | Update Pinterest Board | write |
| `pinterest_boards_list` | Pinterest Boards | read |
| `pinterest_budget_update` | Update Pinterest Budget | write |
| `pinterest_bulk_update` | Bulk Update Pinterest Campaigns | write |
| `pinterest_business_access_create` | Create Pinterest Business Access | write |
| `pinterest_business_access_list` | Pinterest Business Access | read |
| `pinterest_business_access_remove` | Remove Pinterest Business Access | destroy |
| `pinterest_business_access_update` | Update Pinterest Business Access | write |
| `pinterest_business_report` | Pinterest Business Report | read |
| `pinterest_campaign_create` | Create Pinterest Campaign | write |
| `pinterest_campaign_update` | Update Pinterest Campaign | write |
| `pinterest_campaigns_list` | Pinterest Campaigns | read |
| `pinterest_catalog_create` | Create Pinterest Catalog | write |
| `pinterest_catalog_update` | Update Pinterest Catalog | write |
| `pinterest_catalogs_list` | Pinterest Catalogs | read |
| `pinterest_conversion_create` | Create Pinterest Conversion | write |
| `pinterest_conversion_events_send` | Send Pinterest Conversion Events | write |
| `pinterest_conversion_update` | Update Pinterest Conversion | write |
| `pinterest_conversions_list` | Pinterest Conversions | read |
| `pinterest_delete` | Delete Pinterest Item | destroy |
| `pinterest_estimate` | Pinterest Delivery Estimate | read |
| `pinterest_leads_list` | Pinterest Leads | read |
| `pinterest_media_library_create` | Create Pinterest Media Library | write |
| `pinterest_media_library_update` | Update Pinterest Media Library | write |
| `pinterest_media_list` | Pinterest Media | read |
| `pinterest_media_upload` | Upload Pinterest Media | write |
| `pinterest_notification_send` | Send Pinterest Notification | write |
| `pinterest_pin_update` | Update Pinterest Pin | write |
| `pinterest_pins_list` | Pinterest Pins | read |
| `pinterest_product_group_ad_create` | Create Pinterest Product Group Ad | write |
| `pinterest_product_group_ad_update` | Update Pinterest Product Group Ad | write |
| `pinterest_product_group_ads_list` | Pinterest Product Group Ads | read |
| `pinterest_profile_info` | Pinterest Profile | read |
| `pinterest_profile_update` | Update Pinterest Profile | write |
| `pinterest_promotion_create` | Create Pinterest Promotion | write |
| `pinterest_promotion_update` | Update Pinterest Promotion | write |
| `pinterest_promotions_list` | Pinterest Promotions | read |
| `pinterest_report` | Pinterest Ads Report | read |
| `pinterest_report_options` | Pinterest Report Options | read |
| `pinterest_report_request` | Request Pinterest Report | read |
| `pinterest_report_result` | Pinterest Report Result | read |
| `pinterest_schedule_create` | Create Pinterest Schedule | write |
| `pinterest_schedule_update` | Update Pinterest Schedule | write |
| `pinterest_schedules_list` | Pinterest Schedules | read |
| `pinterest_status_update` | Update Pinterest Status | write |
| `pinterest_targeting_create` | Create Pinterest Targeting | write |
| `pinterest_targeting_list` | Pinterest Targeting | read |
| `pinterest_targeting_report` | Pinterest Targeting Report | read |
| `pinterest_targeting_update` | Update Pinterest Targeting | write |
| `pinterest_trends` | Pinterest Trends | read |

## Google Search Console + SEO

| Tool | What it does | Type |
|---|---|---|
| `connect_search_console` | Connect Search Console | write |
| `gsc_list_sites` | Search Console Sites | read |
| `gsc_add_site` | Add Search Console Property | write |
| `gsc_performance` | Organic Search Performance | read |
| `gsc_sitemaps` | Sitemaps | read |
| `gsc_submit_sitemap` | Submit Sitemap | write |
| `gsc_request_indexing` | Notify Google of Updated Pages | write |
| `gsc_delete_sitemap` | Delete Sitemap | write |
| `gsc_url_inspect` | URL Index Inspection | read |
| `gsc_inspect_urls` | Batch URL Index Inspection | read |
| `seo_audit` | SEO & Speed Audit | read |
| `seo_full_analysis` | SEO Full Analysis (AEO/GEO) | read · SEO credits |
| `seo_history` | SEO Run History | read |
| `seo_site_crawl` | SEO Site Crawl | read · SEO credits |
| `seo_geo_tracker` | SEO GEO Share-of-Voice | read · SEO credits |
| `seo_content_brief` | SEO Content Brief | read · SEO credits |
| `seo_content_lint` | SEO Content Linter (AI-footprint) | read |
| `seo_keyword_research` | SEO Keyword Research | read · SEO credits |
| `seo_competitor_gap` | SEO Competitor Gap | read · SEO credits |
| `seo_backlinks` | SEO Backlink Profile | read · SEO credits |
| `seo_anchors` | SEO Anchor Texts | read · SEO credits |
| `seo_backlink_list` | SEO Backlink List | read · SEO credits |
| `seo_broken_backlinks` | SEO Broken Backlinks | read · SEO credits |
| `seo_referring_networks` | SEO Referring IPs & Networks | read · SEO credits |
| `seo_best_pages_by_links` | SEO Best Pages by Links | read · SEO credits |
| `seo_link_intersect` | SEO Link Intersect | read · SEO credits |
| `seo_bulk_spam_score` | SEO Bulk Spam Score | read · SEO credits |
| `seo_paid_keywords` | SEO Competitor Paid Search | read · SEO credits |
| `seo_rank_tracker` | SEO Rank Tracker | write · SEO credits |
| `seo_rank_history` | SEO Rank History | read |
| `seo_rank_untrack` | SEO Stop Rank Tracking | write |
| `seo_technical_audit` | SEO Technical Audit | read · SEO credits |
| `seo_geo_citations` | SEO AI-Citation (GEO) | read · SEO credits |
| `seo_serp_analysis` | SEO SERP Analysis | read · SEO credits |
| `seo_local_listings` | SEO Local Directory Listings | read · SEO credits |
| `seo_ranked_keywords` | SEO Ranked Keywords | read · SEO credits |
| `seo_keyword_trends` | SEO Keyword Trends | read · SEO credits |
| `seo_site_technologies` | SEO Site Technologies | read · SEO credits |
| `seo_brand_monitor` | SEO Brand Monitor | read · SEO credits |
| `seo_ai_overview` | SEO AI Overview | read · SEO credits |
| `seo_reviews` | SEO Reviews & Reputation | read · SEO credits |
| `core_web_vitals` | Core Web Vitals | read |

## Google Analytics 4

| Tool | What it does | Type |
|---|---|---|
| `connect_ga4` | Connect Google Analytics | write |
| `ga4_create_conversion` | Create GA4 Conversion | write |
| `ga4_create_custom_dimension` | Create GA4 Custom Dimension | write |
| `ga4_create_property` | Create GA4 Property | write |
| `ga4_create_web_data_stream` | Create GA4 Web Data Stream | write |
| `ga4_link_google_ads` | Link GA4 to Google Ads | write |
| `ga4_list_ads_links` | GA4 Google Ads Links | read |
| `ga4_list_conversions` | GA4 Conversions | read |
| `ga4_list_properties` | GA4 Properties | read |
| `ga4_list_data_streams` | GA4 Data Streams | read |
| `ga4_overview` | GA4 Overview | read |
| `ga4_realtime` | GA4 Realtime Users | read |
| `ga4_report` | GA4 Breakdown Report | read |

## Google Tag Manager

| Tool | What it does | Type |
|---|---|---|
| `connect_tag_manager` | Connect Tag Manager | write |
| `create_gtm_container` | Create GTM Container | write |
| `create_gtm_tag` | Create GTM Tag | write |
| `create_gtm_trigger` | Create GTM Trigger | write |
| `create_gtm_variable` | Create GTM Variable | write |
| `create_gtm_workspace` | Create GTM Workspace | write |
| `delete_gtm_container` | Delete GTM Container | destroy |
| `delete_gtm_entity` | Delete GTM Entity | destroy |
| `list_gtm_accounts` | GTM Accounts | read |
| `list_gtm_containers` | GTM Containers | read |
| `list_gtm_permissions` | GTM User Permissions | read |
| `list_gtm_tags` | GTM Tags | read |
| `list_gtm_triggers` | GTM Triggers | read |
| `list_gtm_variables` | GTM Variables | read |
| `enable_gtm_builtin_variables` | Enable GTM Built-in Variables | write |
| `gtm_workspace_status` | GTM Pending Changes | read |
| `list_gtm_versions` | GTM Version History | read |
| `list_gtm_workspaces` | GTM Workspaces | read |
| `manage_gtm_permissions` | Manage GTM Permissions | write |
| `publish_gtm_container` | Publish GTM Container | write |
| `rollback_gtm_version` | Roll Back GTM Version | write |
| `update_gtm_entity` | Edit GTM Entity | write |

## Google Business Profile

| Tool | What it does | Type |
|---|---|---|
| `connect_business_profile` | Connect Business Profile | write |
| `gbp_create_post` | Create Business Post | write |
| `gbp_delete_photo` | Delete Business Profile Photo | destroy |
| `gbp_delete_post` | Delete Business Profile Post | destroy |
| `gbp_update_post` | Edit Business Post | write |
| `gbp_list_posts` | GBP Posts | read |
| `gbp_list_locations` | Business Locations | read |
| `gbp_location_details` | Business Details | read |
| `gbp_insights` | Business Profile Insights | read |
| `gbp_search_keywords` | Business Profile Search Terms | read |
| `gbp_search_categories` | Search Business Categories | read |
| `gbp_upload_photo` | Upload Business Photo | write |
| `gbp_upload_video` | Upload Business Video | write |
| `gbp_update_photo_category` | Recategorise Business Photo | write |
| `gbp_create_location` | Create Business Listing | write |
| `gbp_verification_options` | Business Verification Options | read |
| `gbp_start_verification` | Start Business Verification | write |
| `gbp_complete_verification` | Complete Business Verification | write |
| `gbp_reply_review` | Reply to Review | write |
| `gbp_reviews` | Business Reviews | read |
| `gbp_update_location` | Update Business Details | write |
| `gbp_social_links` | Business Profile Social Links | write |
| `create_demand_gen_ad` | Create Demand Gen Video Ad | write |
| `gbp_manage_services` | Manage Business Services | write |

## YouTube

| Tool | What it does | Type |
|---|---|---|
| `connect_youtube` | Connect YouTube | write |
| `youtube_channels` | YouTube Channels | read |
| `youtube_overview` | YouTube Overview | read |
| `youtube_top_videos` | YouTube Top Videos | read |
| `youtube_traffic_sources` | YouTube Traffic Sources | read |

## Google Merchant Center

| Tool | What it does | Type |
|---|---|---|
| `connect_merchant_center` | Connect Merchant Center | write |
| `merchant_center_accounts` | Merchant Center Accounts | read |
| `merchant_center_products` | Merchant Center Product Statuses | read |
| `merchant_center_product` | Merchant Center Product Details | read |
| `merchant_center_account_issues` | Merchant Center Account Issues | read |
| `merchant_center_data_sources` | Merchant Center Data Sources | read |
| `merchant_center_performance` | Merchant Center Product Performance | read |
| `merchant_center_google_ads_links` | Merchant Center Google Ads Links | read |
| `merchant_center_update_product` | Update Merchant Center Product | write |
| `merchant_center_create_product` | Create Merchant Center Product | write |
| `merchant_center_create_data_source` | Create Merchant Center Data Source | write |
| `merchant_center_link_google_ads` | Link Merchant Center to Google Ads | write |

## System

| Tool | What it does | Type |
|---|---|---|
| `connect_google_ads` | Connect Google Ads | write |
| `fetch` | Get Account Details | read |
| `get_billing_status` | Billing Status | read |
| `opus_action_history` | Opus Action History | read |
| `list_accounts` | Google Ads Accounts | read |
| `report_issue` | Report Issue | write |
| `issue_status` | Check Reported Issue Status | read |
| `scaffold_site` | Install Site Starter | write |
| `search` | Search Ad Accounts | read |
| `search_tools` | Find a Tool | read |
| `call_tool` | Run a Read Tool | read |
| `call_write_tool` | Run a Write Tool | destroy |
| `site_design_guide` | Site Design Guide | read |
| `site_seo_guide` | Site SEO & Schema Guide | read |
| `start_subscription` | Start Subscription | write |
| `upload_image` | Upload Image | write |

## WordPress

| Tool | What it does | Type |
|---|---|---|
| `list_wordpress_sites` | List WordPress Sites | read |
| `wordpress_site_info` | WordPress Site Info | read |
| `wordpress_list_posts` | List WordPress Posts | read |
| `wordpress_create_post` | Create WordPress Post | write |
| `wordpress_update_post` | Update WordPress Post | write |
| `wordpress_search_content` | Search WordPress Content | read |
| `wordpress_contact_forms` | List WordPress Contact Forms | read |
| `wordpress_test_contact_form` | Test WordPress Contact Form | write |
| `wordpress_bulk_replace` | Bulk Find & Replace (WordPress) | write |
| `wordpress_page_design` | Inspect WordPress Page Design | read |
| `wordpress_edit_page_design` | Edit WordPress Page Design | write |
| `wordpress_menus` | List WordPress Menus | read |
| `wordpress_edit_menu` | Edit WordPress Menu | write |
| `wordpress_media` | List WordPress Media | read |
| `wordpress_upload_media` | Upload WordPress Media | write |
| `wordpress_seo` | Read WordPress SEO Settings | read |
| `wordpress_set_seo` | Set WordPress SEO Settings | write |
| `wordpress_terms` | WordPress Categories & Tags | write |
| `wordpress_languages` | WordPress Site Languages | write |
| `wordpress_link_translations` | Link WordPress Translations | write |
| `wordpress_get_post` | Read WordPress Post | read |
| `wordpress_update_connector` | Update Opus Growth Connector | write |
| `wordpress_tracking` | Read WordPress Tracking Tags | read |
| `wordpress_set_tracking` | Set WordPress Tracking Tags | write |
| `wordpress_theme_file` | Edit WordPress Theme File | write |
| `wordpress_users` | WordPress Users | write |
| `wordpress_performance` | Read WordPress Speed Settings | read |
| `wordpress_set_performance` | Set WordPress Speed Settings | write |
| `wordpress_purge_cache` | Purge WordPress Cache | write |
| `wordpress_critical_css` | WordPress Critical CSS (status / regenerate) | write |
| `wordpress_full_backup` | WordPress Full Backup (UpdraftPlus) | write |
| `wordpress_core_files` | WordPress Core Info Files | write |
| `wordpress_manage_plugin` | Manage WordPress Plugin | write |
| `wordpress_option` | Read/Write WordPress Setting | write |
| `wordpress_snippet` | WordPress Code Snippet | write |
| `wordpress_slider` | WordPress Slider Revolution | write |
| `wordpress_list_plugins` | List WordPress Plugins | read |
| `wordpress_install_plugin` | Install WordPress Plugin | write |
| `wordpress_cli` | WordPress WP-CLI Command | write |
| `wordpress_woo_products` | List WooCommerce Products | read |
| `wordpress_woo_create_product` | Create WooCommerce Product | write |
| `wordpress_woo_orders` | List WooCommerce Orders | read |
