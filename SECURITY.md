# Security Policy

Security is core to Opus Growth. We manage advertising accounts on behalf of our
customers, so we hold ourselves to a high bar.

## How we protect your accounts

- **Official OAuth where the platform offers it.** You sign in on the platform's own page, so
  we never see that password. Where a platform has no OAuth sign-in, or a feature needs it, the
  credential you give us is stored encrypted and used only with its own service: the ChatGPT Ads
  API key (sent only to OpenAI's Ads API), the WordPress connector token, and for an AI Server
  website contact form the Gmail or Yandex app password (used only to send through that
  provider's mail server; Claude's directory connector and the Claude plugin do not offer that setup). The README lists them under
  "Credentials Opus Growth receives". You
  can revoke access at any time.
- **Encrypted at rest.** Access and refresh tokens, API keys, plugin tokens and app passwords are stored encrypted.
- **Preview + confirmation.** Campaign, budget, bid, targeting and other ad setting changes
  return a preview first and apply only when the tool is called again with confirmation.
  Some actions run without a preview step: media uploads to ad accounts, report links,
  website, WordPress and Search Console actions, and deleting stored SEO rank history.
  In Claude (the Claude plugin and the Claude directory connector), these actions also show a
  preview first and apply only after you confirm. Elsewhere, whether your AI app asks you before
  it runs a tool depends on that app and its settings.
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
