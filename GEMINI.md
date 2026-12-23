# Opus Growth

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

The complete list of this area's operations, what each is for and the tool that runs it: `skills/opus-growth/references/operations.md`.

## Areas

Read the area file before working in that area: it has the platform rules and the limits verified in real accounts. Each area's operations file lists every operation of the area.

- **ai-server** (skills/ai-server/SKILL.md; operations: skills/ai-server/references/operations.md): Websites hosted on Opus Growth AI Server: building, editing and publishing sites on the user's own hosting server, deploying a zip, rebuilding Next.js or Vite sites, redirects, blocked paths, headers, DNS records, form submissions and email relay, database backups, snapshots and releases, screenshots and the Google tag gateway. Use for any question or change on a website hosted with Opus Growth.
- **analytics-search** (skills/analytics-search/SKILL.md; operations: skills/analytics-search/references/operations.md): Google Analytics 4 and Google Search Console with Opus Growth - traffic and key events by channel, source and landing page, organic queries and pages, index status, sitemaps, and how paid and organic fit together. Use for website traffic, SEO performance in Search Console or indexing problems.
- **apple-ads** (skills/apple-ads/SKILL.md; operations: skills/apple-ads/references/operations.md): Apple Ads (formerly Apple Search Ads) with Opus Growth - ad accounts, App Store and Apple Maps campaigns, ad groups, keywords and negative keywords, ads and creatives, performance and search term reports, impression share, search term popularity, Apple's recommendations and keyword suggestions, app eligibility and rejection reasons, change history, and changes to status, budgets, bids and keywords. Use for any Apple Ads or App Store ads question or change.
- **business-profile** (skills/business-profile/SKILL.md; operations: skills/business-profile/references/operations.md): Google Business Profile (Google Maps listing) with Opus Growth - locations, details, hours, categories, services, photos and videos, posts, reviews and replies, verification, performance insights and the searches people use to find the business. Use for local visibility, Maps listings, reviews or Business Profile questions and changes.
- **chatgpt-ads** (skills/chatgpt-ads/SKILL.md; operations: skills/chatgpt-ads/references/operations.md): ChatGPT Ads (OpenAI Ads) with Opus Growth - connecting an ad account, campaigns, ad groups, context hints, bids, chat card ads, spend limits, conversion pixels and events, insights and delivery diagnosis. Use for any ChatGPT Ads or OpenAI Ads question or change. Covers who sees ChatGPT ads, how matching works without keywords, and why an ad gets no impressions.
- **client-reporting** (skills/client-reporting/SKILL.md; operations: skills/client-reporting/references/operations.md): Marketing reports with Opus Growth - a designed PDF across all connected platforms, a live Looker Studio (Data Studio) dashboard, a shareable white-label Google Ads page, agency roll-ups across many accounts, and the raw numbers for a custom report. Use when the user asks for a report, a monthly or weekly summary for a client or boss, a dashboard, or a link to share.
- **connect** (skills/connect/SKILL.md): Connect Opus Growth to an AI app (ChatGPT, Claude, Grok, Cursor, Claude Code, Gemini CLI and other MCP clients) and connect the first ad or analytics account. Use when Opus Growth tools are not available yet, when the user asks how to install or set up Opus Growth, or when a tool says a platform is not connected.
- **google-ads** (skills/google-ads/SKILL.md; operations: skills/google-ads/references/operations.md): Google Ads with Opus Growth - Search, Performance Max, Shopping, Demand Gen, Display and App campaigns, keywords, negatives, search terms, ads and extensions, bidding, audiences, conversion tracking, experiments and recommendations. Use for any Google Ads or AdWords question or change. Covers the traps where Google reports "active" while nothing serves, and the changes Google's API does not allow.
- **keywords** (skills/keywords/SKILL.md): Keyword research, search-term mining and negative keywords with Opus Growth for Google Ads and Microsoft Advertising - Keyword Planner ideas and volumes, match types, which search terms to add or exclude, shared negative lists and keyword cleanup. Use when the user asks for keywords, negatives, search terms, or why ads show for the wrong searches.
- **launch** (skills/launch/SKILL.md): Plan and build a new ad campaign with Opus Growth on Google Ads, Meta, TikTok, LinkedIn, Microsoft, Apple Ads, Snapchat, Reddit, Pinterest or ChatGPT Ads - choosing the platform and campaign type, budget, locations, landing page, tracking, structure, ads and extensions - created paused, read back and launched only on request. Use when the user wants to start advertising, create a campaign or copy a working setup to another platform.
- **linkedin-ads** (skills/linkedin-ads/SKILL.md; operations: skills/linkedin-ads/references/operations.md): LinkedIn Ads with Opus Growth - campaign groups, campaigns (ad sets), Company Page posts and dark posts, sponsored content, text ads, targeting by job title, function, seniority, industry and company, audience forecasts, bids, conversions, lead gen forms and analytics. Use for any LinkedIn Campaign Manager question or change. Covers LinkedIn's renamed levels, what "active" means, image ads through page and dark posts, and lead access requirements.
- **measurement** (skills/measurement/SKILL.md): Conversion tracking with Opus Growth - auditing and fixing Google Ads conversion actions, Google Analytics 4 key events and the Ads link, Google Tag Manager tags and publishing, Meta pixel and Conversions API, TikTok pixel and events, LinkedIn Insight Tag conversions, Microsoft UET goals, Snap Pixel, Reddit pixel and Conversions API, Pinterest tag, ChatGPT Ads pixels, offline CRM conversions and click-fraud checks. Use when conversions look wrong, are missing, or tracking needs to be set up.
- **merchant-center** (skills/merchant-center/SKILL.md; operations: skills/merchant-center/references/operations.md): Google Merchant Center with Opus Growth - accounts, products and their status, item issues and account issues, data sources, product performance on free listings and Shopping ads, adding and editing products in an API data source, and the Google Ads link. Use for any Merchant Center or Google Shopping product question or change.
- **meta-ads** (skills/meta-ads/SKILL.md; operations: skills/meta-ads/references/operations.md): Meta Ads (Facebook and Instagram) with Opus Growth - campaigns, ad sets, ads, Instagram post ads, click-to-WhatsApp, Messenger and Instagram Direct ads, lead forms, audiences, pixels and conversions, reporting and change history. Use for any Facebook, Instagram, WhatsApp-ad or Meta Ads Manager question or change. Covers learning-phase rules, messaging setup that silently breaks delivery, and why Meta's numbers can mislead.
- **microsoft-ads** (skills/microsoft-ads/SKILL.md; operations: skills/microsoft-ads/references/operations.md): Microsoft Advertising (Bing) with Opus Growth - campaigns, ad groups, keywords, negatives, responsive search ads, extensions, location, device, demographic and schedule targeting, bid strategies, UET tags, conversion goals, offline conversions, remarketing and reports. Use for any Microsoft Advertising or Bing Ads question or change. Covers bid strategies that need a conversion goal first and what the API cannot show.
- **optimize** (skills/optimize/SKILL.md): Find and fix wasted ad spend with Opus Growth - search terms and keywords that spend without converting, placements and audiences that never convert, budget pacing, and moving budget to what works across Google Ads, Meta, TikTok, LinkedIn, Microsoft, Apple Ads, Snapchat, Reddit and Pinterest. Proposes each change with its evidence and applies it only after the user agrees to that change.
- **performance-review** (skills/performance-review/SKILL.md): Review how ad accounts are performing with Opus Growth - one platform or all connected ones - with exact date ranges, period-over-period comparison, the few numbers that matter for the goal, and a short list of concrete next steps. Use when the user asks how campaigns are doing, for a weekly or monthly review, "what is working", or why results changed.
- **pinterest-ads** (skills/pinterest-ads/SKILL.md; operations: skills/pinterest-ads/references/operations.md): Pinterest Ads with Opus Growth - ad accounts, campaigns, ad groups, ads and shopping ads with their review status, performance and targeting reports, search trends and keyword volumes, creating ads from existing Pins, pausing, budgets and bids, targeting, audiences, Pinterest tags and the Conversions API, product catalogs, promotions, A/B tests, boards and billing records. Use for any Pinterest Ads question or change.
- **reddit-ads** (skills/reddit-ads/SKILL.md; operations: skills/reddit-ads/references/operations.md): Reddit Ads with Opus Growth - ad accounts, campaigns, ad groups and ads with their status and rejection reasons, performance reports and change history, pausing, budgets and edits, posts and the asset library, targeting (communities, interests, keywords, locations), forecasts, audiences, pixels and the Conversions API, product catalogs, split tests and read-only billing records. Use for any Reddit Ads question or change.
- **seo** (skills/seo/SKILL.md; operations: skills/seo/references/operations.md): SEO and AI-search visibility with Opus Growth - keyword research and trends, rankings and rank tracking, competitor keyword gaps and paid keywords, backlinks, technical crawls and page audits, Core Web Vitals, content briefs, Google AI Overviews and AI-engine citations (GEO), brand mentions, local listings and reviews. Use for organic search, SEO audits, competitor research or "does ChatGPT or Google AI mention us" questions. Covers how to reuse earlier results instead of running the same check again.
- **setup** (skills/setup/SKILL.md): First-run setup for Opus Growth. Checks which ad and analytics accounts are connected, gives a one-tap link for the first account, then shows a first real result from the user's own account. Use right after the user installs or connects Opus Growth, or when they ask how to get started.
- **snapchat-ads** (skills/snapchat-ads/SKILL.md; operations: skills/snapchat-ads/references/operations.md): Snapchat Ads with Opus Growth - ad accounts, campaigns, ad squads and ads with delivery and review status, performance reports with breakdowns and attribution windows, creatives and media, audiences and customer lists, the Snap Pixel, targeting lookup, reach and bid estimates, and creating, pausing, editing and budgeting campaigns, ad squads and ads. Use for any Snapchat Ads question or change.
- **tag-manager** (skills/tag-manager/SKILL.md; operations: skills/tag-manager/references/operations.md): Google Tag Manager with Opus Growth - accounts, containers, workspaces, tags, triggers, variables, built-in variables, previewing pending changes, publishing, version history, rollback and user permissions. Use when installing or fixing tracking tags (Google Ads, GA4, Meta, TikTok, LinkedIn and others) through Tag Manager. Covers working in a workspace, publishing only on approval and rolling back safely.
- **tiktok-ads** (skills/tiktok-ads/SKILL.md; operations: skills/tiktok-ads/references/operations.md): TikTok Ads with Opus Growth - campaigns, ad groups, ads, Spark ads from existing posts, video and image uploads, identities, pixels and events, lead forms, direct message and WhatsApp ads, Smart+, audiences, search negatives and reporting. Use for any TikTok Ads Manager question or change. Covers the objectives TikTok retires on 1 January 2027, identity and cover-image requirements, and fields TikTok silently ignores.
- **whatsapp-business** (skills/whatsapp-business/SKILL.md; operations: skills/whatsapp-business/references/operations.md): WhatsApp Business with Opus Growth - connected numbers with quality and messaging limits, customer chats and the 24-hour reply window, reading messages and opening photos, replying with text, media, location, reactions or buttons, sending approved templates, creating, editing and deleting message templates, the business profile, and messaging, cost and template analytics. Use for any WhatsApp question or message.
- **wordpress** (skills/wordpress/SKILL.md; operations: skills/wordpress/references/operations.md): WordPress sites with Opus Growth (Opus Growth Connector plugin) - posts and pages, Elementor and other page builders, menus, media, SEO plugin fields, translations, plugins, theme files, tracking codes, caching and speed, backups, Contact Form 7 and WooCommerce. Use for any change or question about a connected WordPress site. Covers backing up first, drafts by default, cache purging after edits and the changes that can break a live site.
- **youtube** (skills/youtube/SKILL.md; operations: skills/youtube/references/operations.md): YouTube with Opus Growth - the connected YouTube channels, channel performance for the last N days (views, watch time, average view duration and percentage, subscribers gained and lost, likes, comments, shares), the most-watched videos and the traffic sources viewers use to find the videos. It reads only and changes nothing on the channel. Use for any question about the user's own YouTube channel or video performance.
