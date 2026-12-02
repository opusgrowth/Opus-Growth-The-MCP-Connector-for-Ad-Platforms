# Security Policy

Security is core to Opus Growth. We manage advertising accounts on behalf of our
customers, so we hold ourselves to a high bar.

## How we protect your accounts

- **Official OAuth where the platform offers it.** We never see or store your platform
  password. Where a platform has no OAuth sign-in, the credential you create is stored
  encrypted: API keys (ChatGPT Ads) and the WordPress plugin token. You can revoke access
  at any time.
- **Encrypted at rest.** Access & refresh tokens, API keys and plugin tokens are stored encrypted.
- **Preview + confirmation.** Campaign, budget, bid, targeting and other ad setting changes
  return a preview first and apply only when the tool is called again with confirmation.
  Some actions run without a preview step: media uploads to ad accounts, report links,
  website, WordPress and Search Console actions, and deleting stored SEO rank history.
  Whether your AI app asks you before it runs a tool depends on that app and its settings.
- **Budget guardrails.** Budget increases on existing campaigns and ad groups are capped per
  change and within 24 hours.
- **Audit log.** Changes made to ad accounts through Opus Growth are recorded.
- **HTTPS everywhere**, security headers including HSTS and a Content Security Policy
  with frame-ancestors.

## Reporting a vulnerability

If you believe you've found a security issue, please email
**security@opus-growth.com** (or support@opus-growth.com). Include steps to reproduce
and any relevant details. Please do **not** open a public issue for security reports.

We aim to acknowledge reports within **48 hours** and to keep you updated through
resolution. Responsible disclosure is appreciated and credited (with your permission).
