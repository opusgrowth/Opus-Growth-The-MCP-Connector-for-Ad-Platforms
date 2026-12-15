---
name: chatgpt-ads
description: ChatGPT Ads (OpenAI Ads) with Opus Growth - connecting an ad account, campaigns, ad groups, context hints, bids, chat card ads, spend limits, conversion pixels and events, insights and delivery diagnosis. Use for any ChatGPT Ads or OpenAI Ads question or change. Covers who sees ChatGPT ads, how matching works without keywords, and why an ad gets no impressions.
---

# ChatGPT Ads

Follow the `opus-growth` skill for preview, confirm, dates and budgets. Structure: campaign
(objective clicks, reach or conversions; daily or lifetime budget; locations; schedule) → ad
group (max bid, context hints) → ad (chat card: title, body, image, target URL). Budgets and bids
are in the account currency.

## Connecting

A ChatGPT Ads account connects with its Ads API key from OpenAI Ads Manager > Settings > Ads API
key, which the user enters in the Opus Growth panel (Connections); never ask for the key in the chat.
Each key belongs to one ad account. Opus Growth stores it encrypted and sends it only to OpenAI's Ads
API. `manage_chatgpt_ads_accounts`
lists, checks or changes the default of connected accounts.

## How ChatGPT ads are matched and shown

- Who sees ads (https://help.openai.com/en/articles/20001047-ads-in-chatgpt): users on the Free
  and Go plans, and also logged-out users (only ads suitable for everyone), in the countries
  OpenAI has opened (`chatgpt_ads_geo_lookup` shows where the account can advertise). Mature
  content goes only to eligible logged-in adults. Plus, Pro, Business, Enterprise and Edu users
  and anyone under 18 see no ads, and Free users can choose an ad-free option. In the EEA and
  Switzerland ads are not personalized. Sensitive conversations (for example health and mental
  health) show none.
- Selection is a relevance-weighted auction: the most relevant ad wins, not simply the highest
  bid. Relevance comes from the context hints, the landing page, the ad's title and body, and the
  conversation.
- **Context hints are not keywords.** Write short, natural sentences about the product, use case
  or need ("Lightweight trail running shoes for rocky terrain"), not audiences ("California
  customers") and not single words ("Shoes"). A hint matches conversations in its own language:
  for several countries, write hints in each language buyers chat in. Up to 2000 per ad group.
- Hints are a list on the ad group. `update_chatgpt_ads_ad_group` adds, replaces, removes or
  clears them; to add one hint, use add mode rather than sending a shorter full list.
- Send clicks to the page that matches the hint, not the homepage; a generic destination loses
  relevance.

## Building

1. `create_chatgpt_ads_campaign` (always created paused; `chatgpt_ads_status` turns it on after the user's review).
2. `create_chatgpt_ads_ad_group` with `max_bid` and context hints. A bid can never exceed the
   campaign's daily budget.
3. `create_chatgpt_ads_ad`: a chat card needs an image (`image_url`, uploaded for you). Creating
   an ad submits it for OpenAI review. `chatgpt_ads_ad_preview` shows the card. OpenAI also
   offers multi-image ads (4-6 square images of at least 640x640); this connection creates
   single-image cards, so multi-image ads are built in OpenAI Ads Manager.
4. Conversions objective: a pixel and a standard event must exist and fire
   (`chatgpt_ads_conversion_setup`, `create_chatgpt_ads_event_setting`); custom events can only be
   measured, not optimized for.
5. Activate with `chatgpt_ads_status` on request. Archiving cannot be undone through the API.

## No impressions?

Run `diagnose_chatgpt_ads_delivery` first. It follows OpenAI's troubleshooting order: account
(status, brand review, integrity review, account spend limit, prepaid balance), campaign
(status, schedule, budget left, locations, conversion events), ad group (bid vs budget type,
`bid_too_low`, hint count and language), ad (review status, landing page reachability and
redirects), then an hourly timeline that spots every campaign stopping at the same hour (an
account-level cause).
- OpenAI does not evaluate `bid_too_low` until 24 hours after an ad group edit. Do not raise
  bids again before then.
- Account spend limits: `chatgpt_ads_spend_limits` reads them, `manage_chatgpt_ads_spend_limit`
  changes them. Raising one commits real money: only on the user's explicit request.
- Restricted categories (OpenAI ad policy, https://openai.com/policies/ad-policies/): "Ads for
  healthcare and medicine outside of the US are generally prohibited"; financial services
  outside the US need OpenAI's approval; legal services only for providers licensed in the US.
  Tell a clinic or finance advertiser outside the US this before building; no bid, budget or
  hint change fixes it.
- The daily budget minimum depends on the account currency; there is no fixed USD amount. When
  a budget is too low, OpenAI's error states the required amount; quote it.

## Attribution

Conversions are attributed through the `oppref` click parameter; the site must keep it
(server-side) until the conversion, or sales show up as direct traffic.
Conversions are in Insights: `chatgpt_ads_insights` with `conversions=true` (period total or
daily) adds conversions, CPA, conversion rate, attributed sales and ROAS; they settle over about
a day. OpenAI's attribution windows are 7, 14 or 30 days after a click (default 30) and 0 or 1
day after a view (default 1) (https://developers.openai.com/ads/api-reference/insights.md).
Say which windows the numbers use.

## Anecdotal advertiser reports

Unverified observations from advertisers, not OpenAI documentation or Opus Growth measurements.
Mention them as such, and never as the reason for a change on their own:
- Daily budgets seemed to pace more evenly than lifetime budgets.
- Delivery came in pulses (a few active days, then quieter days); judging over at least a week
  avoids reading a quiet day as a problem.
- Long, wordy context hints seemed to reduce delivery; many short, specific hints were preferred.

## Changing budgets

A campaign has one budget type. Switching a lifetime-budget campaign to a daily budget cannot be
undone (a lifetime budget would need a new campaign); the preview says so. Insights:
`chatgpt_ads_insights`, details `chatgpt_ads_details`.

## Past changes (dated)

- 30 September 2026: conversion metrics and attribution windows added to Insights.
- 26 October 2026: multi-image ads.
- 20 November 2026: ad policy version with the healthcare, finance and legal restrictions above.

## Every operation

The complete list of this area's operations, what each is for and the tool that runs it: `references/operations.md`.
