---
name: snapchat-ads
description: Snapchat Ads with Opus Growth - ad accounts, campaigns, ad squads and ads with delivery and review status, performance reports with breakdowns and attribution windows, creatives and media, audiences and customer lists, the Snap Pixel, targeting lookup, reach and bid estimates, and creating, pausing, editing and budgeting campaigns, ad squads and ads. Use for any Snapchat Ads question or change.
---

# Snapchat Ads

Follow the `opus-growth` skill for approvals, dates and budgets. Every Snapchat operation that
changes something has `confirm`: it previews first (confirm=false) and applies only after the user
approves it (confirm=true). Read before you write. Money fields ending in `_micro` are micro-currency
(1,000,000 = 1 unit of the account currency); tool parameters such as budgets and bids take the
account currency.

## Find the account

`list_snapchat_ad_accounts` lists the connected ad accounts with organization, currency, time zone,
status and the user's roles (manageable=false for read-only roles such as Reports).
`get_snapchat_ad_account` adds billing, funding sources and the spend cap;
`get_snapchat_organization` shows the organization. Not connected yet: `connect_snapchat_ads`
returns a one-time link; the login's role decides what the AI can do (Admin or General for
campaigns, ad squads and ads, Creative for creatives and media, Audience for audiences, Reports
for read-only reporting).

## Structure and status

- `list_snapchat_campaigns`, `list_snapchat_ad_squads` (the ad set level) and `list_snapchat_ads`
  return status and delivery_status; ad squads also carry optimization goal, bid, budget,
  placement and full targeting. `list_entities(platform="snapchat")` lists the same levels.
- Rejected ad: `list_snapchat_ads` gives review_status and review_status_reasons.
- Before saying conversions are missing, read `list_snapchat_pixels` (include_domain_stats=true
  with a pixel_id shows the domains it fired on). Pixels are created in Snapchat Ads Manager.

## Performance

- `get_report(platform="snapchat")` for a period report; `account_snapshot(platform="snapchat")`
  for one picture of every campaign with change dates, lifetime and recent performance.
- `snapchat_performance_report` for any stats field at account, campaign, ad squad or ad level
  (account level is spend only unless a breakdown is set), report_dimension insights (country,
  region, age, gender, os, lifestyle_category ...; region, dma, make and lifestyle_category carry
  no conversions) and attribution windows. A normal call covers at most 31 days at DAY and 7 at
  HOUR granularity; `async_report=true` starts a CSV report job for longer ranges (it has no
  `confirm`, so say you are starting it).
- Snapchat updates stats about every 15 minutes and finalizes them 48 hours after the day ends
  (lifetime totals 48-72 hours); say so instead of reading the last two days as a drop.
- Attribution: Snapchat's default is 28-day swipe and 1-day view; a 28-day view window no
  longer exists (https://developers.snap.com/marketing-api/Ads-API/measurement). Quote the
  window with the numbers.
- Demographic reports have no "35+" age bucket any more; do not compare that row with older
  reports.

## Change campaigns, ad squads and ads

- Pause or start: `update_snapchat_campaign_status`, `update_snapchat_ad_squad_status`, or
  `update_snapchat_ad` with status. Pausing keeps an entity; `delete_snapchat_campaign`,
  `delete_snapchat_ad_squad` and `delete_snapchat_ad` remove it. Creatives and media cannot be
  deleted here.
- Budgets: `update_snapchat_campaign_budget` (spend caps, minimum 20) and
  `update_snapchat_ad_squad_budget` (daily minimum 5). At most +50% per change, +100% within
  24 hours and an 80% cut at once; the preview shows current and new. A campaign's lifetime
  spend cap cannot go below about 1.1 times what it already spent.
- Other fields: `update_snapchat_campaign`, `update_snapchat_ad_squad` (changing targeting sends
  the ads back to review; optimization_goal cannot change), `update_snapchat_creative` (every ad
  using it is re-reviewed).
- Bids: `update_snapchat_ad_squad` with `bid`; LOWEST_COST_WITH_MAX_BID and TARGET_COST need a
  bid, and bids pass a safety check (allow_high_bid=true only on purpose).
- New: `create_snapchat_campaign` (always PAUSED), `create_snapchat_ad_squad` (exactly one of a
  daily or a lifetime budget; targeting must include a location) and `create_snapchat_ad`
  (PAUSED unless status="ACTIVE"). Snapchat reviews every new ad.
  An ad squad without `conversion_window` gets SWIPE_28DAY_VIEW_1DAY, and Snapchat returns a
  warning (sub_request_warnings) instead of an error; set the window on purpose for conversion
  goals and mention the default when it was applied.
- Placement INTERSTITIAL_SPOTLIGHT merges into INTERSTITIAL_CONTENT on 15 February 2027; ad
  squads that use only INTERSTITIAL_SPOTLIGHT stop delivering then
  (https://developers.snap.com/marketing-api/Ads-API/ad-squads). Do not build new ad squads on
  it alone.
- Creative path: `upload_snapchat_media` (image up to 5 MB or video up to 32 MB; 1080x1920 is
  Snapchat's recommended size) or `list_snapchat_media` for a READY media, then
  `create_snapchat_creative` (headline at most 34 characters, brand_name at most 32), then
  `create_snapchat_ad`. `list_snapchat_creatives` finds an existing creative to reuse and shows
  its review status.

## Targeting and estimates

`search_snapchat_targeting` finds targeting ids (country, region, age, Snap Lifestyle Categories and more).
`estimate_snapchat_audience_size` and `estimate_snapchat_bid` give reach and bid ranges for an
existing or planned ad squad. `snapchat_api_reference` explains documented fields and allowed
values for the fields, targeting and report arguments.

## Audiences

`list_snapchat_audiences` shows size, upload and targetable status. `create_snapchat_audience`
makes an empty customer list or a lookalike; `add_snapchat_audience_users` and
`remove_snapchat_audience_users` take emails, phones or mobile ad ids (hashed on the server, at
most 100,000 per call; `remove_all=true` empties the list). `update_snapchat_audience` and
`delete_snapchat_audience` (a deleted audience cannot be retrieved) also preview first.

## Past changes (dated)

- 11 September 2026: "35+" age bucket removed from demographic reports
  (https://developers.snap.com/marketing-api/Ads-API/changelog).
- 15 September 2026: an empty `conversion_window` defaults to SWIPE_28DAY_VIEW_1DAY with a warning.
- 15 February 2027: INTERSTITIAL_SPOTLIGHT merges into INTERSTITIAL_CONTENT.

## Every operation

The complete list of this area's operations, what each is for and the tool that runs it: `references/operations.md`.
