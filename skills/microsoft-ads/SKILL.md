---
name: microsoft-ads
description: Microsoft Advertising (Bing) with Opus Growth - campaigns, ad groups, keywords, negatives, responsive search ads, extensions, location, device, demographic and schedule targeting, bid strategies, UET tags, conversion goals, offline conversions, remarketing and reports. Use for any Microsoft Advertising or Bing Ads question or change. Covers bid strategies that need a conversion goal first and what the API cannot show.
---

# Microsoft Advertising

Follow the `opus-growth` skill for preview, confirm, dates and budgets. Structure mirrors Google
Search: campaign → ad group → keywords and responsive search ads. Budgets are daily, in the
account currency.

## Which tool

| Need | Tool |
|---|---|
| One-call picture | `account_snapshot` (platform microsoft) |
| Performance | `microsoft_performance_report`, `microsoft_entity_performance_report`, `get_report` |
| Custom report columns | `microsoft_report_query` |
| What people searched | `microsoft_search_terms_report` |
| Accounts | `list_microsoft_accounts` |

## Building a Search campaign

1. `create_microsoft_campaign` (Search, Audience or Shopping); created paused. Microsoft removed
   the separate Dynamic Search Ads campaign type: such campaigns now read as Search, and dynamic
   ads live in a dynamic ad group inside a Search campaign
   (https://learn.microsoft.com/en-us/advertising/campaign-management-service/campaign?view=bingads-13).
   Do not create a DynamicSearchAds campaign; this connection does not create dynamic ad groups,
   so the user adds one in Microsoft Advertising.
   AI Max for Search is generally available and Microsoft turns it on by
   default for new Search campaigns; `create_microsoft_campaign` creates them with AI Max off
   unless `ai_max=true`.
2. Targeting: resolve places with `microsoft_location_search`, then
   `add_microsoft_location_target`; devices, age and gender, schedule with
   `add_microsoft_device_target`, `add_microsoft_demographic_target`, `add_microsoft_ad_schedule`.
   Add the location target before enabling; check it with the campaign read-back.
3. `create_microsoft_ad_group`, `add_microsoft_keywords`, `create_microsoft_responsive_search_ad`
   (as on Google: many distinct headlines, 3-4 descriptions).
4. Extensions: `add_microsoft_ad_extensions` (sitelinks, callouts and others), edit sitelinks with
   `update_microsoft_sitelink`.
5. Read back with `list_microsoft_campaigns` / `list_microsoft_ads`, enable on request with
   `update_microsoft_campaign_status`.

## Bidding

- MaxConversions, TargetCpa, TargetRoas and MaxConversionValue need a conversion goal in the
  account first: `list_microsoft_uet_tags` → install the tag on the site → 
  `create_microsoft_conversion_goal`. Without a goal Microsoft rejects them. MaxConversionValue
  and TargetRoas optimize conversion value: in our test a goal whose revenue was 0 was not enough
  (error 4733) and a goal with a revenue value was, so check `revenue_value` in
  `list_microsoft_conversion_goals` first.
- Conversion volume: Microsoft's documentation says Maximize Conversions stops optimizing below
  30 conversions in 30 days; its November 2026 guidance says the strategy can start once the
  account has at least 5 conversions
  (https://learn.microsoft.com/en-us/advertising/guides/budget-bid-strategies?view=bingads-13).
  Give the user both.
- Read-back names differ from what was set, and that is not a failed change: TargetCpa is stored
  as MaxConversions with a target CPA, TargetRoas as MaxConversionValue with a target ROAS, and
  ManualCpc may read back as EnhancedCpc
  (https://learn.microsoft.com/en-us/advertising/campaign-management-service/biddingscheme?view=bingads-13).
- **Target ROAS is a ratio: 3.5 = 350%.** Microsoft accepts 0.01 (1%) to 1,000 (100,000%) and
  stores the number as sent; Microsoft Advertising shows it as a percentage (3.5 appears as 350)
  (measured on Opus Growth's own account, 25 November 2026; reference:
  https://learn.microsoft.com/en-us/advertising/campaign-management-service/targetroasbiddingscheme?view=bingads-13).
  `set_microsoft_bid_strategy` takes the ratio (0.01 to 49.99) or a percentage (50 to 100,000:
  350 is sent as 3.5), and its preview shows the ratio that will be sent. `list_microsoft_campaigns`
  shows `targetRoas` (ratio) and `targetRoasPercent`. Google Ads uses the same ratio.
- Max CPC: a new Max CPC limit can no longer be added to a campaign that is not in a portfolio
  bid strategy (error 611274)
  (https://learn.microsoft.com/en-us/advertising/campaign-management-service/maxclicksbiddingscheme?view=bingads-13).
  Portfolio bid strategies keep Max CPC: `create_microsoft_portfolio_bid_strategy` creates one
  (for example MaxConversions with `max_cpc`), `assign_microsoft_portfolio_bid_strategy` moves
  the campaign into it, `update_microsoft_portfolio_bid_strategy` changes the ceiling for every
  campaign in it, and `list_microsoft_portfolio_bid_strategies` reads them. A portfolio's type
  cannot change, and Search and Shopping campaigns can use one, Performance Max cannot
  (https://learn.microsoft.com/en-us/advertising/campaign-management-service/bidstrategy?view=bingads-13).
- Avoid stacking bidding changes; change one thing, wait, measure.

## Conversions and audiences

- UET tag (`create_microsoft_uet_tag`) must be installed on every page before goals or
  remarketing lists (`create_microsoft_remarketing_list`) work.
- URL goals match a thank-you page path (`Contains`, `BeginsWith`, `Equals`, regex).
- Offline conversions (`upload_microsoft_offline_conversions`) need the click id (MSCLKID)
  captured on the site at the time of the click; auto-tagging must be on. Upload no earlier than
  2 hours after creating the offline conversion goal; uploaded conversions can take up to 6 hours
  to appear
  (https://learn.microsoft.com/en-us/advertising/campaign-management-service/applyofflineconversions?view=bingads-13).
- LinkedIn profile targeting (company, industry, job function) on Search and Shopping campaigns:
  `add_microsoft_demographic_target` with a bid adjustment.

## Keywords and negatives

Use the `keywords` skill for the method. Microsoft tools: `microsoft_search_terms_report`,
`add_microsoft_negative_keywords`, `remove_microsoft_negative_keywords`,
`update_microsoft_keyword` (bid, status, match type). Apply the volume rule of the `opus-growth`
skill before calling a term a waste; a small account takes longer to reach it.

## Limits worth knowing

- The Microsoft Advertising API exposes no creation date on campaigns; campaign start and end
  dates apply only to Audience campaigns. `microsoft_change_history` is the change report (who,
  old value, new value). A change can take about an hour to appear there.
- Many advertisers import Google Ads campaigns into Microsoft. Imported campaigns keep Google's
  structure, but budgets, bids and negatives drift unless the import is scheduled; compare
  before assuming they match.

## Past changes (dated)

- 4 August 2025: TargetCpa and TargetRoas started converting to MaxConversions and
  MaxConversionValue with a target.
- 27 August 2026: AI Max for Search generally available
  (https://about.ads.microsoft.com/en/blog/post/august-2026/reimagining-search-campaigns-for-the-ai-era-with-ai-max).
- 1 October 2026: no new Max CPC on campaigns outside a portfolio strategy; from 12 January 2027
  the field is gone for new campaigns and campaigns that do not use it.

## Every operation

The complete list of this area's operations, what each is for and the tool that runs it: `references/operations.md`.
