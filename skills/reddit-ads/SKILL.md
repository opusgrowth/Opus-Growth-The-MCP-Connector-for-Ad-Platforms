---
name: reddit-ads
description: Reddit Ads with Opus Growth - ad accounts, campaigns, ad groups and ads with their status and rejection reasons, performance reports and change history, pausing, budgets and edits, posts and the asset library, targeting (communities, interests, keywords, locations), forecasts, audiences, pixels and the Conversions API, product catalogs, split tests and read-only billing records. Use for any Reddit Ads question or change.
---

# Reddit Ads

Follow the `opus-growth` skill for approvals, dates and budgets. Every Reddit operation that
changes something has `confirm`: it previews first (confirm=false) and applies only after the user
approves (confirm=true). Read before you write. New campaigns, ad groups and ads are created
PAUSED unless asked to launch.

## Find the account

- Not connected yet: `connect_reddit_ads` returns a one-time link; after authorizing, the user
  picks the ad account(s) Opus Growth may use.
- `list_reddit_accounts` lists the selected ad accounts with account_id, currency, time zone,
  status and business; `all_accessible=true` lists every account the authorization reaches.
  Accounts shared into a business by another business are not returned by Reddit.
- `get_reddit_ad_account` shows attribution windows, admin_approval, suspension_reason and excluded
  communities and keywords (include_spend=true and include_billing=true add verified spend and the
  billing address); `update_reddit_ad_account` edits the windows and exclusions.
- `get_reddit_business` gives the business_id that pixels, catalogs and business billing need;
  `list_reddit_profiles` gives the profile_id that posts, the asset library and catalog ads need.
- `select_ad_account(platform="reddit")` authorizes another account only when the user asks,
  typically after a tool returned account_not_authorized. On plans with one account per platform
  it replaces the selected account; the preview says so.

## Campaigns, ad groups and ads

- `account_snapshot(platform="reddit")` gives the whole account in one call: campaigns, change
  dates, lifetime and recent performance and totals.
- `list_entities(platform="reddit")` lists campaigns, ad groups or ads with created_at and
  modified_at. `list_reddit_campaigns`, `list_reddit_ad_groups` and `list_reddit_ads` return
  Reddit's full fields (budgets in micros, targeting, pixel); page with `next_url`.

## Reports

- `get_report(platform="reddit")` for a period report; quote the returned `period`.
- `get_reddit_report` for Reddit field names, breakdowns, filters, conversion metrics and custom
  events (default the last 7 full days ending yesterday, at most 24 months back). Metrics may take
  up to 6 hours to stabilise and late conversions change past totals.
- Values arrive already converted to account-currency units, as Reddit documents them (SPEND,
  CPC, ECPA and other money ÷1,000,000; CONVERSION_*_TOTAL_VALUE ÷100). Do not divide again.
- Report limits Reddit enforces (from 8 December 2026): HOUR covers at most 7 days; at most 3
  breakdowns (4 with COUNTRY and REGION); at most one of KEYWORD, COMMUNITY, INTEREST and
  LANGUAGE; combined APP_INSTALL_* fields return no data.
- Attribution: Reddit's default is 28-day click and 1-day view; click and view windows can be 1,
  7 or 28 days, and the view window cannot be longer than the click window
  (https://business.reddithelp.com/articles/Knowledge/Web-Attribution-Overview).
  `get_reddit_ad_account` shows the account's windows; quote them with conversions.
- `get_reddit_change_history` shows who changed what and when (actor and changed_at).

## Diagnosis

- Not delivering: `list_reddit_ads` returns effective_status and rejection_reason; Reddit reviews
  ads within up to 48 business hours. Check admin_approval and suspension_reason on the account.
- Conversions missing: `list_reddit_pixels` with views account_last_fired_at, last_fired_at,
  issue_activity, data_quality (match quality 0-10) and integrations (pixel vs CAPI per event).

## Change campaigns

- `update_reddit_status` starts, pauses or archives a campaign, ad group or ad.
  `delete_reddit_entity` deletes. In Opus Growth's tests (no Reddit document states it) a
  campaign had to be archived first and could be deleted only 3 hours later, and an ad or ad
  group changed in the last 3 hours could not be deleted.
- `update_reddit_budget` changes the budget in the account currency: at most +50% per change,
  +100% within 24 hours and an 80% cut at once.
- `update_reddit_campaign`, `update_reddit_ad_group` and `update_reddit_ad` take Reddit's field
  names. After publishing, a campaign's objective, the campaign budget optimization toggle,
  special_ad_categories, view_through_conversion_type and conversion_pixel_id cannot change, nor
  goal_type and optimization_goal; a Standard campaign cannot become Max.
- New ad: `create_reddit_campaign` (with campaign budget optimization it also needs
  conversion_pixel_id, a start time, goal_type, bid_strategy and bid_type), then
  `create_reddit_ad_group` (conversion_pixel_id is required; take it from `list_reddit_pixels`,
  never invent one; without a start time the next full hour is used), then a post: reuse one from
  `list_reddit_posts(profile_id=...)` or `create_reddit_post` (needs profile_id; in Opus Growth's
  tests Reddit rejected click_url on TEXT posts, no Reddit document states it) and poll `list_reddit_posts(job_id=...)` for the t3_ post id, then
  `create_reddit_ad`. After creation only a post's allow_comments can change
  (`update_reddit_post`).
- Max campaigns use the asset library: `upload_reddit_creative_assets`, then poll
  `list_reddit_creative_assets(upload_id=..., profile_id=...)`; rename or delete with
  `update_reddit_creative_asset` and `delete_reddit_creative_asset`.

## Targeting and planning

- `list_reddit_targeting` lists communities, interests, geolocations, devices, languages and
  time zones; `check_reddit_targeting` gives keyword suggestions with monthly views, keyword
  brand safety and location validation.
- `get_reddit_forecast` estimates reach, delivery and bids; nothing is created or reserved.
- `reddit_api_reference` shows Reddit's own field and body definitions for an operation.

## Audiences, pixels and conversions

- `list_reddit_audiences` reads custom and saved audiences. `create_reddit_custom_audience`,
  `update_reddit_audience_users` (identifiers hashed on the server). An audience is usable when
  Reddit's `size_range_upper` is at least 1000; that is Reddit's size range, not a count of
  matched people. Size updates about every 4 hours, processing can take up to 36 hours, and a
  customer list expires 1 year after its last update. Also `delete_reddit_custom_audience`,
  `create_reddit_saved_audience` and `update_reddit_saved_audience` (Reddit has no delete for
  saved audiences).
- `create_reddit_pixel` (needs business_id) and `update_reddit_pixel`. `send_reddit_conversion_events` sends 1-1000
  events from the last 7 days; one invalid event rejects the whole batch.

## Catalogs, split tests, billing and privacy

- `list_reddit_catalogs`, `create_reddit_catalog_item`, `update_reddit_catalog_item`,
  `delete_reddit_catalog_item`, `upsert_reddit_products` and `delete_reddit_products`. Deleting a
  catalog or products cannot be undone; a feed overrides manual product changes.
- `list_reddit_split_tests` reads tests and results; `create_reddit_split_test` creates a DRAFT,
  `update_reddit_split_test` launches or edits it; while a test runs only name, watcher_ids and
  end_time can change, or status CANCELED.
- `list_reddit_billing` is read-only; Reddit's API has no billing writes.
- `create_reddit_data_deletion_job` submits an irreversible privacy request;
  `get_reddit_data_deletion_job` checks it once a day.

## Every operation

The complete list of this area's operations, what each is for and the tool that runs it: `references/operations.md`.
