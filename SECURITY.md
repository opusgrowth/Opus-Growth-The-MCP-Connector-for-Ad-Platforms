# Security Policy

Security is core to Opus Growth. We manage advertising accounts on behalf of our
customers, so we hold ourselves to a high bar.

## How we protect your accounts

- **Official OAuth where the platform offers it.** We never see or store your platform
  password. Where a platform has no OAuth sign-in, the credential you create is stored
  encrypted: API keys (ChatGPT Ads) and the WordPress plugin token. You can revoke access
  at any time.
- **Encrypted at rest.** Access & refresh tokens, API keys and plugin tokens are stored encrypted.
- **Preview + approval.** Ad account changes are shown as a preview first and apply only
  after your approval. Some actions have no preview step and run when you approve them
  in your AI app: uploads, report links, website, WordPress and Search Console actions,
  and deleting stored SEO rank history. The AI cannot change an ad account on its own.
- **Budget guardrails.** Budget increases are capped per change.
- **Audit log.** Every ad account change is recorded.
- **HTTPS everywhere**, security headers including HSTS and a Content Security Policy
  with frame-ancestors.

## Reporting a vulnerability

If you believe you've found a security issue, please email
**security@opus-growth.com** (or support@opus-growth.com). Include steps to reproduce
and any relevant details. Please do **not** open a public issue for security reports.

We aim to acknowledge reports within **48 hours** and to keep you updated through
resolution. Responsible disclosure is appreciated and credited (with your permission).
