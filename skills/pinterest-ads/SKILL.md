---
name: pinterest-ads
description: Pinterest Ads with Opus Growth - ad accounts, campaigns, ad groups, ads and shopping ads with their review status, performance and targeting reports, search trends and keyword volumes, creating ads from existing Pins, pausing, budgets and bids, targeting, audiences, Pinterest tags and the Conversions API, product catalogs, promotions, A/B tests, boards and billing records. Use for any Pinterest Ads question or change.
---

# Pinterest Ads

Follow the `opus-growth` skill for approvals, dates and budgets. Every Pinterest operation that
changes something has `confirm`: it previews first (confirm=false) and applies only after the user
approves (confirm=true). Read before you write. New campaigns, ad groups and ads are always
created PAUSED.

## Find the account

- Not connected yet: `connect_pinterest_ads` returns a one-time link; after authorizing, the user
  picks the ad account(s) Opus Growth may use.
- `pinterest_accounts_list` lists the selected ad accounts with account_id, currency, country,
  owner and the user's roles; `all_accessible=true` lists every ad account the login reaches.
- `pinterest_account_info` reads one account, the domains its ads may link to and the countries and
  currencies Pinterest offers for ad accounts.
- `select_ad_account(platform="pinterest")` authorizes another account only when the user asks,
  typically after a tool returned account_not_authorized. On plans with one account per platform
  it replaces the selected account; the preview says so.

## Campaigns, ad groups and ads

- `account_snapshot(platform="pinterest")` gives the whole account in one call.
- `list_entities(platform="pinterest")` lists campaigns, ad groups or ads.
  `pinterest_campaigns_list`, `pinterest_ad_groups_list` and `pinterest_ads_list` return Pinterest's
  full fields: budgets and bids (also in the account currency), targeting, review status and
  rejection reasons. Without `statuses` Pinterest returns only ACTIVE and PAUSED items; page with
  `bookmark`.
- `pinterest_product_group_ads_list` lists the shopping ads of an ad group.

## Reports

- `get_report(platform="pinterest")` for a period report; quote the returned `period`.
- `pinterest_report` for any Pinterest metric by account, campaign, ad group, ad, product group or
  Pin, and `pinterest_targeting_report` by KEYWORD, TARGETED_INTEREST, COUNTRY, REGION, AGE_BUCKET,
  GENDER, PLACEMENT, APPTYPE and other targeting types.
- These reports go back at most 90 days. Older periods: `pinterest_report_request` (up to 914 days
  back, at most 186 days per report), then `pinterest_report_result` with the returned id.
- Days are UTC days, whatever the account's time zone.
- Pinterest's total conversions count every tag event, page visits included. For sales read the
  checkout columns, for leads the lead columns.
- `pinterest_report_options` lists the metric names and shows whether a day's figures are complete.

## Diagnosis

- Not delivering: `pinterest_ads_list` returns the review status and rejection reasons; check that
  campaign, ad group and ad are all ACTIVE and inside their schedule, then compare the bid with
  `pinterest_estimate(view="bid_floor")`.
- Conversions missing: `pinterest_conversions_list` with view tags (last event time) and
  event_quality (match quality) before calling a campaign a failure.

## Change campaigns

- `pinterest_status_update` starts, pauses or archives. Pinterest keeps no delete for campaigns,
  ad groups and ads: ARCHIVED is the end state and cannot be reactivated. Tell the user before
  archiving.
- `pinterest_budget_update` changes a budget or an ad group's bid in the account currency: at most
  +50% per change and +100% within 24 hours.
- `pinterest_campaign_update`, `pinterest_ad_group_update` and `pinterest_ad_update` take
  Pinterest's field names, amounts there in micro currency. `targeting_spec` replaces the whole
  targeting; the preview names what would be dropped.
- New ad: `pinterest_campaign_create`, `pinterest_ad_group_create`, then `pinterest_ad_create` with
  a Pin the account already has. `pinterest_pins_list` lists the Pins; the Pin must be on a public
  board, a Pin on a secret board cannot be promoted. A Pin that is not on Pinterest yet is
  published there by the user first.
- Shopping ads: `pinterest_catalogs_list(view="product_groups")`, then
  `pinterest_product_group_ad_create` in an ad group of a catalog campaign.
- `pinterest_bulk_update` creates or changes many items in one background request;
  `pinterest_report_result(kind="bulk")` shows the outcome.
- `pinterest_schedule_create` plans bid multipliers for a period; `pinterest_ab_test_create` compares
  campaigns or ad groups.

## Targeting and planning

- `pinterest_trends` shows what people search for on Pinterest: growing, monthly, yearly and
  seasonal keywords by region; check seasonal terms before setting a start date.
- `pinterest_targeting_list` lists interests, locations, ages, genders, devices and languages, the
  keywords of a campaign or ad group, and search volumes (view keyword_metrics).
- `pinterest_estimate` gives audience size, the lowest accepted bid and expected delivery; nothing
  is created or reserved.
- `pinterest_api_reference` shows Pinterest's own field and body definitions for an operation.

## Audiences, tags and conversions

- `pinterest_audiences_list` reads audiences, customer lists and audience insights.
  `pinterest_audience_create` builds a customer list (e-mail addresses are hashed before sending),
  or an audience of website visitors, engaged people or similar people (ACTALIKE).
- `pinterest_conversion_create` creates a Pinterest tag; its code still has to be placed on the
  website. `pinterest_conversion_events_send` sends events to the Conversions API; use test=true
  first.

## Catalogs, promotions, organic and access

- `pinterest_catalogs_list` reads catalogs, feeds, feed results, item issues and product groups;
  `pinterest_catalog_create` and `pinterest_catalog_update` change them.
- `pinterest_promotions_list` and `pinterest_promotion_create`: discounts shown on shopping ads.
- `pinterest_boards_list`, `pinterest_pins_list` and `pinterest_profile_info` read the connected
  profile, with Pin and profile analytics.
- `pinterest_business_access_list` shows who has access to the business; `pinterest_billing_list`
  reads invoices and order lines.
- `pinterest_delete` removes boards, Pins, feeds, product groups, promotions, custom
  events and similar items for good.

## Every operation

The complete list of this area's operations, what each is for and the tool that runs it: `references/operations.md`.
