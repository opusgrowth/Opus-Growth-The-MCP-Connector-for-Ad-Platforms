# Account, connections and support: every operation

Generated from the tools' own descriptions. "Tool" is the platform tool that runs the operation on grouped connections (operation=<name>, params=<arguments>); on connections that list every operation as its own tool, call the operation name directly.

## Read (changes nothing)

| Operation | Tool | Use it when |
|---|---|---|
| `fetch` | own tool | You need the details (name, id, platform, currency and status where reported) of an account returned by search. |
| `get_connection_status` | own tool | You need to know which advertising, analytics and website services the user has connected, or the user wants to see which platforms they can connect. |
| `google_ads_instant_audit` | opus_growth_read | Wants a fast first audit of a Google Ads account: spend on search terms without recorded conversions, impression share lost to rank and conversion tracking problems. |
| `list_google_ads_accounts` | opus_growth_read | Wants their connected Google Ads accounts. |
| `opus_growth_action_history` | opus_growth_read | Asks when or by whom something was changed through Opus Growth, or what Opus Growth changed in an account, including changes the ad platform's own change history does not show. |
| `opus_growth_issue_status` | google_ads_read | Asks whether a problem they reported to Opus Growth support has been resolved. |
| `opus_growth_plan_status` | opus_growth_read | Asks about their Opus Growth plan, usage or trial dates. |
| `search` | own tool | Wants to find one of their connected ad accounts by name or id. |

## Change, pause or delete: preview first (confirm=false), apply after the user approves (confirm=true)

| Operation | Tool | Use it when |
|---|---|---|
| `select_ad_account` | google_ads_edit | Asks to authorize another ad account of an already connected Google Ads, Meta, LinkedIn, TikTok, Microsoft, Apple Ads, Snapchat, Reddit or Pinterest Ads login, typically after a tool returned account_not_authorized. |
| `select_google_resource` | google_ads_edit | Wants to switch which Business Profile location, Search Console property, Google Analytics property, YouTube channel or Tag Manager container Opus Growth works on. |

## Change, pause or delete: may apply at once, without a preview (describe the exact change and get the user's approval first; if a preview comes back, call again with confirm=true)

| Operation | Tool | Use it when |
|---|---|---|
| `opus_growth_report_issue` | own tool | A tool failed unexpectedly or behaved wrongly and the user wants Opus Growth support to fix it. |
