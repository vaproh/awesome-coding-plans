---
title: "Gemini Code Assist"
price: "$19-$45/mo"
type: "Paid"
priceRange: "Mid"
quotaModel: "Requests"
bestForTags: ["solo", "team", "enterprise", "ide", "agent"]
modelAccess: "Single"
flags: ["multimodal"]
website: "https://cloud.google.com/products/gemini/pricing"
models: "Gemini 3/4 family"
quota: "Sales ended Oct 9, 2026; existing Standard 1,500 / Enterprise 2,000 agent req/day; 6,000 code req/day"
bestFor: "Existing Standard/Enterprise subscribers only (sales closed Oct 2026)"
updated: "2026-12-26"
---

# Gemini Code Assist

**Website:** [cloud.google.com/products/gemini/pricing](https://cloud.google.com/products/gemini/pricing) | **Docs:** [Sunset notice](https://docs.cloud.google.com/gemini/docs/codeassist/sunset)

Google's Gemini-powered coding assistant for IDEs and the terminal, sold per seat to teams and enterprises.

> ⚠️ **Sales ended October 9, 2026.** New Gemini Code Assist Standard and Enterprise subscriptions can no longer be purchased. Existing annual subscriptions can auto-renew until January 31, 2027; monthly subscriptions until December 31, 2027. New Gemini Enterprise Standard/Plus subscriptions no longer include Code Assist (existing entitlements remain through March 31, 2027). The free individual tier ended June 18, 2026 — individuals are routed to [Google Antigravity](https://awesome-coding-plans.netlify.app/plans/antigravity/).

### Plans (existing subscribers)

| Tier | Price | Notes |
|------|-------|-------|
| Standard | $19/user/mo (12-mo commitment, ~$22.80 billed monthly) | Agent mode + Gemini CLI: 1,500 requests/day |
| Enterprise | $45/user/mo (12-mo commitment, ~$54 billed monthly) | 2,000 agent requests/day, code customization from private repos |

### Models

Gemini family (Gemini 3/4 class). Google does not publish a per-tier model split.

### Quotas

- Agent mode + Gemini CLI (combined): 1,500 (Standard) / 2,000 (Enterprise) requests/day
- Code completion and chat requests: 6,000/day
- Rate limit: 2 requests/second
- Gemini Code Assist on GitHub: at least 100 PR reviews/day, not counted against general quotas

### Tools

- IDE extensions: VS Code, JetBrains, Android Studio, Cloud Shell/Workstations
- Gemini CLI (open source, Apache 2.0)
- Gemini Code Assist for GitHub app (Preview; no new org installs since June 18, 2026)
- Enterprise code customization ingests GitHub/GitLab/Bitbucket repos

No standalone API product: the Gemini API is billed separately per token. New users should use Antigravity or Gemini Enterprise.
