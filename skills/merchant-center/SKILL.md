---
name: merchant-center
description: Google Merchant Center with Opus Growth - accounts, products and their status, item issues and account issues, data sources, product performance on free listings and Shopping ads, adding and editing products in an API data source, and the Google Ads link. Use for any Merchant Center or Google Shopping product question or change.
---

# Google Merchant Center

Follow the `opus-growth` skill for approvals. Every Merchant Center operation that changes
something has `confirm`: it previews first (confirm=false) and applies only after the user
approves it (confirm=true). Read before you write.

## Find the account

`merchant_center_accounts` lists the accounts this connection can use. When the connection
reaches more than one account and the user did not pick one, pass `account` on every call. Not connected yet: `connect_merchant_center` returns a one-time
authorization link.

## Products and their status

- `merchant_center_products` lists products with their overall status and item issues
  (disapproval and limitation reasons); filter by `status`, page with `page_token`.
- `merchant_center_product` returns one product: its main attributes, destination status per
  country, every item issue with Google's explanation and documentation link, its data source and
  whether it can be edited here.
- `merchant_center_account_issues` lists account-level issues (for example website verification,
  policy or shipping problems). Read it before saying that every product is disapproved for a
  product-level reason.
- A status can lag behind a recent data source update; say so instead of calling a fresh change
  a failure. Google processes a product update in up to about 15 minutes, a new product's review
  takes 3-5 business days, and a product not updated for 30 days shows "Needs Update"
  (https://support.google.com/merchants/answer/12488713).

## Performance

`merchant_center_performance` returns clicks, impressions, click-through rate, conversions and
conversion value per product on free listings and Shopping ads for the last N full days (default
30, up to 365, ending yesterday), most clicked first. Conversions and conversion value come only
from free listings, not from Shopping ads
(https://developers.google.com/merchant/api/reference/rest/reports_v1/accounts.reports); ad
conversions are in Google Ads (`google-ads` skill).

## Add and edit products

- `merchant_center_data_sources` shows each data source and its input type (API, FILE, UI,
  AUTOFEED). Products can be added and edited here only in an API data source.
- `merchant_center_create_data_source` creates a primary API data source (display name, content
  language and feed label required). It does not check for an existing one: read
  `merchant_center_data_sources` first.
- `merchant_center_create_product` adds a product to a primary API data source (offer id, title,
  link, image link, price and currency required; pass `data_source` when there are several API
  sources). It cannot set a sale price or custom labels; `merchant_center_update_product` can.
- `merchant_center_update_product` changes title, description, link, image, price or sale price,
  availability, condition, brand, GTIN, MPN, category and custom labels of a product in an API
  data source.
- A product that comes from a file, the Merchant Center interface or an autofeed is changed at its
  source; tell the user where.

## Google Ads link

`merchant_center_google_ads_links` lists linked and proposed Google Ads accounts with each link's
approval state. `merchant_center_link_google_ads` sends a link request, which the Google Ads
account still has to accept. Google Ads Shopping campaigns, and Performance Max
campaigns with a product feed, need a linked account (`google-ads` skill).

## Every operation

The complete list of this area's operations, what each is for and the tool that runs it: `references/operations.md`.
