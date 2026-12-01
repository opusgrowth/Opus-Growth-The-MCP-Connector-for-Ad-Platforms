# Changelog

Product milestones for Opus Growth, the MCP connector for ad platforms.

## 2026-12
- **Claude connector directory:** Opus Growth is listed in Claude's connector directory
  (https://claude.ai/directory/connectors/opus-growth). The README now adds it to Claude from there; Grok and other MCP apps still use
  `https://mcp.opus-growth.com/mcp`.
- **Plugin 1.5.4:** Quickstart and setup steps updated for the directory listing.

## 2026-11
- **Plans:** the free trial is now 7 days with unlimited usage, once per person and per ad account.
  Pro ($49/month), Agency ($99/month) and All-in-One ($149/month) have unlimited usage; credits
  remain only for SEO/GEO data. There is no Enterprise plan.
- **Plugin 1.5.3:** plan details in the README, the skill and the issue template brought up to date.
  Removed the root `plugin.json` (agent-plugins format); Claude reads `.claude-plugin/plugin.json`.
- **Plugin 1.5.2:** removed an unused GitHub Actions workflow. The plugin ships no scripts, hooks
  or install steps; it connects to the remote server only.
- **Claude plugin:** this repository can be installed as a Claude plugin. Its connector uses
  `https://mcp.opus-growth.com/mcp/claude`, the same server as the Opus Growth listing in Claude's directory.

## 2026-10
- **Plans:** Free ($0, 75 credits that never expire), Pro ($49/month), Agency ($99/month) and
  All-in-One ($149/month). Agency now includes 1,000 SEO/GEO credits every month. All-in-One adds
  an AI Server with 30 GB, 15,000 SEO/GEO credits every month and one WordPress site.
- **Enterprise** is now priced on request: contact us for seats, roles and central billing.
- **Cursor plugin:** this repository can be installed as a Cursor plugin (connector plus skill).

## 2026-08
- **Meta Ads (Facebook & Instagram)** cleared App Review and is live on every plan at no extra
  cost. Campaigns, ad sets and ads, carousel and video creatives, website and lookalike
  audiences, interest search, reach estimates, pixels and conversion events, Instagram post ads
  and insights. Creating a new lead form still needs a Meta permission we have not requested;
  attaching an existing form to an ad works.
- **Google Business Profile** is live. Manage locations, business information, hours,
  categories, photos and updates from chat.
- **LinkedIn Ads** and **TikTok Ads** cleared platform review and are live.
- **Enterprise plan** added alongside Pro and Agency.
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
