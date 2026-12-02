# Merchant Center: every operation

Generated from the tools' own descriptions. "Tool" is the platform tool that runs the operation on grouped connections (operation=<name>, params=<arguments>); on connections that list every operation as its own tool, call the operation name directly.

## Read (changes nothing)

| Operation | Tool | Use it when |
|---|---|---|
| `merchant_center_account_issues` | merchant_center_read | Asks about Merchant Center account problems such as website verification, policy, shipping or a suspended account. |
| `merchant_center_accounts` | merchant_center_read | Wants the Google Merchant Center accounts their connection can use. |
| `merchant_center_data_sources` | merchant_center_read | Wants the product data sources (feeds) of a Merchant Center account. |
| `merchant_center_google_ads_links` | merchant_center_read | Wants the Google Ads accounts linked to their Merchant Center account and each link's state. |
| `merchant_center_performance` | merchant_center_read | Wants clicks, impressions and conversions per product from free listings and Shopping ads. |
| `merchant_center_product` | merchant_center_read | Wants one Merchant Center product's attributes, status per country and every issue with Google's explanation. |
| `merchant_center_products` | merchant_center_read | Wants their Merchant Center products with status, or asks which products are disapproved or limited on Google and why. |

## Add: preview first (confirm=false), apply after the user approves (confirm=true)

| Operation | Tool | Use it when |
|---|---|---|
| `merchant_center_create_data_source` | merchant_center_create | Wants a new API product data source in Merchant Center so products can be added and edited through Opus Growth. |
| `merchant_center_create_product` | merchant_center_create | Wants to add a new product to Merchant Center. |
| `merchant_center_link_google_ads` | merchant_center_create | Wants to link their Merchant Center account to a Google Ads account for Shopping or Performance Max campaigns. |

## Add or run: may apply at once, without a preview (describe it and get the user's approval first; if a preview comes back, call again with confirm=true)

| Operation | Tool | Use it when |
|---|---|---|
| `connect_merchant_center` | merchant_center_create | Wants to connect Google Merchant Center to see and manage their product listings. |

## Change, pause or delete: preview first (confirm=false), apply after the user approves (confirm=true)

| Operation | Tool | Use it when |
|---|---|---|
| `merchant_center_update_product` | own tool | Wants to change a Merchant Center product's title, description, price, availability, image or other attributes. |
