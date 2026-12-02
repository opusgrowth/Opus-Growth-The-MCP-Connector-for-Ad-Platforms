# Reports: every operation

Generated from the tools' own descriptions. "Tool" is the platform tool that runs the operation on grouped connections (operation=<name>, params=<arguments>); on connections that list every operation as its own tool, call the operation name directly.

## Read (changes nothing)

| Operation | Tool | Use it when |
|---|---|---|
| `google_ads_client_report_data` | reports_read | Wants the raw numbers of one Google Ads account to build their own client report. |
| `google_ads_portfolio_report` | reports_read | An agency user wants one report across all connected or selected Google Ads accounts. |
| `marketing_insights` | reports_read | Wants prioritized cross-channel opportunities from connected Google sources: Search Console quick wins, Google Ads keywords that spend without converting, Analytics pages that do not convert and unanswered reviews. |
| `marketing_overview` | reports_read | Wants one funnel overview across connected Google sources: Google Ads spend and conversions, Search Console, Google Analytics 4 and Business Profile. |

## Reports that save a result or start a report job (change nothing in the account; run them when the user asks for the report)

| Operation | Tool | Use it when |
|---|---|---|
| `looker_studio_report` | reports_create | Wants a live, editable Looker Studio (Data Studio) dashboard of their marketing data in their own Google account. |
| `marketing_report_pdf` | reports_create | Wants a finished, designed marketing report (monthly, weekly, client or period) across connected platforms, delivered as a PDF download link. |

## Change, pause or delete: preview first (confirm=false), apply after the user approves (confirm=true)

| Operation | Tool | Use it when |
|---|---|---|
| `looker_studio_settings` | reports_edit | Wants to read or change the branding and connection settings of their Looker Studio report. |

## Change, pause or delete: may apply at once, without a preview (describe the exact change and get the user's approval first; if a preview comes back, call again with confirm=true)

| Operation | Tool | Use it when |
|---|---|---|
| `google_ads_shareable_report_link` | reports_edit | Wants a shareable white-label web page that shows one Google Ads account's performance. |
