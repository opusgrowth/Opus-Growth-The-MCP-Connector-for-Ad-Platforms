# Changelog

Product milestones for Opus Growth, the MCP connector for ad platforms.

## 2026-12
- **Pinterest Ads:** connect Pinterest ad accounts to read reports, search trends and keyword volumes, create campaigns
  and ads from Pins the account already has, and change budgets, bids and targeting.
- **Plugin 2.0.21:** adds the Pinterest Ads skill, and updates the operation lists of the other skills.
- **Claude plugin 2.0.20:** the plugin connects to `https://mcp.opus-growth.com/mcp/claude` again, the same server
  as the Opus Growth connector in Claude's directory. That connection no longer offers the steps that take a
  password, code or key for another service (contact-form mailbox setup, Business Profile verification codes and the
  ChatGPT Ads API key, which is entered in the Opus Growth panel).
- **Claude plugin 2.0.19:** the plugin is listed in Claude's plugin directory as **OG Ads Manager**; the
  connector, its install name (`opus-growth`) and the company name Opus Growth are unchanged.
- **Claude plugin 2.0.18:** the plugin connects to `https://mcp.opus-growth.com/mcp/claude-code`, the directory
  connector's server without the steps that take a password, code or key for another service (website contact-form
  mailbox setup, Business Profile verification codes and the ChatGPT Ads API key, which is entered in the Opus Growth
  panel). No tool of the plugin's connection asks for a third-party password, code or key.
- **Claude connector directory:** Opus Growth is listed in Claude's connector directory
  (https://claude.ai/directory/connectors/opus-growth). The README adds it to Claude from there; Grok and other MCP apps
  use `https://mcp.opus-growth.com/mcp`.
- **Plugin 2.0.11:** the security wording names exactly which actions return a preview (campaign, budget, bid and
  targeting changes) and which run without one (media uploads, report links, website, WordPress and Search Console
  actions); budget caps and the audit log are described as they work.
- **Plugin 2.0.10:** one skill per platform and task (setup, connect, reporting, optimisation, launch and each ad
  platform) instead of a single skill. Safety wording matches what the tools do: ad-account changes are previewed and
  applied only after approval; website, WordPress and Search Console actions run when you approve them in your AI app.
  Setup steps point to each app's own instructions instead of showing install commands.

## 2026-11
- **Apple Ads**, **Snapchat Ads** and **Reddit Ads** are live for everyone (November 21), with
  ChatGPT, Claude, Grok and other AI apps.
- **Google Merchant Center** is live for everyone (November 16) after Google approved the
  Merchant Center access scope.
- **Plans:** the free plan is now a **7-day free trial** with unlimited usage, every feature and one
  ad account per platform, no card. It can be used once per person and per ad account; when it ends,
  tools and the panel are locked until you choose a plan and nothing is charged automatically.
  **Pro** and **Agency** now have unlimited usage; SEO/GEO credits stay for SEO research. Prices are unchanged.
- **Claude plugin:** this repository can be installed as a Claude plugin. Its connector uses
  `https://mcp.opus-growth.com/mcp/claude`, the same server as the Opus Growth listing in Claude's directory.

## 2026-10
- **Plans:** Free ($0, 75 credits that never expire), Pro ($49/month), Agency ($99/month) and
  All-in-One ($149/month). Agency now includes 1,000 SEO/GEO credits every month. All-in-One adds
  an AI Server with 30 GB, 15,000 SEO/GEO credits every month and one WordPress site.
- **Cursor plugin:** this repository can be installed as a Cursor plugin (connector plus skill).

## 2026-09
- **Meta lead forms:** creating a new lead form is available (September 6), after Meta approved
  the `pages_manage_ads` permission.

## 2026-08
- **Meta Ads (Facebook & Instagram)** cleared App Review and is live on every plan at no extra
  cost. Campaigns, ad sets and ads, carousel and video creatives, website and lookalike
  audiences, interest search, reach estimates, pixels and conversion events, Instagram post ads
  and insights. Creating a new lead form still needs a Meta permission we have not requested;
  attaching an existing form to an ad works.
- **Google Business Profile** is live. Manage locations, business information, hours,
  categories, photos and updates from chat.
- **LinkedIn Ads** and **TikTok Ads** cleared platform review and are live.
- Free trial changed to **75 credits that never expire**, replacing the time limited trial.
- Billing moved to Paddle as merchant of record.

## 2026-07
- **TikTok Ads** integration completed, entered platform review.
- Panel: first-touch attribution & channel grouping for smarter growth analytics.
- Email preferences: one-reply unsubscribe honored end-to-end (KVKK/opt-out).

## 2026-06
- **Meta (Facebook/Instagram) Ads** and **LinkedIn Ads** integrations completed, entered
  final platform review.
- Multi-account management for agencies (Business Center / MCC).
- In-panel Ads Library.

## 2026-05
- **Google Ads** fully live: reports, audits, search-term waste analysis,
  campaign creation (Search, Performance Max, Demand Gen, App), bidding & conversions.
- Preview + confirm safety model and per-change budget guardrails.
- Hosted MCP connector: one URL, no terminal, no developer token.
