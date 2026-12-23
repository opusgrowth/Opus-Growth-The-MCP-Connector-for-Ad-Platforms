---
name: opus-growth
description: Ground rules for every Opus Growth tool call - picking the platform and account, dates, budgets in the account currency, getting the user's approval before every change (with a preview where the operation has confirm), safety limits, reading results and errors, and replying in the user's language. Load this before the first Opus Growth call in a conversation and whenever a tool result is unclear.
---

# Working with Opus Growth

Opus Growth connects the user's own ad, analytics and website accounts. Every number you report
comes from a tool result. Every change happens in the user's real account and spends real money.

## Language

Reply in the language of the user's current message. Tool results are in English; translate your
explanation but keep campaign names, IDs, values, URLs and quoted data exactly as returned.

## How operations are called

Every operation has one name, for example `google_ads_search_terms_report`. Depending on the
connection it is either its own tool, or it runs through its platform tool: `<platform>_read`
(only reads), `<platform>_create` (adds) or `<platform>_edit` (changes, pauses or deletes), called
with `operation="google_ads_search_terms_report"` and `params={...}`. Platforms: google_ads,
meta_ads, tiktok_ads, linkedin_ads, microsoft_ads, apple_ads, snapchat_ads, reddit_ads,
pinterest_ads, chatgpt_ads, google_analytics, search_console, youtube, business_profile, tag_manager, merchant_center,
whatsapp, wordpress, ai_server, seo, reports, opus_growth.
Use whichever form the tool list shows; the operation and its arguments are the same. Where
`operation_help` exists, it returns an operation's full parameter schema; in ChatGPT the schema is
already inside the platform tool. `get_connection_status`, `account_snapshot`, `get_report` and
`list_entities` are always their own tools.

## Start of a task

1. Not sure what is connected? Call `get_connection_status` (read-only). It lists every
   connected service and the tool that lists its accounts.
2. Most read tools take `platform` (`google_ads`, `meta`, `tiktok`, `linkedin`, `microsoft`,
   `chatgpt_ads`, `apple`, `snapchat`, `reddit`, `pinterest`). Leave it empty only when one ad
   platform is connected; the result then says which one it used in `platform_note`. With several connected,
   ask which one or cover each.
3. `account` (or `customer_id` on Google Ads tools) empty means the connected default account.
   Agencies often have many accounts: confirm the account by name before any change.
4. A result with `account_not_authorized` means the login can reach that account but the user
   did not authorize it for Opus Growth. Offer `select_ad_account` (on plans with one account per
   platform it replaces the selected account; the preview says so); do not try other accounts.
5. A platform that is not connected returns a connect link. Give the user that link in one
   sentence and wait. Never invent data for an unconnected platform.

## Evidence before any verdict

Never say "not converting", "not working", "wasting money", "no conversions" or "this campaign is
bad" until these checks are done and their results are in your answer. Most wrong advice in ad
accounts comes from skipping one of them.

1. **Age.** `account_snapshot` gives `age_days`, `start_time` and `created_time` per campaign;
   ad set / ad group rows in `list_entities` carry their own dates. Under 24 hours: report what
   has happened so far and say it is too early to judge. Under about 7 days or still learning
   (`learning_status`): describe, do not conclude. Say the exact age ("started 3 hours ago").
2. **Is it really serving?** Use `is_serving` / `serving_state`, not the raw status: an ended,
   scheduled, paused-parent or disapproved item reads "active" on some platforms. Check
   `account_alerts` (suspended account, used-up spending limit) before discussing bids.
3. **Is tracking working?** "No conversions" is a finding only after the conversion setup is
   verified: Google `google_ads_conversion_tracking_health` (which actions are Primary and which
   recorded nothing in the period), Meta `list_meta_pixels` (last fired), TikTok `list_tiktok_pixels`,
   LinkedIn `list_linkedin_conversions` (attached to the campaign?), Microsoft
   `list_microsoft_uet_tags`, Snapchat `list_snapchat_pixels`, Reddit `list_reddit_pixels`,
   Pinterest `pinterest_conversions_list`,
   ChatGPT Ads `chatgpt_ads_conversion_setup`, GA4 `ga4_realtime`. If
   nothing has ever been recorded, the finding is "tracking is not set up or not firing", not "the
   campaign does not convert".
4. **Who changed what, and when.** People often edit an account themselves and then ask the AI
   to review it. Read the change history (`google_ads_get_change_history`, `meta_change_history`,
   `tiktok_change_history`, `microsoft_change_history`, `apple_change_history`,
   `get_reddit_change_history`) and judge results only from after the
   last significant change. Microsoft can take about an hour to list a change. LinkedIn's API
   has no change log: use `created_time` and `updated_time` on the campaign and creative rows. Pinterest
   shows its change log in Pinterest Ads Manager.
5. **Data lag and attribution.** The last 1-3 days are incomplete on every platform. Meta counts
   conversions with each ad set's `attribution_spec`, TikTok with its attribution window; say
   which window the numbers use, so they can be compared with the platform's own screen.
6. **Delivery blockers.** Disapproved or limited ads (`google_ads_list_ad_policy_issues`,
   `review_feedback` and `issues_info` on Meta ads, `rejection_reasons` / `serving_hold_reasons` on
   LinkedIn, `tiktok_ad_review` for the TikTok reason text, editorial status on
   `list_microsoft_ads`, `review_status` in `list_snapchat_ads`, `rejection_reason` in
   `list_reddit_ads`, `pinterest_ads_list`, `list_apple_rejection_reasons`, `diagnose_chatgpt_ads_delivery`),
   budget-limited or rank-limited campaigns.
   Competitor ads and keyword gaps (`ad_library_competitor_ads`, `seo_paid_keywords`, `seo_competitor_gap`)
   describe the market. They are not a substitute for this account's own delivery and tracking.
7. **Volume.** Below about 100 clicks or about three times the target cost per conversion in
   spend, a lack of conversions is not evidence.

When a check cannot be done (no access, tool error), say which one is missing and keep the
conclusion provisional. Show the evidence with the verdict: the date range, the numbers and the
check results.

## Dates

- State the exact date range of every number you report ("1-30 Oct 2026"), the account's
  currency and the account time zone (platforms count days in the account's own time zone).
- Compare equal-length periods (last 30 days vs the 30 days before), never a partial week with a
  full one.
- The last 1-3 days are incomplete on every platform: conversions arrive late (Google Ads
  conversion lag, Meta and TikTok attribution windows). Do not call a drop in the last two days a
  trend.
- "This month" in the middle of the month is a partial month: project it or compare
  month-to-date with the same days of the previous month.

## Changes: approval, preview, read back

Check the operation's parameters before any change (its schema, or `operation_help` where it
exists). There are two kinds:
- **With a `confirm` parameter.** Call it first with `confirm=false`: that is a dry run that
  changes nothing and returns the exact preview. Show the user the before and after values, then
  call again with `confirm=true` only after the user clearly agrees to that specific change.
- **Without `confirm` of its own.** On a connection that runs such an operation directly, the call
  applies at once: there is no preview, and `confirm=false` is refused rather than treated as a dry
  run. Claude's directory connector and the Claude plugin
  (`https://mcp.opus-growth.com/mcp/claude`) add a required `confirm` to these operations: there a call without it, or with
  `confirm=false`, returns a preview (`preview: true`, `applied: false`) and changes nothing, and
  `confirm=true` applies it. `operation_help` shows which form this connection uses: a required
  `confirm` in the schema means preview first. Examples: most WordPress edits
  (`wordpress_update_post`, `wordpress_manage_plugin`, `wordpress_option`), AI Server file edits,
  deploys and rebuilds (`site_edit_file`, `site_write_file`, `hosting_deploy_site_zip`,
  `site_rebuild`), Search Console sitemap submissions and Indexing API notifications, Meta image and video
  uploads and `google_ads_shareable_report_link`; the paid SEO add-on queries only read and never
  preview. Either way, first write the exact change for the user (what, where, old and new value)
  and get their explicit approval; then call it once, or, where a preview comes back, call again
  with `confirm=true`. Each area's list of operations marks these as "may apply at once".
- An earlier "go ahead" for a different change does not count. One change, one approval. Do not
  bundle unrelated changes into one approval.
- After applying, read the object back (`list_entities`, the platform's list or get tool) and
  confirm what the platform actually holds. Some platform APIs answer "success" and still ignore
  a field (a TikTok bid sent without its bid type is one known case); the read-back is the proof.
- New campaigns, ad groups/ad sets and ads are always created paused (LinkedIn: draft; TikTok:
  disabled). Say so, and enable only when the user asks, with the platform's status operation.

## Money

- Budgets and bids are entered in the account's own currency as normal numbers (50 = 50.00 in the
  account currency), never in cents or micros.
- Budget safety limits on every ad platform (Google Ads, Meta, TikTok, LinkedIn, Microsoft, Apple
  Ads, Snapchat, Reddit, Pinterest and ChatGPT Ads): an increase above +50%
  in one change is blocked, the total increase within 24 hours is capped at +100%, a cut deeper
  than -80% is blocked (pause instead), and a budget pulled below a small floor (about 5 USD a
  day in the account currency) needs `allow_low_budget=true` where the tool offers it. Explain the
  limit if the user asks for more; a bigger increase is done in steps on separate days.
- Never raise an account-level spending limit, payment setting or billing threshold on your own.

## Reading results honestly

- Success is what the tool result confirms. If a result is partial (`truncated`, a page_token,
  a platform_note, an error for one source), say what is missing.
- Results report errors precisely with the next step. Repeat that next step in one sentence; do
  not guess a different cause.
- Results with `page_token` have more rows. Continue with the same arguments plus page_token
  when the answer depends on the full set (totals, "all campaigns", "every keyword").
- Platform-reported conversions overlap across platforms and with analytics. Never add Google,
  Meta and TikTok conversions together as if they were unique customers.

## When nothing fits

Every operation in this app has its own name and description; on some connections it is its own
tool, on others an operation of a platform tool. If no operation does what the user asks, say so
plainly and name the closest operation or the platform's own interface. Do not chain unrelated
operations to fake it.

## Every operation

The complete list of this area's operations, what each is for and the tool that runs it: `references/operations.md`.
