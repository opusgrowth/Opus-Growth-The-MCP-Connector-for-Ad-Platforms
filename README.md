<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/opus-logo-light.png">
  <img alt="Opus Growth. MCP connector to manage Google Ads with ChatGPT, Claude, Grok and other AI apps" src="assets/opus-logo.png" width="300">
</picture>

<h1>Hosted Google Ads MCP server for ChatGPT, Claude, Grok and other AI apps</h1>

<p><b>Hosted Google Ads MCP server. ChatGPT, Claude, Grok and other AI apps read a live account and change campaigns only after you approve a preview. No developer token.</b><br/>
The same connection also runs Meta, Microsoft, TikTok, LinkedIn, ChatGPT, Apple, Snapchat and Reddit Ads.<br/>
<sub>Install the ChatGPT plugin or paste one URL. No terminal, no developer token.</sub></p>

<p>
<a href="https://opus-growth.com"><img src="https://img.shields.io/badge/opus--growth.com-D97757?style=for-the-badge&logoColor=white" alt="Website"></a>
<img src="https://img.shields.io/badge/protocol-MCP-141413?style=for-the-badge" alt="Model Context Protocol">
<img src="https://img.shields.io/badge/ad%20platforms-Live-2e7d54?style=for-the-badge" alt="Ad platforms live">
<img src="https://img.shields.io/badge/works%20with-ChatGPT%2C%20Claude%2C%20Grok%20%26%20other%20AI%20apps-141413?style=for-the-badge" alt="Works with ChatGPT, Claude, Grok and other AI apps">
</p>

<a href="https://opus-growth.com"><b>opus-growth.com&nbsp;→</b></a>&nbsp;&nbsp;·&nbsp;&nbsp;7-day free trial, unlimited usage, no card

<sub><a href="#what-is-opus-growth">What</a> · <a href="#quickstart">Quickstart</a> · <a href="#how-do-i-connect-google-ads-to-chatgpt-claude-grok-or-other-ai-apps">How it works</a> · <a href="#which-ad-platforms-does-opus-growth-support">Platforms</a> · <a href="#pricing">Pricing</a> · <a href="#is-it-safe-to-connect-my-ad-account">Security</a> · <a href="#faq">FAQ</a></sub>

<br/><br/>

<img src="assets/screens/opus-growth-mcp-chatgpt-google-ads.png" alt="Managing Google Ads from an AI chat with Opus Growth, spend, ROAS and negative-keyword suggestions with preview and confirm" width="840">

</div>

---

## What is Opus Growth?

**Opus Growth is a hosted [Google Ads MCP](https://opus-growth.com/google-ads-mcp/) server.** Google's official server runs on your own machine, and its write support covers only assets, video uploads and labels. Opus Growth runs on our side, needs no developer token, and previews campaign, budget, bid and targeting changes before they apply. The same [MCP](https://modelcontextprotocol.io) connection also manages Meta Ads, Microsoft Advertising, TikTok Ads, LinkedIn Ads, ChatGPT Ads, Apple Ads, Snapchat Ads and Reddit Ads, plus Search Console, GA4, Tag Manager, Business Profile, Merchant Center, YouTube and WordPress, from ChatGPT, Claude, Grok and other AI apps. Connect once, then manage everything in plain language:

> *“How much did I spend in the last 30 days, and which campaign is profitable?”*
> *“Find the search terms burning budget and add them as negatives.”*
> *“Increase the budget of my best-converting campaign by 20%.”*

> **In one line:** a hosted Google Ads MCP server for ChatGPT, Claude, Grok and other AI apps. It reads the live account and changes campaigns only after a preview you approve. No developer token. Meta, Microsoft, TikTok, LinkedIn, ChatGPT, Apple, Snapchat and Reddit Ads use the same connection.

The AI reads your reports, finds waste, and even builds campaigns, but **campaign, budget, bid and targeting changes are shown as a preview and apply only when confirmed.** Some actions run without a preview step: media uploads to ad accounts, report links, website, WordPress and Search Console actions, and deleting stored SEO rank history. In Claude, through the Claude plugin or the Claude directory connector, these actions also show a preview first and apply only after you confirm.

## Manage Google Ads with AI, see it in action

<div align="center">
<img src="assets/screens/opus-growth-google-ads-dashboard.png" alt="Opus Growth panel showing Google Ads performance, spend, conversions, ROAS and automatic wasted-spend detection" width="840">
<br/><sub><i>Illustrative screen · sample data.</i></sub>
</div>

## Quickstart

**In ChatGPT:** open the published Opus Growth plugin at [opus-growth.com/chatgpt](https://opus-growth.com/chatgpt), install it, approve the Opus Growth sign-in, then start a chat with @Opus Growth.

**In Claude:** open Opus Growth in Claude's connector directory at [claude.ai/directory/connectors/opus-growth](https://claude.ai/directory/connectors/opus-growth), add it and sign in with your Opus Growth account.

**In Grok:** add `https://mcp.opus-growth.com/mcp` as a custom connector (*grok.com/connectors → New Connector → Custom*), then sign in with Google.

**As a Claude plugin:** this repository is also a Claude plugin (`.claude-plugin/plugin.json`), listed in Claude's plugin directory as **OG Ads Manager**. It contains the skills in `skills/` (one per platform and task) and one remote MCP server, `https://mcp.opus-growth.com/mcp/claude` (`.mcp.json`), the same server as the Opus Growth connector in Claude's directory. That connection does not offer the three steps that need a password, code or key for another service (the website contact-form mailbox setup, Business Profile verification codes and the ChatGPT Ads API key, which is entered in the Opus Growth panel). The plugin runs no local code, hooks or scripts. Requests go only to that server, after the user signs in to Opus Growth with OAuth, and the server calls the official APIs of the ad and analytics accounts the user connects.

**As a Cursor plugin:** this repository is a Cursor plugin (`.cursor-plugin/plugin.json`). It adds the connector and a skill that explains how to read reports and apply changes safely.

### Install in your editor or CLI

Opus Growth is a remote MCP server (Streamable HTTP, OAuth sign-in). Nothing is installed or run on your computer: each client only stores the server URL and opens a browser window for the Opus Growth sign-in on first use.

**Cursor:** [Add to Cursor](https://cursor.com/en/install-mcp?name=opus-growth&config=eyJ1cmwiOiJodHRwczovL21jcC5vcHVzLWdyb3d0aC5jb20vbWNwIn0%3D), or add this to `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "opus-growth": {
      "url": "https://mcp.opus-growth.com/mcp"
    }
  }
}
```

**VS Code:** [Add to VS Code](https://vscode.dev/redirect/mcp/install?name=opus-growth&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.opus-growth.com%2Fmcp%22%7D), or add this to `.vscode/mcp.json` (workspace) or your user `mcp.json` (Command Palette: *MCP: Open User Configuration*). VS Code names the key `servers`, not `mcpServers`:

```json
{
  "servers": {
    "opus-growth": {
      "type": "http",
      "url": "https://mcp.opus-growth.com/mcp"
    }
  }
}
```

**Claude Code:** add this to `.mcp.json` in your project, then sign in with `/mcp`. The `type` field is required for a remote server:

```json
{
  "mcpServers": {
    "opus-growth": {
      "type": "http",
      "url": "https://mcp.opus-growth.com/mcp"
    }
  }
}
```

**Codex:**

```bash
codex mcp add opus-growth --url https://mcp.opus-growth.com/mcp
codex mcp login opus-growth
```

**Gemini CLI:**

```bash
gemini mcp add --transport http opus-growth https://mcp.opus-growth.com/mcp
```

**n8n and other MCP apps:** add a new remote MCP server, choose Streamable HTTP as the transport, enter `https://mcp.opus-growth.com/mcp` and sign in with your Opus Growth account when the app opens the browser. If you run n8n on your own domain, add its address in the Opus Growth panel first (AI apps > Self-hosted n8n); n8n Cloud needs no extra step.

Your connector URL is **`https://mcp.opus-growth.com/mcp`**, setup takes a few minutes.

<div align="center">
<img src="assets/screens/opus-growth-connect-3-steps.png" alt="Connect Google Ads to Claude, Grok or another MCP app in three steps, copy your connector URL, paste it, sign in with Google" width="840">
</div>

## How do I connect Google Ads to ChatGPT, Claude, Grok or other AI apps?

1. **ChatGPT:** open the published Opus Growth plugin at [opus-growth.com/chatgpt](https://opus-growth.com/chatgpt) and install it
2. **Claude:** open Opus Growth in Claude's connector directory at [claude.ai/directory/connectors/opus-growth](https://claude.ai/directory/connectors/opus-growth) and add it
3. **Grok and other MCP apps:** add `https://mcp.opus-growth.com/mcp` as a custom connector (Grok: *grok.com/connectors*)
4. **Sign in** with Google (official OAuth), done

No code. No Google Cloud project. No developer token.

## Which ad platforms does Opus Growth support?

<!-- AUTO-PLATFORMS:start. ELLE DÜZENLEME. scripts/gen-showcase.py platform-status.json'dan üretir. -->
| Platform | Status |
| :-- | :-- |
| **[Google Ads](https://opus-growth.com/google-ads-mcp/)** | ✅ Live |
| **[Meta Ads](https://opus-growth.com/meta-ads-mcp/)** (Facebook / Instagram) | ✅ Live |
| **[Microsoft Advertising](https://opus-growth.com/microsoft-ads-mcp/)** (Bing) | ✅ Live |
| **[TikTok Ads](https://opus-growth.com/tiktok-ads-mcp/)** | ✅ Live |
| **[LinkedIn Ads](https://opus-growth.com/linkedin-ads-mcp/)** | ✅ Live |
| **[ChatGPT Ads](https://opus-growth.com/chatgpt-ads-mcp/)** | ✅ Live |
| **[Apple Ads](https://opus-growth.com/apple-ads-mcp/)** | ✅ Live |
| **[Snapchat Ads](https://opus-growth.com/snapchat-ads-mcp/)** | ✅ Live |
| **[Reddit Ads](https://opus-growth.com/reddit-ads-mcp/)** | ✅ Live |
| **[Pinterest Ads](https://opus-growth.com/pinterest-ads-mcp/)** | ✅ Live |

Connected Google data sources (live): **Search Console** · **Analytics (GA4)** · **Tag Manager** · **YouTube** · **Business Profile** · **Merchant Center**.
<!-- AUTO-PLATFORMS:end -->

## Tools

Opus Growth exposes MCP tools across:

- Google Ads
- Meta Ads (Facebook / Instagram)
- Microsoft Advertising (Bing)
- TikTok Ads
- LinkedIn Ads
- ChatGPT Ads
- Apple Ads
- Snapchat Ads
- Reddit Ads
- Google Analytics (GA4)
- Google Search Console
- Google Tag Manager
- Google Business Profile
- Google Merchant Center
- YouTube
- WordPress
- AI Server websites

Campaign, budget, bid and targeting changes are previewed and apply only when confirmed. Some actions run without a preview step: media uploads to ad accounts, report links, website, WordPress and Search Console actions, and deleting stored SEO rank history. In Claude, through the Claude plugin or the Claude directory connector, these actions also show a preview first and apply only after you confirm.

**[→ Full tool catalog](TOOLS.md)**

### What can Opus Growth do with Google Ads?

- **Reporting**, spend, ROAS, conversions and cost-per-conversion across accounts
- **Account audits**, automated health checks that flag issues
- **Search-term waste analysis**, find zero-conversion terms and add them as negatives
- **Campaign creation**. Search, Performance Max, Demand Gen and App campaigns
- **Bidding &amp; conversions**, manage strategies and conversion actions
- **Keyword research**, keyword planner and keyword reports
- **Budget reallocation**, shift budget to your best-converting campaigns

<!-- AUTO-SUMMARY:start -->
Google Ads, Meta Ads, Microsoft Advertising, TikTok Ads, LinkedIn Ads, ChatGPT Ads, Apple Ads, Snapchat Ads, Reddit Ads and Pinterest Ads, plus the Google data sources: every connected surface in one connector. Ad account changes are previewed and need your approval.
<!-- AUTO-SUMMARY:end -->

## Beyond ads, websites and SEO, in the same chat

Opus Growth isn't only for ads. The same connector also handles the work around your campaigns, so the whole loop stays in one conversation:

- **Builds and hosts your website.** Describe what you want and the AI builds an SEO-ready site on your own domain, edits it and publishes it, on isolated per-customer hosting. *(AI Server: included in All-in-One with 30 GB of space, or added from the customer panel.)*
- **Gives your AI the SEO data it can't see on its own.** Keyword research (volume + difficulty), competitor keyword gaps, backlink profiles, live SERP analysis, ranked keywords, keyword trends, site-technology lookups, and brand-citation tracking across AI answer engines (Google AI, ChatGPT). *(SEO/GEO credits: 1,000 a month on Agency, 15,000 a month on All-in-One, extra packs from the customer panel.)*
- **Measures real performance.** Core Web Vitals and PageSpeed for any page, free.

Because it's one connector, you can research the keywords, build the landing page, check its Core Web Vitals and launch the Google Ads campaign that points to it, all in the same chat, without switching tools.

## Pricing

| Plan | Price | For | What you get |
| :-- | :-- | :-- | :-- |
| **Free trial** | **$0 for 7 days** | Anyone who wants to try first | Unlimited usage for 7 days · one ad account per platform · every ad tool, live changes included · preview and approval on campaign, budget, bid and targeting changes · email support |
| **Pro** | **$49 / month** | One business running its own ads | Unlimited usage · one ad account per platform · Data Studio (Looker Studio) reports under your own brand · priority support from a person |
| **Agency** | **$99 / month** | Agencies and freelancers managing several clients | Unlimited usage · every client account through your manager account (MCC) · 1,000 SEO/GEO credits every month · priority support |
| **All-in-One** | **$149 / month** | Running ads, websites and SEO/GEO on one subscription | Everything in Agency · an AI Server with 30 GB for your websites · 15,000 SEO/GEO credits every month · one WordPress site managed from the chat |

About the trial and usage: the free trial lasts 7 days and can be used once per person and per ad account. When it ends, tools and the panel are locked until you choose a plan; nothing is charged automatically. Usage is unlimited on the trial, Pro, Agency and All-in-One. 1,000 SEO/GEO credits are about 25 keyword research runs or 5 full SEO/GEO analyses; 15,000 are about 375 keyword research runs. Unused SEO/GEO credits do not carry over to the next month.

> Yearly billing: Pro $490, Agency $990, All-in-One $1,490 (two months free). Billed in USD via Paddle (merchant of record), cancel in one click. Start free at [opus-growth.com](https://opus-growth.com/pricing/), no credit card for the trial.

## Why teams manage PPC with ChatGPT, Claude, Grok &amp; other AI apps

| Managing ads the old way | With Opus Growth |
| :-- | :-- |
| Log into the Google Ads UI + Editor + spreadsheets | Ask one question in your AI chat |
| Export to spreadsheets for reports | Instant, formatted reports |
| Hunt for wasted spend by hand | Waste flagged automatically |
| Risky bulk edits | Preview + confirmation on campaign, budget, bid and targeting changes |
| A terminal, a developer token, your own Google Cloud project | One URL, one login, a few minutes |

## How is this different from Google Ads Editor or an agency?

- **vs. the Google Ads UI / Editor**. No dashboards to learn. You ask in plain language and get an answer or an action; the AI writes the query, you approve the change.
- **vs. building your own API integration**. No Google Cloud project, no developer token, no OAuth code. Opus Growth is a hosted connector, paste one URL.
- **vs. a marketing agency or freelancer**. Instant answers 24/7 from $49/month, and you keep full control: campaign, budget, bid and targeting changes are previewed and apply only when confirmed.

### Built for agencies

Manage multiple client accounts (Google MCC and Meta ad accounts) from one AI chat. The **Agency plan ($99/mo)** adds multi-account switching; usage is unlimited on Pro and Agency.

## Is it safe to connect my ad account?

- 🔒 **Preview + confirmation** for campaign, budget, bid and targeting changes; media uploads, report links and website, WordPress and Search Console actions run without a preview step (in Claude, through the plugin or the directory connector, they also show a preview first)
- 🔒 **In Claude** (the Claude plugin and the Claude directory connector), every change to an ad account, a website or public content shows a preview first and applies only after you confirm
- 📉 **Budget guardrails**: increases on existing budgets are capped per change and within 24 hours
- 🧾 **Audit log** of ad account changes made through Opus Growth
- 🔑 **Official OAuth** where the platform offers it; the few keys and app passwords we receive are listed under [Credentials Opus Growth receives](#credentials-opus-growth-receives), stored encrypted, and you can revoke access anytime

See [`SECURITY.md`](SECURITY.md) for our full security posture and disclosure policy.

## Credentials Opus Growth receives

Opus Growth runs on our own servers (opus-growth.com, with the connector at mcp.opus-growth.com). Each credential below goes only to Opus Growth, is stored encrypted, and is used only with the service it belongs to:

- **Sign-in tokens** for Google (Google Ads, Analytics, Search Console, Tag Manager, Business Profile, Merchant Center, YouTube), Meta, Microsoft Advertising, TikTok, LinkedIn, Apple Ads, Snapchat and Reddit. You sign in on each platform's own page and the platform issues the token to Opus Growth, so we never see that password.
- **ChatGPT Ads API key.** OpenAI Ads has no sign-in for other apps, so you create a key in OpenAI Ads Manager > Settings > Ads API and enter it in the Opus Growth panel (Connections). We check it against your ad account before saving it and send it only to OpenAI's Ads API. You can replace or remove it at any time.
- **WordPress connector token.** The Opus Growth Connector plugin on your WordPress site provides it, and we use it only to reach that site.
- **Email app password for a website contact form** (AI Server). To send your site's form messages through your own Gmail or Yandex account, the relay needs that account's app password, not your normal password. You can type it on a secure Opus Growth page instead of in the chat. We use it only to send through that provider's mail server to the address you choose. ChatGPT, Claude's directory connector and the Claude plugin do not offer this setup: Opus Growth support does it. Business Profile verification codes are entered in Google Business Profile itself.

## Works with ChatGPT, Claude, Grok &amp; any MCP-compatible app

**ChatGPT** · **Claude** · **Grok** · Claude Code · Cursor · VS Code · Codex · Gemini CLI · n8n · and any other MCP-compatible app.

## Roadmap

- Deeper cross-platform budget optimization across every live ad network
- Scheduled reports &amp; alerts delivered to email/Slack

## Get started, connect your ad accounts in minutes

<div align="center">

### 👉 [opus-growth.com](https://opus-growth.com)

**7-day free trial with unlimited usage, no card required.**

</div>

## FAQ

### Do I need to code?
No. One URL and one login. No terminal and no developer token. ChatGPT Ads is the one ad platform that connects with an API key, which you create in OpenAI Ads Manager.

### How do I connect Google Ads to ChatGPT?
Open the published Opus Growth plugin at [opus-growth.com/chatgpt](https://opus-growth.com/chatgpt), install it, approve the Opus Growth sign-in, then start a chat with @Opus Growth and connect Google Ads with one Google sign-in. It takes a few minutes.

### Is it safe to connect my account?
Yes. Access is via official OAuth where the platform offers it (you sign in on the platform's own page, so we never see that password), the few keys and app passwords you give us are listed under [Credentials Opus Growth receives](#credentials-opus-growth-receives), all credentials are encrypted at rest, campaign, budget, bid and targeting changes are previewed and need confirmation, and you can revoke access anytime.

### Which AI assistants work?
ChatGPT (published plugin), Claude, Grok, Claude Code, Cursor, VS Code, Codex, Gemini CLI, n8n, and any other MCP-compatible app.

### How much does it cost?
Start with a 7-day free trial (unlimited usage, no card), then **Pro $49/month**, **Agency $99/month** for multi-client teams, or **All-in-One $149/month** with websites and SEO/GEO included. See [Pricing](#pricing).

### Does it support Turkish? / Türkçe destekliyor mu?
Yes, the interface and support are fully available in Turkish. Evet, arayüz ve destek tamamen Türkçe. [Details / Detaylar →](https://opus-growth.com)

---

<div align="center">
<sub>ℹ️ Opus Growth is a <b>hosted service</b>, this repository is the public project home (manifests, tool catalog, docs) and intentionally contains no source code.</sub>

<br/><br/>
<sub>
<a href="https://opus-growth.com/google-ads-mcp/">Google Ads MCP</a> ·
<a href="https://opus-growth.com/microsoft-ads-mcp/">Microsoft Ads MCP</a> ·
<a href="https://opus-growth.com/tiktok-ads-mcp/">TikTok Ads MCP</a> ·
<a href="https://opus-growth.com/linkedin-ads-mcp/">LinkedIn Ads MCP</a> ·
<a href="https://opus-growth.com/meta-ads-mcp/">Meta Ads MCP</a> ·
<a href="https://opus-growth.com/chatgpt-ads-mcp/">ChatGPT Ads MCP</a> ·
<a href="https://opus-growth.com/apple-ads-mcp/">Apple Ads MCP</a> ·
<a href="https://opus-growth.com/snapchat-ads-mcp/">Snapchat Ads MCP</a> ·
<a href="https://opus-growth.com/reddit-ads-mcp/">Reddit Ads MCP</a> ·
<a href="https://opus-growth.com/merchant-center-mcp/">Merchant Center MCP</a> ·
<a href="https://opus-growth.com/windsor-ai-alternative/">Windsor.ai alternative</a>
</sub>

<br/><br/>
Made with ☕ in Türkiye&nbsp;·&nbsp;<a href="https://opus-growth.com">opus-growth.com</a>&nbsp;·&nbsp;<a href="https://opus-growth.com/legal/privacy/">Privacy</a>&nbsp;·&nbsp;<a href="SECURITY.md">Security</a>&nbsp;·&nbsp;<a href="CHANGELOG.md">Changelog</a>
</div>
