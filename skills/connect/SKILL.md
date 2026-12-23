---
name: connect
description: Connect Opus Growth to an AI app (ChatGPT, Claude, Grok, Cursor, Claude Code, Gemini CLI and other MCP clients) and connect the first ad or analytics account. Use when Opus Growth tools are not available yet, when the user asks how to install or set up Opus Growth, or when a tool says a platform is not connected.
---

# Connecting Opus Growth

Opus Growth is a remote MCP server: `https://mcp.opus-growth.com/mcp`. The user signs in with
Google or email the first time; there is nothing to install on the computer.

## Is it connected?

If tools such as `get_connection_status`, `get_report` or `account_snapshot` are available, Opus
Growth is connected: call `get_connection_status` and continue with the `opus-growth` skill.
If not, give the one step for the user's app and wait:

| App | Step |
|---|---|
| ChatGPT | Install the Opus Growth app from the ChatGPT plugin directory and tap Connect |
| Claude, Opus Growth added as a plugin | Customize > Plugins > Opus Growth > Connectors tab, connect Opus Growth and sign in |
| Claude, no plugin (web, desktop) | Open the Opus Growth page in Claude's connector directory, https://claude.ai/directory/connectors/opus-growth, add Opus Growth and sign in. On Team and Enterprise an Owner adds it first in Organization settings > Connectors. If the directory is not available, Customize > Connectors > Add custom connector and paste `https://mcp.opus-growth.com/mcp` |
| Claude, added but signed out | Customize > Connectors > Opus Growth > Connect (or Reconnect) |
| Grok | grok.com/connectors > New Connector > Custom, paste `https://mcp.opus-growth.com/mcp`, then sign in. On Grok Business and Enterprise an admin adds it first in console.x.ai |
| Claude Code | Install the Opus Growth plugin, or add an HTTP MCP server with the URL `https://mcp.opus-growth.com/mcp` as Claude Code's MCP documentation describes, then sign in |
| Cursor | Settings > MCP > Add new MCP server, type HTTP, paste the URL above |
| Gemini CLI | Add an HTTP MCP server with the URL above as Gemini CLI's MCP documentation describes |
| Any other MCP client | Add an HTTP (streamable) MCP server with the URL above |

Give only the step for the app the user is using. Do not paste the whole table.

## Connecting ad and data accounts

Once Opus Growth is connected, call `get_connection_status`: its `connect_links` holds a one-tap
link for every service that is not connected yet. Ask which platform the user advertises on and
give that platform's link, written out as a plain URL, with one sentence ("open it and choose the
right account"), then wait. A platform's account listing operation (for example
`list_google_ads_accounts`, `list_meta_ad_accounts`) also returns its link when it is not connected.
The person picks which ad accounts the AI may use; an account they did not pick returns
`account_not_authorized` and can be added with `select_ad_account`.

ChatGPT Ads connects with an API key from OpenAI Ads Manager, which the user enters in the Opus
Growth panel (Connections). Apple Ads,
Snapchat Ads, Reddit Ads and Pinterest Ads connect with `connect_apple_ads`, `connect_snapchat_ads`,
`connect_reddit_ads` and `connect_pinterest_ads`. Google Analytics, Search Console, Tag Manager, Business Profile, YouTube and
Merchant Center connect with `connect_ga4`, `connect_search_console`, `connect_tag_manager`,
`connect_business_profile`, `connect_youtube` and `connect_merchant_center`. WordPress sites connect through the Opus Growth Connector plugin from the
Opus Growth panel. WhatsApp Business connects separately from Meta Ads with `connect_whatsapp`: the link opens
Meta's WhatsApp signup window, where the person picks their business and a number (a new one, or the number they
use in the WhatsApp Business app), then chooses which numbers the AI may use.

After the first account is connected, continue with the `setup` skill for a first result.
